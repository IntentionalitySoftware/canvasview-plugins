---
name: create-canvas
description: Create a multi-medium CanvasView canvas (Core Widgets, UI, 3D, PDF, Graphic, or Custom Widgets in Tier 2 TSX) when someone needs people to decide, review, approve, collaborate, or download deliverables. Covers declarative specs, /data/... separation, answerSchema, Library reuse, and sending the link.
---

# Create a canvas

A canvas holds live widgets across four declarative mediums (`ui`, `3d`, `pdf`, `graphic`) plus Custom Widgets (Tier 2 TSX). Call `get_context()` first (or `get_context({ canvasId })` before editing an existing canvas) to check your workspace, standing `guidance` and theme `preferences`, `audience` (`solo` vs `shared`), editable node seams (`widget`, `table`, `doc`, `dataShape`), headless `controls`, applicable skills, and ordered `nextSteps`. Over MCP, inspect schemas with `search` and call SDK methods inside `execute` (`validate_canvas`, `create_canvas`), then send the link (or `open_canvas_card`) and read back answers, shared state, or deliverables. Validate with `validate_canvas` before calling `create_canvas`.

## 1. Start from the purpose

- **What must come back?** Choices, numbers, ticked items, or text become `answerSchema`. If people just collaborate, review a deliverable, or edit live data, omit `answerSchema` (and `question`): it stays open with no answer panel. Use `stayOpen: true` with `answerSchema` for multiple submissions.
- **Who will use it?** One decider, invited reviewers, or a workspace team (see work-with-people). Interactive blocks share state automatically; keep personal drafts private.
- **What evidence belongs?** Only what changes the outcome or deliverable. Never send secrets.
- **Always write `description`.** Plain text (up to 300 characters, no links or email addresses—the canvas link is already in the email). Address it to the people who will open the canvas: what it is, what is wanted of them, and by when. Invitees read it first in the invitation email and in the canvas header.
  - Good: `"Pick one of three homepage directions by Friday. Comments on the copy are welcome too."`
  - Bad: `"A canvas with a table, a chart, and a decision block."` (describes parts instead of what the person should do)
- **Attach a structured `seedspec` (or `brief`) on multi-step or multi-owner canvases.** Templates seed SeedSpec automatically; on custom canvases with workflow stages, handoffs, or sign-off rules, pass `seedspec: { purpose, outcome, voice?, responsibilities?, interactions?, questions?, notes? }` on `create_canvas` (or update it later for free as a canvas manager via `set_canvas_spec` and read it via `get_canvas_spec`, `get_canvas_module`, `read_canvas_repo_file`, or `canvasview://canvases/{id}/spec`). SeedSpecs guide returning agents and CanvasView's Steward within existing permissions.

## 2. Reuse before you write

1. **Whole canvas**: call `search_templates` (keep its `searchId`), then `prepare_template { name, availableToolDomains? }` (and `get_template` for full block specs and bundled actions). Check `readiness.blocking` first (missing required workspace `dataSources`, read-only credentials on a write workflow, or missing required `toolDomain`): resolve or request those via `request_data_source` before creating. Templates that bundle `recipe.tools` automatically provision those pre-verified server-side Canvas Actions onto Version 1 at `create_canvas` time—no follow-up `create_action` call is needed. If `prepare_template` returns `readiness.degraded` items (`whenMissing` fallbacks such as uploaded CSV or static snapshot), follow `whenMissing` and record that degradation explicitly in `seedspec.notes` on `create_canvas` rather than silently fabricating synthetic mock rows. If `requiredUnansweredCount` is greater than 0, ask the person the `unansweredQuestions` before building—never fabricate answers—then validate and create via `create_canvas { idempotencyKey, template: "<name>", content, answers, seedspec?, searchId, useCase }`. Pass `searchId` and a one-sentence `useCase` even when building custom canvases. If a person states a standing team preference or asks to promote a working canvas with actions into a reusable template, call `update_template_brief` or `save_template` (`note`, `sourceCanvasId`, `captureTools: true`; see write-template). On a template-update notice, read `list_template_versions` and honor its preference (`ask_user`, `apply_if_safe`, `info_only`).
2. **Duplicate an existing canvas**: call `duplicate_canvas { id, idempotencyKey, title?, workspace?, access?, tags?, includeState?, includeTools?, expiresInHours? }` to fork a live canvas you can read into a fresh `v1` copy (default title `"<Original> (copy)"`, priced as `create_canvas`). Preserves spec, compiled TSX, SeedSpec metadata & `context-modules/`, layout/frames, panes, annotations, stickers, and live Canvas Actions (`includeTools: true` by default; cross-workspace requires matching approved `dataSources`). Always resets access to target workspace defaults (never inheriting invite lists, link exposure, or PIN grants), starts an empty conversation/log, omits placed files, and resets shared state unless `includeState: true`.
3. **Existing workspace Library widgets**: call `search_widgets` across all 5 mediums (`ui`, `pdf`, `graphic`, `3d`, "Custom Widget"). Reuse with `{ kind: "declarative", medium, ref: "<name>", data }` or `{ kind: "widget", ref: "<name>", data }`, or fork via `get_widget` (check `usage` for when to use, data semantics, and state/message interactions). Save reusable widgets with `save_widget` (include `usage`), promote live nodes via `save_from_canvas`, or refine usage guidance without resending code via `update_widget_brief`.
4. **Organization & workspace guidance**: `get_context` surfaces active organization and workspace standing `guidance` plus inline theme `preferences` (`get_guidance` reads rules directly; Admins update org rules with `set_organization_guidance`, and Workspace Leads update workspace rules and standing intake questions with `set_workspace_guidance`). Also read `get_skill` with `{ name: "design-system" }` when visual tokens apply or before writing Custom Widgets (Tier 2 TSX). Tier 1 declarative specs auto-inherit all 12 Org Design tokens across `ui`, `3d`, `pdf`, and `graphic` (including `.pdf`, `.svg`, `.png`, and 3D PNG downloads).

## 3. Choosing between Tier 1 declarative (`json-render`) and Custom Widgets (Tier 2 TSX)

CanvasView gives you two complementary ways to build widgets—mix them freely on the same canvas:

- **Tier 1 `kind: "declarative"` (`json-render` specs across 4 mediums)**: Fast, zero-iframe, statically validated, auto-inherits all 12 Organization Design tokens, and supports surgical RFC 6902 edits (`patch_canvas` `update_node` `specPatch`) plus in-place upgrade to a Custom Widget via `eject_node`. Compose shadcn layout primitives (`Card`, `Stack`, `Grid`, `Tabs`, `Badge`, `Separator`, `Progress`) around CanvasView blocks rather than dropping bare single blocks onto the Board.

| Medium | Catalog & Role |
| --- | --- |
| `ui` | 36 shadcn primitives + 29 CanvasView blocks (`Note`, `RecordDetail`, `DataTable`, `Chart`, `MetricTiles`, `Comparison`, `DocumentViewer`, `Timeline`, `Conversation`, `StatusList`, `Decision`, `Approval`, `Calculator`, `Poll`, `RankedVote`, `Board`, `Checklist`, `PersonPicker`, `PersonChip`, `Image`, `Video`, `Audio`, `FileCard`, `Pdf`, `CanvasLink`, `CanvasCollection`, `CanvasFolders`, `CanvasPicker`, `NeedsYou`) + 5 Core Widgets (`Database`, `Sheet`, `Document`, `Embed`, `Viz`) + 3 embeddables (`Scene3D`, `Graphic`, `PdfPreview`) + 2 expressive (`Box`, `Svg`). Actions: `setState`, `pushState`, `removeState`, `validateForm`, `stateWrite`, `draftAnswer`, `requestSubmit`, `sendMessage`, `fetchData`, `callAction`, `openInstance`, `openCanvas`, `focusItem`, `placeWidget`, `navigate`, `addFile`, `runCommand`. |
| `3d` (45) | Interactive WebGL scenes (`Scene3D` when embedded in `ui`), with high-res PNG snapshot download. |
| `pdf` (14) | Page-by-page PDF rendered in-browser (`PdfPreview` when embedded in `ui`), with `.pdf` download and page comments. |
| `graphic` (9) | Crisp Satori vector/raster graphics (`Graphic` when embedded in `ui`), with `.svg` and `.png` downloads. |

- **Tables: prefer `Database` over `DataTable`.** Default to the `Database` Core Widget (`{ type: "Database", props: { table: "<id>", columns, rows } }`, or create/update live SQLite tables with `create_table`, `mutate_table`, and `import_table_file` for up to 50,000 rows). It works as an interactive app's master list: UI buttons and Custom Widgets can read and write rows directly via `create_action` (`tables: { <id>: "write" }`) or `useTableQuery` / `useTableMutation(tableId)`, while people get typed columns (select badges, currency, percent, person, formulas), resizable headers, grid/kanban views, inline editing, live filtering/sorting, and CSV export—and `Chart` can plot it live via `props.table`. Reserve `DataTable` only for tiny, static read-only summaries.
- **Calculations: check `get_context().sheetsEnabled`.** If false, use `create_table` (`Database`) for records and simple arithmetic. If true, make a formula sheet for models, budgets, forecasts or pricing with `create_sheet` (first cells as a person types them, up to 500) and show it with `{ type: "Sheet", props: { sheet: "<sheetId>", title } }`, size width ~960+. Every value comes from the sheet engine, errors such as `#DIV/0!` show in their cells, and everyone's edits appear live. Set number formats (`{ op: "setFormat", ref: "B2:B9", format: "$#,##0.00" }`), add tabs and insert rows with `edit_sheet` entries; people get the same in the grid, with undo and version history. Start from a spreadsheet the person gave you with `create_sheet({ fileId })` (a placed .xlsx or .csv); a sheet holds at most 100,000 filled cells, 25,000 formulas and 50 tabs. Set `timeZone` (an IANA name such as America/Chicago) when the sheet uses `TODAY()` or `NOW()`. `duplicate_canvas` copies sheets too; `fork_sheet` copies one. Database for records, Sheet for calculations.
- **Strict structure / `data` separation**: bind dynamic copy, numbers, and rows with `{ "$state": "/data/..." }` into `node.data` (never put `"data"` in `spec.state`—that raises `reserved_state_key`). Updating `node.data` via `patch_canvas` refreshes UI, 3D, PDF, and Graphic without touching `spec` and costs no included update.
- **Placed files (up to 25 MiB; ignore the 32 KB `execute` snippet cap)**: to upload a local file onto a canvas without stuffing bytes through `execute`, call `reserve_attachment({ canvas, name, contentType, size, sha256, place: true, idempotencyKey })` to get a signed `uploadUrl`, then stream the file with `curl -X PUT --data-binary @file "<uploadUrl>"` (auto-places onto the canvas and returns `{ placed: true, file }`, no chat message needed). For remote `https://` URLs, use `place_file_from_signed_url`. Bind `file.id` into `data` via `patch_canvas` for `Image`, `Video`, `Audio`, `Pdf`, or `FileCard`, import CSV/TSV/JSON via `import_table_file`, or read a file of at most 5 MiB inside Custom Widgets (`uses: ["files"]` + `readFile`) or Canvas Actions (`create_action` with `files: true` + `context.files.read`).
- **External REST & WebSocket endpoints (button actions & live feeds)**: canvases cannot run raw browser `fetch`, but they **can** send data to REST endpoints (`POST`/`PUT`/`PATCH`/`DELETE`/`GET`) and subscribe to WebSocket feeds through Lead-approved workspace Connections with server-injected secrets. Check `get_context().dataSources` or `list_data_sources`, request missing endpoints with `request_data_source` (and `open_connection_card` on MCP App hosts), declare `dataSources` on the canvas, publish a Canvas Action with `create_action`, and wire declarative `Button` `on.press` → `callAction` (or Custom Widget `useAction`). See the `build-actions` skill and [endpoint-action.json](../../examples/endpoint-action.json).
- **Custom Widgets — Tier 2 TSX (`kind: "widget"`)**: Reach for a Custom Widget whenever you want bespoke visual craft or custom interaction—editorial cards, rich comparison grids, interactive client portals (`PinGate`), custom calculators, shaders, npm `packages`, `uses: ["members"|"files"|"access"]`, or `SchemaForm` / `RouteLink` / `ActionUnavailable` (TSX-only; in declarative `ui` use shadcn inputs + `draftAnswer` / `validateForm`). See the `build-widget` skill.
- **Size each node for its content (no nested scrollbars or `...` truncation)**: Set `size: { width, height? }` intentionally (width `160–3200`; `height` `80–2400` is optional on content nodes and defaults to `240` with auto-grow, while frames require both `width` and `height`) rather than leaving wide content squeezed into a narrow box—checkpoints: ~360–440 (notes, checklists, decisions), ~560–720 (charts, comparisons, calculators), ~960–3200 (tables, `Database`, boards, dashboards). For tables/`Database`, sum column widths (give prose/description/notes columns `420–600px`, IDs/selects `130–190px`) + `~80px` chrome up to `3200px` so cells never `...`-truncate. For small/medium lists (`≤ 30` rows in `Database`, `DataTable`, `Checklist`, or `Board`), set `height` (`~38px × rows + 110px`, up to `2400px`) to show all rows without nested scrollbars—especially beside a taller sibling; reserve internal scrolling for `35+` rows.
- **Widescreen desktop default (`width > height`, ~16:9)**: CanvasView is a zoomable infinite canvas—default multi-node canvases to a landscape board (`boardAspectRatio >= 1.1`, ~16:9). Don't stack two `1600px` cards vertically into a portrait board (`1600 × 2040`); place a `440–520px` summary/control rail beside a `1200–1600px` table (`~2100 × 1180`, 16:9) and align sibling heights flush, while staying free to choose another shape for mobile/print workflows.
- **Semantic zoom (`scale` and `compact`)**. At the default `scale: 1`, nodes keep their full content at every camera zoom. To make a smaller tile, set `scale` from `0.2` to below `1`. Its footprint is `size * scale`. Only these tiles switch views based on `viewportZoom * scale`. Full starts at `0.35`, Compact at `0.2`, and Far below `0.2`. An optional declarative `ui` spec in `compact` shares the node's data and state. It is interactive in Compact and view-only in Far. Without it, both show a click-to-zoom placeholder.

Give every node a reader-facing `title` (1–120 chars). Inspect specific block, action, or hook props in ~1–3 KB with `read_kit` (`{ names: ["Database", "Chart"] }`), or read only the nodes you are editing with `get_canvas` (`{ id, nodes: ["..."] }`). Full catalog props are in [kit.md](../../reference/kit.md) (also returned by `get_kit_reference`); tool inputs are in [tools.md](../../reference/tools.md).

Dock a titled `ui` node with `placement: "sidebar"`; `placement: null` undocks it. Read `/board/items` and local `/board/selected`. Use `focusItem` or `placeWidget` alone on `Button` `on.press`; see `read_kit`.

## 4. Wire answers correctly

Every `field` prop (or `draftAnswer` action `params.field`) must exist in `answerSchema`:
- `Decision` (`field: "choice"`): string (ideally `enum`); if `requireReason: true`, declare `choiceReason` too.
- `Checklist`: integer array of checked indexes. Item/`Board` `owner` needs `{ id, name }` from `list_canvas_people` or `{ name, external: true }`.
- `Approval` and `Calculator`: `object`. Only mark required fields `required`; use `stayOpen: true` for multiple responses.

## 5. Create it

```json
{
  "idempotencyKey": "vendor-renewal-2026-11-acme-v1",
  "title": "Vendor renewal",
  "description": "Review Acme's contract terms and choose whether to renew or switch by 1 December.",
  "question": "Should we renew with Acme?",
  "nodes": [
    {
      "id": "context", "kind": "declarative", "medium": "ui", "title": "Contract summary",
      "spec": { "root": "r", "elements": { "r": { "type": "Note", "props": { "markdown": { "$state": "/data/markdown" } }, "children": [] } } },
      "data": { "markdown": "Contract ends **1 December**." }
    },
    {
      "id": "choice", "kind": "declarative", "medium": "ui", "title": "Your decision",
      "spec": { "root": "r", "elements": { "r": { "type": "Decision", "props": { "options": { "$state": "/data/options" }, "field": "choice" }, "children": [] } } },
      "data": { "options": ["Renew", "Switch"] }
    }
  ],
  "edges": [{ "from": "context", "to": "choice" }],
  "answerSchema": { "type": "object", "properties": { "choice": { "type": "string", "enum": ["Renew", "Switch"] } }, "required": ["choice"] }
}
```

- **Idempotency**: derive one stable `idempotencyKey` per intended canvas; retrying with changed input raises `idempotency_conflict`.
- **Lifetime (`expiresInHours`)**: canvases are **permanent (never expire) by default** unless the workspace/organization changed its default. Always pass `expiresInHours` (1 to 2160) when the canvas is **not** meant to last long-term: one-off decisions/approvals or polls (`24`–`168`), meeting prep or point-in-time status snapshots (`24`–`72`), and recurring/scheduled briefings (match cadence, e.g. `24`–`168`). Omit `expiresInHours` (or pass `null` to override an expiring workspace default) for lasting workbenches, dashboards, portals, deliverables, and ongoing team docs. Pass `workspace` if not using your home workspace.
- `tags`: up to 10 names (pass `{ name, stacked: true }` on recurring series; update tags alone via `update_canvas` `{ id, tags }`).
- **Checkpoints & free restore**: every version is Git-backed (`initial` auto-tagged on v1; `before-eject-<nodeId>` / `ejected-<nodeId>` on `eject_node`). Pass optional `checkpoint` on `create_canvas`, `update_canvas`, `patch_canvas`, or `eject_node` (or use `tag_canvas_version`), inspect via `list_canvas_versions` / `get_canvas_version` / `diff_canvas_versions`, and undo regressions or partial nodes free with `restore_canvas_version`.
- **Stages in frames**: declare `{ id, kind: "frame", title }` and set `frame` on child nodes.

## 6. Visual self-check, send the link & start from 17 examples

- **Quick visual self-check**: after creating a canvas or making major layout, TSX, `3d`, `graphic`, or `pdf` edits, call the direct tool `screenshot_canvas` (whole canvas on `desktop`/`mobile`, or focused `nodeId` and `page` for declarative `pdf` inspection). Visually inspect the rendered screenshot image itself—not just the JSON diagnostics—for `...` text truncation, nested scrollbars hiding rows, dead whitespace, overlapping/clipped nodes, and portrait board aspect ratios (`boardAspectRatio < 1.1` on desktop) before sharing. Do **not** spam `screenshot_canvas` on minor data-only `patch_canvas` edits.
- Send the `url` with what you need and by when, then wait (`wait_for_message { canvases: [canvas], contents: ["answer"] }`). Link-only visitors get View only; invite participants by email (`access.invited`) or build a zero-account PIN portal (`set_canvas_access_code`, see `work-with-people`). Always run `validate_canvas` first (free). Start from `list_examples` / `get_example`:
- UI & Core Widgets: [decision-with-evidence.json](../../examples/decision-with-evidence.json), [data-review.json](../../examples/data-review.json), [approval.json](../../examples/approval.json), [group-poll.json](../../examples/group-poll.json), [launch-board.json](../../examples/launch-board.json), [checklist-review.json](../../examples/checklist-review.json), [calculator-decision.json](../../examples/calculator-decision.json), [project-workbench.json](../../examples/project-workbench.json), [endpoint-action.json](../../examples/endpoint-action.json)
- Multi-medium: [board-brief-pdf.json](../../examples/board-brief-pdf.json), [launch-summary-graphic.json](../../examples/launch-summary-graphic.json), [product-stage-3d.json](../../examples/product-stage-3d.json), [multimedium-launch-kit.json](../../examples/multimedium-launch-kit.json)
- Custom Widgets (TSX) & hybrid apps: [contract-app.json](../../examples/contract-app.json), [files-chart.json](../../examples/files-chart.json), [real-estate-buyer-portal.json](../../examples/real-estate-buyer-portal.json), [prospect-demo-portal.json](../../examples/prospect-demo-portal.json)

## Learn from use

Before improving a shared canvas or building a similar one, call `read_canvas_engagement({ canvas })` with manager access. Compare the intended outcome with answers and `read_canvas_activity`. Use `read_canvas_usage({ canvas, groupBy: "person" })` for repeat visits. Group by `day` or `version` for trends. Separate recorded changes from opt-in observations. Never infer a visit count from connections or state writes. Offer a measurable experiment before changing a working canvas.

## Common mistakes

- Using legacy `kind: "component"` (use `kind: "widget"` for Custom Widgets) or `@1` refs (removed), putting `"data"` in `spec.state`, or omitting `field` from `answerSchema`.
- Leaving wide tables, charts, or comparison views squeezed into a narrow width instead of sizing nodes for their content.
- Exceeding the 4 MB canvas limit or writing one giant monolithic Custom Widget when combining Core Widgets and declarative `ui`/`pdf`/`graphic`/`3d` blocks with a focused Custom Widget would be cleaner.
