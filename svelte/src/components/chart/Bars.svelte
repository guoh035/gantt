<script>
	import { getContext } from "svelte";

	import { locate, locateID } from "wx-lib-dom";
	import { getID } from "../../helpers/locate";

	let { readonly, taskTemplate } = $props();

	const api = getContext("gantt-store");

	const {
		_tasks: rTasks,
		_links: rLinks,
		area,
		_scales: scales,
		taskTypes,
		baselines,
		_selected: selected,
		_scrollTask: scrollTask,
		cellHeight,
	} = api.getReactiveState();

	// let tasks = $derived($rTasks.slice($area.start, $area.end));
	// FIXME:SVELTE5
	let tasks = $derived(
		$rTasks.slice($area.start, $area.end).map(a => ({ ...a }))
	);

	let lengthUnitWidth = $derived($scales.lengthUnitWidth);
	let ignoreNextClick = false;

	// link creation
	let linkFrom = $state();
	// link drag creation
	let linkDrag = $state(null);
	// task moving
	let taskMove = $state(null);
	let progressFrom = null;

	let touched = $state();
	let touchTimer;

	function mousedown(e) {
		if (e.button !== 0) return;

		const node = locate(e);
		if (!node) return;

		down(node, e);
	}

	function touchstart(e) {
		const node = locate(e);
		if (node) {
			touchTimer = setTimeout(() => {
				touched = true;
				down(node, e.touches[0]);
			}, 300);
		}
	}

	function down(node, point) {
		const { clientX } = point;
		const id = getID(node);
		const task = api.getTask(id);
		const css = point.target.classList;

		if (!readonly) {
			// Check if link endpoint was clicked
			if (css.contains("wx-link")) {
				const fromStart = css.contains("wx-left");
				const rect = point.target.getBoundingClientRect();
				const start = {
					x: rect.left + rect.width / 2,
					y: rect.top + rect.height / 2,
				};

				linkDrag = {
					sourceId: id,
					fromStart,
					start,
					end: start,
					box: getChartBox(),
				};

				// console.log("Link drag started:", {
				// 	sourceId: id,
				// 	fromStart,
				// 	start,
				// 	box: linkDrag.box,
				// });

				startDrag();
				return; // Prevent executing task bar length modification logic
			}

			if (css.contains("wx-progress-marker")) {
				const { progress } = api.getTask(id);
				progressFrom = {
					id,
					x: clientX,
					progress,
					dx: 0,
					node,
					marker: point.target,
				};
				point.target.classList.add("wx-progress-in-drag");
			} else {
				const mode = getMoveMode(node, point, task) || "move";

				taskMove = {
					id,
					mode,
					x: clientX,
					dx: 0,
					l: task.$x,
					w: task.$w,
				};
			}
			startDrag();
		}
	}

	function getChartBox() {
		// Get the chart area bounding box, used for calculating draft link position
		const area = container?.parentElement; // .wx-area
		if (area) {
			const rect = area.getBoundingClientRect();
			return {
				left: rect.left || 0,
				top: rect.top || 0,
				width: rect.width || 0,
				height: rect.height || 0,
			};
		}
		return { left: 0, top: 0, width: 0, height: 0 };
	}

	function calculateDraftLinkPath(start, end, fromStart, toStart, box) {
		// More accurate draft link path calculation, supporting horizontal and vertical links
		// cellHeight might be a Svelte store, need to safely get its value
		let cellHeightValue = cellHeight;
		if (
			typeof cellHeightValue === "object" &&
			typeof cellHeightValue.subscribe === "function"
		) {
			// Svelte store, try to get value synchronously
			let tmp = 30;
			cellHeightValue.subscribe(v => {
				tmp = v;
			})();
			cellHeightValue = tmp;
		}
		if (typeof cellHeightValue !== "number" || isNaN(cellHeightValue))
			cellHeightValue = 30;
		const offsetY = Math.round(cellHeightValue / 2);
		// Validate parameters
		if (
			!start ||
			!end ||
			!box ||
			typeof start.x !== "number" ||
			typeof start.y !== "number" ||
			typeof end.x !== "number" ||
			typeof end.y !== "number" ||
			typeof box.left !== "number" ||
			typeof box.top !== "number"
		) {
			return { x1: 0, y1: 0, x2: 0, y2: 0 };
		}

		// Calculate start and end points (endpoint type determines offset and center point)
		let sx = start.x - box.left;
		let sy = start.y - box.top;
		let ex = end.x - box.left;
		let ey = end.y - box.top;

		// Ensure coordinates are non-negative
		sx = Math.max(0, sx);
		sy = Math.max(0, sy);
		ex = Math.max(0, ex);
		ey = Math.max(0, ey);

		// Return coordinates required for SVG line
		return { x1: sx, y1: sy, x2: ex, y2: ey };
	}

	function getMoveMode(node, e, task) {
		if (!task) task = api.getTask(getID(node));
		if (task.type === "milestone" || task.type == "summary") return "";

		const rect = node.getBoundingClientRect();
		const p = (e.clientX - rect.left) / rect.width;
		let delta = 0.2 / (rect.width > 200 ? rect.width / 200 : 1);

		if (p < delta) return "start";
		if (p > 1 - delta) return "end";
		return "";
	}

	function touchmove(e) {
		if (touched) {
			e.preventDefault();
			move(e, e.touches[0]);
		} else if (touchTimer) {
			clearTimeout(touchTimer);
			touchTimer = null;
		}
	}

	function mousemove(e) {
		move(e, e);
	}

	function move(e, point) {
		const { clientX } = point;

		if (!readonly) {
			// Handle link dragging
			if (linkDrag) {
				linkDrag.box = getChartBox();
				linkDrag.end = { x: point.clientX, y: point.clientY };
				// Calculate draft link path
				const coords = calculateDraftLinkPath(
					linkDrag.start,
					linkDrag.end,
					linkDrag.fromStart,
					false, // Draft link assumes target is end point
					linkDrag.box
				);
				linkDrag.draft = {
					...coords,
					box: linkDrag.box,
				};

				// Debug info
				// console.log(
				// 	"Link drag move - linkDrag.draft:",
				// 	$state.snapshot(linkDrag.draft)
				// );

				if (
					isNaN(coords.x1) ||
					isNaN(coords.y1) ||
					isNaN(coords.x2) ||
					isNaN(coords.y2)
				) {
					console.warn("Invalid coordinates:", {
						start: linkDrag.start,
						end: linkDrag.end,
						box: linkDrag.box,
						coords,
						cellHeight,
					});
				}
				return;
			}

			if (progressFrom) {
				const { node, x, id } = progressFrom;
				const dx = (progressFrom.dx = clientX - x);

				const diff = Math.round((dx / node.offsetWidth) * 100);
				let progress = progressFrom.progress + diff;
				progressFrom.value = progress = Math.min(
					Math.max(0, progress),
					100
				);

				api.exec("update-task", {
					id,
					task: { progress },
					inProgress: true,
				});
			} else if (taskMove) {
				const { mode, l, w, x, id, start } = taskMove;
				const dx = clientX - x;
				if (
					(!start && Math.abs(dx) < 20) ||
					(mode === "start" && w - dx < lengthUnitWidth) ||
					(mode === "end" && w + dx < lengthUnitWidth) ||
					(mode == "move" &&
						((dx < 0 && l + dx < 0) ||
							(dx > 0 && l + w + dx > totalWidth)))
				)
					return;

				taskMove.dx = dx;

				let left, width;
				if (mode === "start") {
					left = l + dx;
					width = w - dx;
				} else if (mode === "end") {
					left = l;
					width = w + dx;
				} else if (mode === "move") {
					left = l + dx;
					width = w;
				}

				let ev = {
					id,
					width: width,
					left: left,
					inProgress: true,
				};

				api.exec("drag-task", ev);

				//dnd may be blocked, check positions
				const task = api.getTask(id);
				if (
					!taskMove.start &&
					((mode == "move" && task.$x == l) ||
						(mode != "move" && task.$w == w))
				) {
					ignoreNextClick = true;
					return up();
				}
				taskMove.start = true;
			} else {
				const mnode = locate(e);
				if (mnode) {
					const mode = getMoveMode(mnode, point);
					mnode.style.cursor =
						mode && !readonly ? "col-resize" : "pointer";
				}
			}
		}
	}

	function mouseup(e) {
		up(e);
	}

	function touchend(e) {
		touched = null;
		if (touchTimer) {
			clearTimeout(touchTimer);
			touchTimer = null;
		}

		up(e);
	}

	function up(e) {
		// Handle link drag end
		if (linkDrag) {
			let targetNode = e
				? document.elementFromPoint(e.clientX, e.clientY)
				: null;
			// Mouse on wx-bar will auto-connect to its left endpoint, no need to be precise on wx-link
			if (targetNode) {
				// Mouse on wx-bar or any internal element will auto-connect to its left endpoint
				let barNode = targetNode.closest(".wx-bar");
				if (barNode) {
					const leftLink = barNode.querySelector(".wx-link.wx-left");
					if (leftLink) targetNode = leftLink;
					else targetNode = null;
				} else {
					// Only allow left endpoint
					if (
						!targetNode.classList.contains("wx-link") ||
						!targetNode.classList.contains("wx-left")
					) {
						targetNode = null;
					}
				}
			}
			let created = false;

			// console.log("Link drag end - event:", e);
			// console.log("Link drag end - targetNode:", targetNode);
			// console.log(
			// 	"Link drag end - targetNode classes:",
			// 	targetNode?.classList
			// );
			// console.log(
			// 	"Link drag end - targetNode tagName:",
			// 	targetNode?.tagName
			// );

			if (targetNode && targetNode.classList.contains("wx-link")) {
				const bar = targetNode.closest(".wx-bar");
				const targetId = getID(bar);
				const toStart = targetNode.classList.contains("wx-left");

				// console.log("Target found:", {
				// 	targetId,
				// 	toStart,
				// 	sourceId: linkDrag.sourceId,
				// });

				if (
					targetId &&
					targetId !== linkDrag.sourceId &&
					!alreadyLinked(
						targetId,
						toStart,
						linkDrag.sourceId,
						linkDrag.fromStart
					)
				) {
					const linkType = getLinkType(linkDrag.fromStart, toStart);
					// console.log("Creating link:", {
					// 	source: linkDrag.sourceId,
					// 	target: targetId,
					// 	type: linkType,
					// });

					api.exec("add-link", {
						link: {
							source: linkDrag.sourceId,
							target: targetId,
							type: linkType,
						},
					});
					created = true;
				} else {
					console.warn("Link creation blocked:", {
						hasTargetId: !!targetId,
						isSameTask: targetId === linkDrag.sourceId,
						alreadyLinked: alreadyLinked(
							targetId,
							toStart,
							linkDrag.sourceId,
							linkDrag.fromStart
						),
					});
				}
			} else {
				console.warn("No valid target found or not allowed to link");
			}

			linkDrag = null;
			endDrag();
			ignoreNextClick = true; // Prevent triggering click event
			return;
		}

		if (progressFrom) {
			const { dx, id, marker, value } = progressFrom;
			progressFrom = null;
			if (typeof value != "undefined" && dx)
				api.exec("update-task", { id, task: { progress: value } });
			marker.classList.remove("wx-progress-in-drag");

			ignoreNextClick = true;
			endDrag();
		} else if (taskMove) {
			const { id, mode, dx, l, w, start } = taskMove;
			taskMove = null;
			if (start) {
				const diff = Math.round(dx / lengthUnitWidth);

				if (!diff) {
					// restore node and link position
					api.exec("drag-task", {
						id,
						width: w,
						left: l,
						inProgress: false,
					});
				} else {
					let update = {};
					let task = api.getTask(id);
					if (mode == "move") {
						update.start = task.start;
						update.end = task.end;
					} else update[mode] = task[mode];

					api.exec("update-task", {
						id,
						task: update,
						diff,
					});
				}
				ignoreNextClick = true;
			}

			endDrag();
		}
	}

	function startDrag() {
		document.body.style.userSelect = "none";
	}
	function endDrag() {
		document.body.style.userSelect = "";
	}

	function onDblClick(e) {
		if (!readonly) {
			const id = locateID(e.target);
			if (id && !e.target.classList.contains("wx-link"))
				api.exec("show-editor", { id });
		}
	}
	function onClick(e) {
		if (ignoreNextClick) {
			ignoreNextClick = false;
			return;
		}

		const id = locateID(e.target);
		if (id) {
			const css = e.target.classList;
			if (css.contains("wx-link")) {
				const toStart = css.contains("wx-left");
				if (!linkFrom) {
					linkFrom = { id, start: toStart };
					return;
				}

				if (linkFrom.id !== id && !alreadyLinked(id, toStart)) {
					api.exec("add-link", {
						link: {
							source: linkFrom.id,
							target: id,
							type: getLinkType(linkFrom.start, toStart),
						},
					});
				}
			} else {
				api.exec("select-task", {
					id,
					toggle: e.ctrlKey || e.metaKey,
					range: e.shiftKey,
				});
			}
		}
		removeLinkMarker();
	}

	function taskStyle(task) {
		return `left:${task.$x}px;top:${task.$y}px;width:${task.$w}px;height:${task.$h}px;`;
	}

	function baselineStyle(task) {
		return `left:${task.$x_base}px;top:${task.$y_base}px;width:${task.$w_base}px;height:${task.$h_base}px;`;
	}

	function contextmenu(ev) {
		if (touched || touchTimer) {
			ev.preventDefault();
			return false;
		}
	}

	const types = ["e2s", "s2s", "e2e", "s2e"];
	function getLinkType(fromStart, toStart) {
		return types[(fromStart ? 1 : 0) + (toStart ? 0 : 2)];
	}

	function alreadyLinked(target, toStart, sourceId = null, fromStart = null) {
		// Support drag mode if sourceId and fromStart parameters are provided
		const source = sourceId || linkFrom?.id;
		const fromStartValue = fromStart !== null ? fromStart : linkFrom?.start;

		if (!source) return false;
		if (target === source) return true;

		return $rLinks.find(l => {
			return (
				l.target == target &&
				l.source == source &&
				l.type === getLinkType(fromStartValue, toStart)
			);
		});
	}

	function removeLinkMarker() {
		if (linkFrom) {
			linkFrom = null;
		}
	}

	function taskTypeCss(type) {
		let css = $taskTypes.some(t => type === t.id) ? type : "task";
		if (css !== "task" && css !== "milestone" && css !== "summary")
			css = `task ${css}`;
		return css;
	}

	function forward(ev) {
		api.exec(ev.action, ev.data);
	}

	let totalWidth = $state(0);

	// focus selected
	let container = $state();
	const hasFocus = $derived(
		$selected.length &&
			container &&
			container.contains(document.activeElement)
	);
	const focused = $derived(hasFocus && $selected[$selected.length - 1].id);
	scrollTask.subscribe(value => {
		if (hasFocus && value) {
			const { id } = value;
			const node = container.querySelector(`.wx-bar[data-id='${id}']`);
			if (node) node.focus();
		}
	});
</script>

<svelte:window onmouseup={mouseup} />

<!-- svelte-ignore a11y_click_events_have_key_events -->
<!-- svelte-ignore a11y_no_static_element_interactions -->
<div
	class="wx-bars"
	style="line-height: {tasks.length ? tasks[0].$h : 0}px"
	bind:offsetWidth={totalWidth}
	bind:this={container}
	oncontextmenu={contextmenu}
	onmousedown={mousedown}
	onmousemove={mousemove}
	ontouchstart={touchstart}
	ontouchmove={touchmove}
	ontouchend={touchend}
	onclick={onClick}
	ondblclick={onDblClick}
	ondragstart={() => false}
>
	{#each tasks as task (task.id)}
		{#if !task.$skip}
			<!-- svelte-ignore a11y_no_noninteractive_tabindex -->
			<div
				class="wx-bar wx-{taskTypeCss(task.type)}"
				class:wx-touch={touched && taskMove && task.id == taskMove.id}
				class:wx-selected={linkFrom && linkFrom.id === task.id}
				class:wx-reorder-task={task.$reorder}
				style={taskStyle(task)}
				data-tooltip-id={task.id}
				data-id={task.id}
				tabindex={focused === task.id ? "0" : "-1"}
			>
				{#if !readonly}
					<div
						class="wx-link wx-left"
						class:wx-visible={linkFrom}
						class:wx-target={!linkFrom ||
							!alreadyLinked(task.id, true)}
						class:wx-selected={linkFrom &&
							linkFrom.id === task.id &&
							linkFrom.start}
						class:wx-drag-source={linkDrag &&
							linkDrag.sourceId === task.id &&
							linkDrag.fromStart}
					>
						<div class="wx-inner"></div>
					</div>
				{/if}

				{#if task.type !== "milestone"}
					{#if task.progress}
						<div class="wx-progress-wrapper">
							<div
								class="wx-progress-percent"
								style="width:{task.progress}%"
							></div>
						</div>
					{/if}
					{#if !readonly}
						<div
							class="wx-progress-marker"
							style="left:calc({task.progress}% - 10px);"
						>
							{task.progress}
						</div>
					{/if}
					{#if taskTemplate}
						{@const SvelteComponent = taskTemplate}
						<SvelteComponent data={task} {api} onaction={forward} />
					{:else}
						<div class="wx-content">{task.text || ""}</div>
					{/if}
				{:else}
					<div class="wx-content"></div>
					{#if taskTemplate}
						{@const SvelteComponent_1 = taskTemplate}
						<SvelteComponent_1
							data={task}
							{api}
							onaction={forward}
						/>
					{:else}
						<div class="wx-text-out">{task.text}</div>
					{/if}
				{/if}

				{#if !readonly}
					<div
						class="wx-link wx-right"
						class:wx-visible={linkFrom}
						class:wx-target={!linkFrom ||
							!alreadyLinked(task.id, false)}
						class:wx-selected={linkFrom &&
							linkFrom.id === task.id &&
							!linkFrom.start}
						class:wx-drag-source={linkDrag &&
							linkDrag.sourceId === task.id &&
							!linkDrag.fromStart}
					>
						<div class="wx-inner"></div>
					</div>
				{/if}
			</div>
		{/if}
		{#if $baselines && !task.$skip_baseline}
			<div
				class="wx-baseline"
				class:wx-milestone={task.type === "milestone"}
				style={baselineStyle(task)}
			></div>
		{/if}
	{/each}

	<!-- Draft link SVG -->
	{#if linkDrag?.draft && !isNaN(linkDrag.draft.x1) && !isNaN(linkDrag.draft.y1) && !isNaN(linkDrag.draft.x2) && !isNaN(linkDrag.draft.y2)}
		<svg
			class="wx-links-draft"
			style="position:absolute;left:0;top:0;width:100%;height:100%;pointer-events:none;z-index:20;"
		>
			<line
				class="wx-line wx-draft"
				x1={linkDrag?.draft?.x1}
				y1={linkDrag?.draft?.y1}
				x2={linkDrag?.draft?.x2}
				y2={linkDrag?.draft?.y2}
			/>
		</svg>
	{/if}
</div>

<style>
	.wx-baseline {
		position: absolute;
		background-color: #a883e4;
		border-radius: var(--wx-gantt-baseline-border-radius);
		z-index: 1;
	}
	.wx-baseline.wx-milestone {
		transform: rotate(45deg) scale(0.75);
		border-radius: var(--wx-gantt-milestone-border-radius);
	}
	.wx-bars {
		position: absolute;
		top: 0;
		left: 0;
		width: 100%;
		height: 100%;
		overflow: hidden;
	}

	.wx-bar {
		box-sizing: border-box;
		position: absolute;
		border-radius: var(--wx-gantt-bar-border-radius);
		font: var(--wx-gantt-bar-font);
		white-space: nowrap;
		line-height: inherit;
		text-align: center;
		cursor: pointer;

		-webkit-tap-highlight-color: rgba(0, 0, 0, 0);
	}

	.wx-bar.wx-touch {
		opacity: 0.5;
	}

	.wx-bar.wx-reorder-task {
		z-index: 3;
	}
	.wx-content {
		overflow: hidden;
		text-overflow: ellipsis;
	}
	.wx-task {
		color: var(--wx-gantt-task-font-color);
		background-color: var(--wx-gantt-task-color);
		border: var(--wx-gantt-task-border);
	}

	.wx-task.wx-selected {
		border: 1px solid var(--wx-gantt-task-border-color);
		box-shadow: var(--wx-gantt-bar-shadow);
	}

	.wx-task:hover {
		box-shadow: var(--wx-gantt-bar-shadow);
	}

	.wx-summary {
		color: var(--wx-gantt-summary-font-color);
		background-color: var(--wx-gantt-summary-color);
		border: var(--wx-gantt-summary-border);
	}

	.wx-summary.wx-selected {
		border: 1px solid var(--wx-gantt-summary-border-color);
		box-shadow: var(--wx-gantt-bar-shadow);
	}

	.wx-summary:hover {
		box-shadow: var(--wx-gantt-bar-shadow);
	}

	.wx-milestone .wx-content {
		position: absolute;
		top: 0;
		left: 0;
		width: 100%;
		height: 100%;
		z-index: 2;
	}

	.wx-bar:not(.wx-milestone) .wx-content {
		position: relative;
		z-index: 2;
	}

	.wx-bars :global(.wx-text-out) {
		position: absolute;
		line-height: normal;
		display: block;
		color: var(--wx-color-font);
		pointer-events: none;
	}

	.wx-milestone {
		border-color: var(--wx-gantt-milestone-color);
	}

	.wx-milestone .wx-text-out {
		padding: 0 2px;
		left: 100%;
	}

	.wx-milestone .wx-content {
		height: 100%;
		background-color: var(--wx-gantt-milestone-color);
		transform: rotate(45deg) scale(0.75);
		border-radius: var(--wx-gantt-milestone-border-radius);
	}

	.wx-progress-wrapper {
		position: absolute;
		width: 100%;
		height: 100%;
		background-color: transparent;
		border-radius: var(--wx-gantt-bar-border-radius);
		overflow: hidden;
	}

	.wx-progress-percent {
		height: 100%;
	}

	.wx-progress-marker {
		opacity: 0;
		position: absolute;
		top: 80%;
		width: var(--wx-icon-size);
		height: var(--wx-gantt-progress-marker-height);
		background: var(--wx-gantt-progress-border-color);
		clip-path: polygon(50% 0, 100% 30%, 100% 100%, 0 100%, 0 30%);
		color: var(--wx-color-font);
		z-index: 3;
		font-size: calc(var(--wx-font-size-sm) - 2px);
		border-radius: 4px;
		cursor: ew-resize;
		text-align: center;
		line-height: 3;
	}
	.wx-progress-marker::before {
		content: "";
		display: block;
		position: absolute;
		width: calc(var(--wx-icon-size) - 2px);
		height: calc(var(--wx-gantt-progress-marker-height) - 2px);
		clip-path: polygon(50% 0, 100% 30%, 100% 100%, 0 100%, 0 30%);
		top: 1px;
		left: 1px;
		background: var(--wx-gantt-link-marker-background);
		z-index: -1;
		border-radius: 4px;
	}
	.wx-bar:hover .wx-progress-marker,
	.wx-progress-marker.wx-progress-in-drag {
		opacity: 1;
	}

	.wx-task .wx-progress-percent {
		background-color: var(--wx-gantt-task-fill-color);
	}

	.wx-summary .wx-progress-percent {
		background-color: var(--wx-gantt-summary-fill-color);
	}

	.wx-link {
		position: absolute;
		z-index: 4;
		top: 50%;
		transform: translateY(-50%);
		width: 16px;
		height: 16px;
		border-radius: 50%;
		border: 1px solid var(--wx-gantt-link-marker-color);
		background-color: var(--wx-gantt-link-marker-background);
		opacity: 0;
		cursor: default;
	}

	.wx-link .wx-inner {
		position: absolute;
		top: 50%;
		left: 50%;
		transform: translate(-50%, -50%);
		width: 8px;
		height: 8px;
		border-radius: 50%;
		border: 4px solid var(--wx-gantt-link-marker-color);
		pointer-events: none;
	}

	.wx-link.wx-left {
		left: -16px;
	}

	.wx-link.wx-right {
		right: -16px;
	}

	.wx-link.wx-target:hover,
	.wx-link.wx-selected,
	.wx-bar:hover .wx-link.wx-target,
	.wx-link.wx-visible.wx-target {
		opacity: 1;
		cursor: pointer;
	}

	.wx-link.wx-selected {
		border-color: inherit;
	}

	.wx-link.wx-selected .wx-inner {
		border-color: inherit;
	}

	.wx-link.wx-drag-source {
		opacity: 1;
		border-color: var(--wx-color-primary);
		background-color: var(--wx-color-primary);
	}

	.wx-link.wx-drag-source .wx-inner {
		border-color: white;
	}

	.wx-milestone .wx-link.wx-left {
		left: -16px;
	}
	.wx-milestone .wx-link.wx-right {
		right: -16px;
	}

	.wx-cut {
		opacity: 50%;
	}
	.wx-bar:not(.wx-milestone):focus {
		outline: 1px solid var(--wx-color-primary);
		outline-offset: 1px;
	}
	.wx-milestone:focus {
		outline: none;
	}
	.wx-milestone:focus .wx-content {
		outline: 1px solid var(--wx-color-primary);
		outline-offset: 1.6px;
	}

	/* Draft link styles */
	.wx-links-draft {
		position: absolute;
		pointer-events: none;
		z-index: 20;
	}

	.wx-links-draft .wx-line.wx-draft {
		stroke: var(--wx-gantt-link-color);
		stroke-width: 2;
		fill: transparent;
		stroke-dasharray: 4 4;
		opacity: 0.7;
	}
</style>
