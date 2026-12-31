---
name: arrange-canvas
description: Lay out, line up, space, move or resize nodes on a CanvasView canvas, and choose between the Board surface and the Split surface. Use when someone asks to tidy a canvas, put one thing next to another, or show parts side by side.
---

# Arrange a canvas

Use `arrange_canvas` instead of `update_canvas` for layout-only changes. Arranging is free and does not change the canvas version.

## Preview a different arrangement

1. Read `get_canvas` for `layoutRevision`, the current boxes, `sizing`, frames, and other items in the way. Logical size is before scale; use rendered size to check what fits on the board. Leave locked cards and pinned sizes and memberships unchanged.
2. Call `arrange_canvas({ id, preview: true, expectedLayoutRevision, positions, sizes, frames, newFrames })` with only the changes you want. Positions are absolute. New frames take `{ id, title, x, y, width, height }`. The tool checks final boxes and frame padding and returns `previewId` without moving anything. Instances and annotations are obstacles; previews cannot rename, remove or empty an existing frame.
3. Set `proposal: true` when previewing a move of a pinned or spec-positioned item, or when asking a signed-in editor to review any change. A valid private preview can also be offered later with `{ id, previewId, expectedLayoutRevision, proposal: true }`. Editors can apply, reject, or undo; pins stay set and no tool can accept a proposal.
4. Commit a private preview with only `{ id, previewId, expectedLayoutRevision }` where allowed. The first preview applied on an upgraded board must be a proposal. If `layout_changed` is returned, reread the board and make a new preview. Previews expire after a day.

## Sizing and automatic layout

Choose `size: { width, height }` (width `160–3200`, height `80–2400`) to fit what each node needs rather than leaving wide content at the 320px fallback:
- **Checkpoints & column-sum math**: ~360–440 (focused notes, checklists, decisions), ~560–720 (charts, comparisons, calculators), ~960–3200 (tables, `Database`, boards, multi-column grids, portals). For tables/`Database`, sum column widths (give prose/description/notes columns `420–600px`, IDs/selects `130–190px`) + `~80px` chrome and set `size.width` up to `3200px` so cells don't `...`-truncate.
- **No nested scrollbars for ≤ 30 rows**: For `Database`, `DataTable`, `Checklist`, and `Board` with `≤ 30` rows, compute `height` (`~38px × rows + 110px`, up to `2400px`) to show all rows instead of leaving an arbitrary `600–700px` scroll box—especially beside a taller sibling node. Reserve internal scrolling for `35+` rows.
- **Widescreen desktop default (`width > height`, ~16:9)**: CanvasView is a zoomable infinite canvas—don't stack two `1600px` cards vertically into a portrait board (`1600 × 2040`). Place a `440–520px` summary/control rail beside a `1200–1600px` table (`~2100 × 1180`, 16:9) and align sibling heights flush.
- **Auto-placement & visual inspection**: `edges` lay nodes out left-to-right (`flow`); without edges, nodes go in a widescreen `grid`. For custom multi-panel arrangements, position nodes with `arrange_canvas`, call `screenshot_canvas`, and visually inspect the rendered image (not just JSON diagnostics) for `...` truncation, nested scrollbars hiding rows, dead whitespace, and portrait aspect ratios.

People can unpin a field from the item's menu without moving anything.
Read `spec.nodes[].sizing` before writing `sizes`. Use logical pixels before `scale`, within the active bounds. In `aspect` mode, keep the exact ratio (for 16:9, `width * 9 / 16` without rounding). Native media must load before resizing; if its ratio can't be read, set a known ratio. Setting `fit-content` lets that card grow into free space without moving it or its neighbors; **Open full page** is available when blocked. `fill-rows` shows as many whole rows as the allotted height allows. If a person pinned the card's size, the patch saves the rule but warns that the size stays fixed until they choose **Reset size**.

## Direct operations

Pass the canvas `id` and any of these. They apply in this order: `sizes`, `scales`, `layout`, `positions`,
`align`, `distribute`. `nodes` limits `layout`, `align` and `distribute` to those node IDs, and
`spacing` sets the gap (default 40). Direct calls remain available on existing boards. A direct edit that names and changes a pinned field is refused. On boards without sizing rules or an applied preview, automatic movement (like making room or carrying a frame's members) may move pinned cards without clearing their position pins.

- `layout`: `flow`, `grid`, `row` or `column`.
- `positions`: `{ "<node id>": { "x": 0, "y": 0 } }`, the top-left corner of each node.
- `sizes`: `{ "<node id>": { "width": 640, "height": 360 } }`. Fixes the size (taller content scrolls).
- `scales`: `{ "<node id>": 0.4 }` (`0.2–1.0`, content nodes). Shrinks footprint to `size * scale`; zooms cleanly to 1:1.
- `align`: `left`, `right`, `top`, `bottom`, `center-horizontal` (one shared center x) or
  `center-vertical` (one shared center y).
- `distribute`: `horizontal` or `vertical`, with gaps of `spacing` or shared evenly.

The result is the final layout of every node (`x`, `y`, `width`, `height`), plus `panes` and `view`.

### "Line these up"

Put the chosen nodes in one row with equal gaps:

```json
{ "id": "<canvas id>", "nodes": ["costs", "compare", "choice"], "layout": "row", "spacing": 40 }
```

To keep their current horizontal order and only level them, align and distribute instead:

```json
{ "id": "<canvas id>", "nodes": ["costs", "compare", "choice"], "align": "top", "distribute": "horizontal" }
```

### "Put the chart next to the table"

1. Call `get_canvas` and read `layout` for both nodes, for example
   `"spend": { "x": 0, "y": 280, "width": 640, "height": 320 }`.
2. Place the chart to the right, at the same top, one gap away:

```json
{ "id": "<canvas id>", "positions": { "trend": { "x": 680, "y": 280 } } }
```

`x` is the table's `x` + `width` + 40. For "below", use the table's `y` + `height` + 40 and its `x`.

### "Tidy it up"

`{ "id": "<canvas id>", "layout": "flow" }` (with edges) or `"grid"`. Layouts never overlap nodes.
Align and distribute keep the chosen nodes apart but may overlap nodes you did not choose, so
check the returned layout.

## Frames

A frame is a titled box that holds nodes and clips what sticks out, such as one stage of a workflow canvas. `get_canvas`
lists `frames` (`id`, `title`, `x`, `y`, `width`, `height`, `source`: `spec` or `live` for one a person drew, and
`hidden` for a spec frame a person removed) and says which frame each node and instance is in (`frame`; structured
content has `frameOf`). A frame is not content: no edges, names, colors or minimizing.

- Tidy or a `layout` over every node (no `nodes`) arranges frames and loose nodes as blocks and never rearranges
  inside a frame. Naming a framed node in `nodes` without `within` is refused.
- `within` arranges only that frame's members, inside it. Without `nodes` it starts at the frame's padding (24); with
  `nodes` it starts at that group's own top-left. It never resizes the frame, so pair it with `sizes` on the frame
  (240 to 6000 wide, 160 to 4000 high) when the members overflow. Overflow is clipped, not grown.
- `frames` moves nodes, instances and annotations in or out, free: `{ "<id>": "<frame id>" }`, or `null` to take
  one out (it moves down off the frame). Without a `position` a node takes the frame's next free slot. A person's
  hand-made frame is a target only here, by its `id`: a node's `frame` in the spec cannot name it.
- `positions` on a frame's ID moves the frame with its members. All coordinates are canvas coordinates, never
  relative to a frame.
- A member that `positions`, `sizes` or `within` leaves wholly outside its frame leaves the frame where it stands;
  one partly outside stays in it, clipped.

Grow a frame and lay its members out in a row:

```json
{ "id": "<canvas id>", "sizes": { "stage-1": { "width": 1400, "height": 480 } },
  "within": "stage-1", "layout": "row", "spacing": 20 }
```

Declare frames with `patch_canvas` `add_node { node: { kind: "frame", id, title } }` (a `frame` field on a node or `update_node`
puts it in one); removing a frame leaves its members where they are.

Stickies (texts, notes, shapes) are members too: create one with `annotate_canvas` and `frame` (omitting `x`/`y` takes the next free slot; `frame: null` removes it). Read an area back with `read_frame({ canvasId, frame })` (or omit `frame` for all frames + `loose`), or run filtered dot-path queries across any mix of frames, nodes, instances, annotations, arrows, and stickers with `query_board({ canvasId, where, select })` (omits bulky `meta.data` unless `includeData: true` or selected).

## Plans

A canvas made from a template has a `plan`: rows, stacks and grids of node IDs in its spec. CanvasView places the
nodes by the plan and moves them as their real heights arrive, until someone moves a node. Tidy goes back to the plan.
Remove it with `patch_canvas` `set { plan: null }`, or send a new one the same way.

## Board surface and Split surface

Every canvas has two primary layout surfaces (`?surface=board|split`, plus the single-widget **Focus** surface at `/c/<canvas>/<node>`):

- **Board surface (`view: "board"`)**: nodes on a 2D spatial board, with edges and frames. Best for an overview, many small widgets, Desk hubs, and showing how evidence leads to the decision.
- **Split surface (`view: "split"`)**: the screen split into 1, 2 or 4 panes (two side by side, four in a two by two grid), each showing widgets as tabs at full size. Best when people work closely with a few large widgets: a contract beside its approval, a table beside its chart, or a Custom Widget that needs room.

Set the shared pane arrangement and the surface links open in:

```json
{
  "id": "<canvas id>",
  "panes": { "areas": 2, "tabs": [["addendum"], ["sign-off"]] },
  "view": "split"
}
```

- Give one list of node IDs per area. Each node appears at most once; nodes you leave out are
  open in no area. Without a default the Split surface starts empty and people open the widgets they want.
- `sizes` sets each split's first region in percent (10 to 90): `[left]` for 2 areas,
  `[top, top left, bottom left]` for 4. Leave it out for even splits.
- People can change their own screen without changing the default for others, and their screen
  remembers its own arrangement for each area count. A new default you set reaches people who
  have not arranged their own screen.
- A hidden tab is unmounted, so a widget reloads when its tab is shown again. Values in
  shared state survive; values in React state do not.
- Small screens show one area: the person's one-area arrangement.

## Common mistakes

- Using `update_canvas` (which may cost money and bumps the version) just to move nodes.
- Guessing positions without reading `get_canvas` first.
- A node ID that is not on the canvas: the call fails with `unknown_nodes` and nothing changes.
- Moving a framed node with `positions` only partly out of its frame and expecting it to leave: use `frames` with `null`.
- Arranging a canvas that is answered or closed: it fails with `canvas_closed`.
