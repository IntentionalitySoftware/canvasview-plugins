---
name: arrange-canvas
description: Use when sizing, moving or aligning CanvasView nodes, previewing a layout, arranging frames or setting the Board or Split view.
---

# Arrange a canvas

`arrange_canvas` changes layout without a spec update or version bump. Read `get_canvas` for existing boxes, frames, `layoutRevision`, `sizing`, locks and pins. Coordinates are absolute, even in frames. Size is logical; the footprint on the board is `size × scale`.

## Fit the content

Aim for a landscape first view on desktop. Use the width to keep the main work, controls and results in view together. Size each node for its content, including portrait formats.

Give real text, rows and controls room before introducing inner scroll. `measure_nodes({ id, nodes: [{ id: "orders", widths: [640, 960] }] })` tests candidate widths. `minContentWidth` is the narrowest **tested** fit. Pending and unsupported samples aren't measurements.

- **Content nodes:** `size: { width, height? }` (160–3200 wide, 80–2400 high). Omitted height reserves 240 until measured. A fixed size set by `arrange_canvas` scrolls if content outgrows it.
- **`fit-content`:** in a preview send `sizes: { orders: { width, measuredHeight } }` using a ready sample's `naturalHeight` at that width. Omit `height` to keep following content. Later growth won't move neighbors; **Open full page** is available when blocked.
- **`fill-rows`:** use the measured row and viewport sample. The card shows the whole rows that fit, not necessarily every record.
- **Media:** declare `sizing: { mode: "aspect", ratio: [16, 9] }` for a 16:9 video, or `ratio: "native"` for readable intrinsic dimensions. For TSX, mark a lone root image or video `data-aspect-primary`. Compound bodies and opaque embeds need an explicit ratio. Copy `mediaFitSize` into a preview unchanged to fit the viewport plus captions, or `arrangeSize` for the whole-card ratio. Remeasure stale samples; `naturalHeight` and `chrome` aren't aspect sizes.
- **Scale:** `0.2` to `1` for content nodes. Only scaled-down tiles switch views with `viewportZoom × scale`: full at 0.35, Compact at 0.2, Far below. A `compact` declarative `ui` spec shares data and state, interactive in Compact and view-only in Far. Without it, reduced views show a zoom target.

## Preview and apply

1. Send `arrange_canvas({ id, preview: true, expectedLayoutRevision, positions, sizes, frames, newFrames })` with only the changes. New frames take `{ id, title, x, y, width, height }`. Instances and annotations are obstacles. A preview cannot rename, remove or empty an existing frame.
2. Inspect the proposed layout with the direct `screenshot_canvas({ id, previewId })` as the same caller. Check the image across the board and inside widgets for overlap, clipped labels and unnecessary scroll. The preview is private and hasn't moved anything.
3. Commit with `arrange_canvas({ id, previewId, expectedLayoutRevision })` if `requiresProposal` is false. Otherwise add `proposal: true` to offer it for a signed-in editor to apply, reject or undo. If the preview expires or the board changes, reread and preview again.

Keep locked items and pinned sizes and memberships intact. `pinnedMoves` identifies hand-positioned items needing approval. Spec-declared positions require `proposal: true` at preview time too. Pins stay set; only a person can unpin or reset size.

## Direct changes

For direct `arrange_canvas` calls, operations apply in order: `sizes`, `scales`, `layout`, `positions`, `align`, `distribute`. Use `nodes` to scope layout, alignment or distribution. For example, to level two nodes without changing their order:

```json
{ "id": "<canvas id>", "nodes": ["costs", "choice"], "align": "top", "distribute": "horizontal" }
```

Layouts are `flow`, `grid`, `row` and `column`. Automatic placement uses left-to-right flow with edges, grid otherwise. `spacing` defaults to 40. Check the returned boxes: alignment and distribution may overlap unselected nodes. Direct changes to named pinned fields are refused; on boards without sizing rules or an applied preview, indirect moves can still carry pinned items. Answered or closed canvases reject arrangement.

## Frames and plans

- A frame clips overflow. Whole-board layout arranges frames and loose nodes, not frame contents. Use `within` for members; it never grows the frame. Explicit frame sizes need both dimensions (240–6000 wide, 160–4000 high).
- `positions` on a frame moves its members too. A partly outside member stays clipped; one wholly outside leaves. Set `frames: { itemId: frameId }` for nodes, instances or annotations, or use `null` to take one out. A hand-drawn frame can be targeted this way, not by a spec's `frame` field.
- `read_frame` lists members; `query_board` filters across item types. A template `plan` places nodes as measurements arrive until someone moves one. Tidy returns to the plan. Replace or remove it with `patch_canvas` → `set` (`plan: null` to remove).

## Board, Split and Focus

`view: "board"` shows spatial layout. `view: "split"` opens tabs in 1, 2 or 4 areas. For example, `panes: { areas: 2, tabs: [["terms"], ["approval"]], sizes: [60] }` gives the left side 60%. Each node appears at most once. For four areas, sizes are `[top, top left, bottom left]` (10–90%); omit for even splits.

Shared defaults don't replace a person's saved arrangement. Small screens use their one-area layout. Hidden tabs unmount, so only persisted values survive. `/c/<canvas>/<node>` opens a single widget in Focus.
