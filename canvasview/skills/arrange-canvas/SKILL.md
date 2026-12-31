---
name: arrange-canvas
description: Lay out, line up, space, move or resize nodes on a CanvasView canvas, and choose between the Board surface and the Split surface. Use when someone asks to tidy a canvas, put one thing next to another, or show parts side by side.
---

# Arrange a canvas

Use `arrange_canvas` instead of `update_canvas` for layout-only changes. Arranging is free and does not change the canvas version.

## Preview a different arrangement

1. Read `get_canvas` for `layoutRevision`, the current boxes, `sizing`, frames, and other items in the way. Logical size is before scale; use rendered size to check what fits on the board. Leave locked cards and pinned sizes and memberships unchanged.
2. Batch candidate widths with `measure_nodes({ id, nodes: [{ id: "script", widths: [440, 560, 680] }] })`. Use measured `naturalHeight` to avoid needless scroll, and `minContentWidth` only as the narrowest *tested* width that fits sideways. For row-fill use the row and viewport sample, not a height for all records. A pending or unsupported sample is not a measurement.
3. Save only your proposed changes with `arrange_canvas({ id, preview: true, expectedLayoutRevision, positions, sizes, frames, newFrames })`. Positions are absolute. New frames take `{ id, title, x, y, width, height }`. The tool checks the boxes and frame padding and returns `previewId` without moving anything. Instances and annotations are obstacles; previews cannot rename, remove or empty an existing frame.
4. Call `screenshot_canvas({ id, previewId, theme, viewport })` directly as the same caller. A private preview can move a hand-pinned position; `pinnedMoves` names the cards or frames needing approval. Inspect the image for overlap, clipping, truncation and inner scroll before you offer it. Spec-declared positions still require `proposal: true` when creating the preview.
5. Commit with `{ id, previewId, expectedLayoutRevision }` if `requiresProposal` is false. Otherwise add `proposal: true` to offer that saved preview for a signed-in editor to apply, reject or undo. Private previews stay invisible to editors until you offer them. Pins stay set. If the board changed (including a new pin) or the preview expired, reread, measure and preview again.

## Sizing and automatic layout

Pick candidate widths that suit the content: narrower for a focused note, wider for prose columns and comparison tables. Read the node's bounds; do not treat them as design targets.
- Give a table room to show the rows people need. Size it from measured headers, rows and surrounding space, and check real column text at the proposed width. Avoid forcing two neighboring cards to the same height if one would scroll or the other would be mostly empty.
- **Widescreen desktop default (`width > height`, ~16:9)**: CanvasView is a zoomable infinite canvas—don't stack two `1600px` cards vertically into a portrait board (`1600 × 2040`). Place a `440–520px` summary/control rail beside a `1200–1600px` table (`~2100 × 1180`, 16:9) and align sibling heights flush.
- **Auto-placement**: `edges` lay nodes out left-to-right (`flow`); without edges, nodes go in a widescreen `grid`.

People can unpin a field from the item's menu without moving anything.
Read `spec.nodes[].sizing` before writing `sizes`. For aspect cards copy `mediaFitSize` unchanged into the preview to size the viewport and leave room for captions. If absent, use `arrangeSize` for the whole-card ratio. Remeasure if the proof is stale; never pass raw `chrome` or `naturalHeight` as an aspect size. Check the photo before applying.
For a `fit-content` card, send `sizes: { cardId: { width, measuredHeight } }` with `naturalHeight` from a ready sample at that exact width. Omit `height` to keep following content; the preview checks the measured box and the live card can grow later without moving its neighbors. **Open full page** is available when blocked. `fill-rows` shows as many whole rows as the allotted height allows. A pinned size stays fixed until the person chooses **Reset size**.

## Direct operations

Pass the canvas `id` and any of these. They apply in this order: `sizes`, `scales`, `layout`, `positions`,
`align`, `distribute`. `nodes` limits `layout`, `align` and `distribute` to those node IDs, and
`spacing` sets the gap (default 40). Direct calls remain available on existing boards. A direct edit that names and changes a pinned field is refused. On boards without sizing rules or an applied preview, direct arranging can still carry pinned cards indirectly. A spec patch keeps cards and frames where people placed them and reports any requested placement it kept unchanged; offer a move with `arrange_canvas` using `preview: true, proposal: true`.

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
