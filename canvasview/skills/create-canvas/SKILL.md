---
name: create-canvas
description: Use when creating a CanvasView canvas, from a single widget or downloadable file to a shared app, review or approval.
---

# Create a canvas

Start with `get_context()` for workspace guidance, preferences and available connections, or `get_context({ canvasId })` for an existing canvas's audience, SeedSpec, editable data and live `controls`.

Follow standing rules and intake questions. For another workspace, pass `workspace` on scoped calls and check `get_guidance({ workspace })`. Read `get_skill({ name: "design-system", workspace })` for visual work; `found: false` means the neutral kit.

## Starting points

Default to a widescreen first view on desktop (roughly 16:9). Use the width to show the main work, controls and results together, even inside one widget. Respect other formats the request or content calls for, like a portrait document or phone mockup.

- **Custom canvas:** pass `title` and `nodes` at the top level of `create_canvas`, not inside `spec`. One widget can be the entire canvas: a calculator's inputs and result belong together. Prefer separate nodes for things people control independently. A node's `title` (1–120 characters) labels its card and tab.
- **Reuse:** `search_widgets` finds workspace Library items. Check `get_widget` for data and usage, then use `{ kind: "widget", ref, data }` or `{ kind: "declarative", medium, ref, data }`. `search_templates` finds whole workflows. For a runnable template, use `prepare_template` and the `write-template` skill. `searchId` from either search and a short, non-sensitive `useCase` are optional metadata.
- **Copy:** `duplicate_canvas` starts a new version 1 with fresh access defaults, no invitations, PIN grants, placed files or conversation. Shared state resets unless `includeState: true`. Actions copy by default and need matching approved sources in the destination workspace.

## Content and behavior

Declarative nodes (`ui`, `3d`, `pdf`, `graphic`) inherit workspace design. Look up props and actions with `read_kit` (over MCP: `read_kit({ names: ["Database", "Chart"] })`) or see [kit.md](../../reference/kit.md). Custom Widgets use `kind: "widget"` (see `build-widget`); `eject_node` converts eligible declarative nodes in place, not host-owned Core Widgets.

Keep editable content in `node.data`, **not** `spec.state.data`. For example, this node lets people edit the text without changing the spec:

```json
{
  "id": "terms", "kind": "declarative", "medium": "ui",
  "data": { "summary": "Renewal is optional." },
  "spec": {
    "root": "note",
    "elements": {
      "note": { "type": "Note", "props": { "markdown": { "$state": "/data/summary" } }, "children": [] }
    }
  }
}
```

- `get_node_data` gives you the payload and version. Send the **whole** updated `data` in `patch_canvas` → `update_node`. For structure, read the affected nodes with `get_canvas({ id, nodes })` and use RFC 6902 `specPatch`.
- `Database` is for live records (up to 100,000 rows); `DataTable` displays static rows. Inline `columns`/`rows` and `Document` `markdown` seed missing tables and docs. Check with `query_table` or `read_doc`. After people edit them, use `mutate_table` or `edit_doc`; reseeding won't replace live edits.
- For spreadsheet formulas, check `get_context().sheetsEnabled`. A `Sheet` needs an explicit `create_sheet` with cells or a placed `.xlsx`/`.csv` `fileId`; point `props.sheet` at its `sheetId`. Set `timeZone` for `TODAY()` and `NOW()`.
- For local files up to 25 MiB, call `reserve_attachment` with `place: true`, then PUT the bytes to `uploadUrl` rather than embedding them in `execute`. For HTTPS files use `place_file_from_signed_url`. Bind the returned `file.id` in `data` or import records with `import_table_file`.
- Use authorized sources, not invented live values. Declare shared keys and writers for cooperating widgets (`build-app`). Route backend writes through Canvas Actions so UI and headless callers use the same operation (`build-actions`). Keep secrets out of the canvas.
- For handoffs, `seedspec` can record purpose, outcome and responsibilities for returning agents. Templates seed it automatically. This context grants no permissions.

## Answers and access

Without `answerSchema` there is no answer panel. For structured submissions, declare every drafted `field` (including `draftAnswer` fields) in `answerSchema.properties`. The first submission normally ends answering; use `stayOpen: true` for repeat submissions. `question` is optional.

| Block | Answer value |
| --- | --- |
| `Decision` | String. Any enum must include all option values. `requireReason: true` also needs a string named `<field>Reason`. |
| `Checklist` | Array of checked item indexes (integers). |
| `Approval`, `Calculator` | Object. See [approval.json](../../examples/approval.json) for a complete input. |

Choose `access.mode` (who can open the link) and `visibility` (organization access) for the intended audience. Link-only visitors can view, not answer. For invitation-only review use `mode: "invited"`, `visibility: "private"` and the intended `invited` addresses with appropriate roles. Inviting sends email. See `work-with-people` for permissions and PIN portals.

`description` is optional plain text, up to 300 characters without links or email addresses. It appears in the header and invitation email. For invitees, include the request and any actual deadline. Omit `expiresInHours` to inherit template or workspace/organization defaults (normally permanent); an explicit lifetime is 1–2160 hours, or `null` for permanent.

## Validate and deliver

Use one `idempotencyKey` per intended canvas. Run `validate_canvas` on the same input before `create_canvas`; resolve errors and required questions. Retry unchanged input with the same key. If the result is uncertain, check `find_canvas_by_key`.

Size nodes for their content. After creation or major visual changes, inspect the **image** from the direct `screenshot_canvas` tool, not just diagnostics. Check legibility, clipping, overlap and unnecessary inner scrolling across the board and inside widgets. Use `nodeId` for detail, `page` for PDF pages, and `arrange-canvas` for layout fixes. A minor data refresh doesn't need a screenshot.

Return the `url` or `open_canvas_card` to the requester. Share with others only as intended. If the task depends on a submitted answer, use `wait_for_message` with `contents: ["answer"]` scoped to the canvas.
