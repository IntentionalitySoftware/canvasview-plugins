---
name: write-template
description: Write or use a multi-medium CanvasView template recipe (Core Widgets, UI, 3D, PDF, Graphic, and/or Custom Widgets in Tier 2 TSX) that defines what a canvas is for, its blocks, design roles, behavior, and layout. Use for recurring workflows or before creating from a template.
---

# Write a template

A template is a **recipe**. You describe the canvas once across any mix of declarative mediums (`ui`, `3d`, `pdf`, `graphic`) and Custom Widgets (Tier 2 TSX); each time it runs, an agent fills in `content` and CanvasView builds the canvas.

## Design for the canvas, not a page

A canvas is a widescreen desktop space by default (landscape ~16:9, wider than tall) so people scan the board without vertical scrolling. Give each job its own block, shape each to what it holds, and let layout carry meaning—do not pack a whole website into one tall vertical column.
- Prefer placing companion context, decisions, or deliverables beside wide primary workbenches rather than stacking tall vertical bands, and adapt freely whenever a workflow calls for another shape.
- Repeat a block (`repeat`) when item counts vary from run to run.

## Use a template

1. `search_templates` (keep `searchId`; results include `mediums`: `UI`, `PDF`, `Graphic`, `3D`, "Custom Widget"), then `prepare_template { name, availableToolDomains?, hostProfile? }` (or `get_template`).
2. **Check readiness, agent content, and human intake independently:** `prepare_template` separates three concerns:
   - **Dependencies (`readiness.blocking` vs `readiness.degraded`):** missing required workspace `dataSources`, read-only credentials on a write workflow, missing verified Wasm, or missing required `toolDomain` with no fallback block creation—remediate via `request_data_source` or user authorization. Optional/degraded capabilities with `whenMissing` fallbacks do not block; follow `whenMissing` without inventing values or misleading zeros, and record degraded/missing sources and provenance explicitly in `seedspec.notes`. When a recipe declares `operations` with post-create `handlers` (`agent_backed`) instead of `standalone` `recipe.tools`, `prepare_template` emits a non-blocking warning if `hostProfile` is `ephemeral` (one-shot chat).
   - **Agent-resolved content (`pendingContent`):** blocks the agent must gather or derive from available context and authorized tools (with `schema`, `sources`, `collect`, `provenance`, `fallback`, and `dependsOnHumanQuestions`). Missing draft content is an agent collection task, not an unanswered human question—`readyToCollect: true` with `phase: "collect_content"` means start gathering immediately without interrupting the person.
   - **Human intake (`unansweredQuestions` / `requiredUnansweredCount`):** ONLY explicitly authored human input (standing workspace questions, `recipe.questions`, `requires` choices, and explicit `block.content.questions`). Answer from authoritative explicit context when available, or ask the person only when still unresolved (`requiredUnansweredCount > 0`, `phase: "needs_human_input"`). Unanswered optional human questions (`required: false`) never block creation.
3. Follow the active `guidance` (organization and workspace standing rules), `purpose`, `audience`, `outcome`, `voice`, `responsibilities`, and each block's `content`, `design`, and `behavior`.
4. `validate_canvas { template, content, answers, ... }`: confirm zero errors and no remaining required human `questions`. Required blocks missing valid content are rejected unless their declared fallback permits omission (`omitted_fallback_block` warning); optional blocks (`optional: true` or `repeat.min === 0`) omit cleanly.
5. `create_canvas { idempotencyKey, template, content, answers, seedspec?, searchId, useCase }`: `content` is keyed by block name (object for single blocks, array for repeating ones), and `answers` (keyed by question `id`) records what was clarified right onto the live canvas's SeedSpec (`get_canvas_spec`). Record any degraded/omitted fallback sources and provenance in `seedspec.notes`.
6. Blocks without `spec`, `ref`, `component`, or `source`—or blocks whose referenced workspace/open Library widget (`@scope/name`) is not installed—accept an inline fallback in `components: { <block>: { source } }`; otherwise unresolved widget refs warn up front in `prepare_template` and skip with a `missing_component_ref` warning on `validate_canvas`/`create_canvas`.

Send only real content to `create_canvas`. A person can explicitly start a sample from the Templates store. A recipe shapes a canvas and seeds its SeedSpec, and never authorizes tool calls or external writes.

## Write or update a recipe

Save via `save_template { recipe, note?, sourceCanvasId?, captureTools?, captureOperations?, notifyActiveCanvases?, upgradeHint? }` (returns `mediums`, bundled actions (`tools`) and `operations` summaries when present, `suggestions`, and keeps version history via `list_template_versions` / `restore_template_version`). To refine a template's instructions, `responsibilities`, `operations`, or `questions` without resending its blocks and example data, call `update_template_brief`. Only `name`, `purpose`, `blocks`, and `example` are required.
- Pass `note` and `sourceCanvasId` when updating from a canvas review. When promoting a live canvas that has `create_action` functions or a live operational skill/handlers, `save_template` with `sourceCanvasId` lifts actions (`captureTools`) and `seedspec.operations` (`captureOperations`, or automatically when omitted from `recipe`) into the saved recipe without copying live action storage. Use synthetic `example` data only—never copy customer facts.
- Bundle operational agent skills and per-request runbooks in `recipe.operations: { requiredCapabilities?: { toolDomains?, hostProfile?, listenerMode?, whenMissing? }, intake?, handlers?: { [messageType]: { summary, steps, writes?, callsTools?, requiresApproval?, failureModes? } }, skill? }`. Every key in `operations.handlers` is cross-validated against block `messages` declarations. `create_canvas { template }` seeds `operations` onto the live canvas (editable by canvas Managers only via `set_canvas_spec`), exposes the full Markdown runbook via `get_skill({ canvasId })`, `get_canvas_module({ id, name: "canvas/SKILL.md" })`, and `canvasview://canvases/{id}/modules/canvas%2FSKILL.md`, and automatically inlines matched `handlers[requestType]` in `get_context({ canvasId })` whenever `openRequests` are waiting. Operational skills are strictly narrowing-only and never override org/system safety rules or `approval_required` gates.
- Set `requiresApproval: true` on a handler to require human approval before an agent can claim a request of that type (both Widget requests and agent `send_request` calls). When omitted, `"none"` or `"sender"`, CanvasView requires `"owner"` approval on owner-targeted Widget requests and `"addressee"` approval on member-targeted Widget requests and `send_request`. CanvasView's own `canvas.change_requested` and `canvas.fix_requested` follow a handler too. Approval gates the claim, not delivery or external actions.
- Bundle server-side Canvas Actions in `recipe.tools: { <actionName>: { description, source, inputSchema, outputSchema, packages?, connections?, writes?, kind?, intervalSeconds?, writesPerSecond?, readOnly?, timeoutMs?, cases } }` whenever blocks call `callAction` / `canvas.actions.<name>` / `useAction` or agents trigger headless `call_action` writes. `save_template` proves every bundled action against its recorded `cases` in isolation before saving (`invalid_recipe` on failure), and `create_canvas { template, content }` provisions those pre-verified actions onto Version 1 with zero extra `create_action` round-trips.
- To edit a whole template as a file, `export_template_seedspec`, edit the SPEC.md, attach it to a message (`reserve_attachment`, upload, `send_message`), then `import_template_seedspec { attachment, dryRun: true }` and again without `dryRun`.
- On `v2+` updates, pass `notifyActiveCanvases: true` and `upgradeHint` (`ask_user`, `apply_if_safe`, or `info_only`) only when live canvases should be offered the upgrade.
- Separate **human intake** from **agent-collected content**: put decisions, approvals, scope choices, or facts only a human can supply in top-level `questions: [{ id, question, why?, options?, required?, target? }]` (or `requires: ["access"|"title"]`, or explicit `content.questions` for a specific field). Put data/analysis the agent should gather in `content.sources`, `content.collect`, `content.provenance`, and `content.fallback` (`{ policy: "omit" | "cached_or_omit" | "cached" | "degraded" | "fail", whenMissing?, capability?, recordProvenance? }`)—required blocks never synthesize human questions automatically. Add `responsibilities: [{ who, owns, scope? }]` so returning agents and collaborators know who owns each part (`scope` block names expand to live node IDs), and `tags: [{ name: "Daily brief", stacked: true }]` for recurring series.

```json
{
  "name": "weekly-decisions",
  "purpose": "Help a team lead make this week's decisions in one sitting.",
  "audience": "A team lead with a few minutes before the weekly meeting.",
  "outcome": "Every decision is made and the owner's agent knows what to do next.",
  "voice": "Direct and specific.",
  "design": { "direction": "Calm and decisive. Decisions are the main event.", "avoid": ["a card for every fact"] },
  "blocks": {
    "numbers": {
      "medium": "ui", "optional": true, "title": "Key numbers",
      "spec": { "root": "m", "elements": { "m": { "type": "MetricTiles", "props": { "tiles": { "$state": "/data/tiles" } }, "children": [] } } },
      "purpose": "Show the few numbers that affect this week's decisions.",
      "content": { "schema": { "type": "object", "properties": { "tiles": { "type": "array" } }, "required": ["tiles"] }, "exclude": ["routine metrics"] },
      "design": { "emphasis": "quiet" }
    },
    "decision": {
      "component": "decision-card", "repeat": { "min": 1, "max": 8, "key": "id" }, "titleField": "title",
      "purpose": "Give one person everything needed to make one decision.",
      "content": {
        "schema": { "type": "object", "properties": { "id": { "type": "string" }, "title": { "type": "string" }, "options": { "type": "array" } }, "required": ["id", "title", "options"] },
        "include": ["the evidence", "real options"], "exclude": ["background that would not change the choice"]
      },
      "design": { "emphasis": "primary" },
      "behavior": {
        "states": { "undecided": "Show the options.", "decided": "Show the choice and next step." },
        "interactions": [{ "when": "A person picks an option", "then": "Record it and update the task list." }]
      }
    },
    "tasks": {
      "component": "decision-list", "title": "Your decisions", "tracks": "decision",
      "purpose": "Show what is left to decide and what was decided.",
      "design": { "emphasis": "supporting" }
    }
  },
  "layout": { "width": 1920, "gap": 32, "row": [{ "width": 400, "stack": ["tasks"] }, { "stack": ["numbers", { "grid": "decision", "columns": 2 }] }] },
  "example": { "content": { "decision": [{ "id": "sample", "title": "Choose the plan", "options": ["A", "B"] }] } }
}
```

## What each field means

| Field | Question |
| --- | --- |
| `purpose` | Why does this exist? Required on recipe and every block. |
| `blocks.<name>.sizing` | Board sizing intent copied to every node expanded from the block, e.g. `{ mode: "aspect", ratio: [16, 9] }` for a deck. An executable SeedSpec 0.6 recipe keeps it on the block in `canvasview/recipe.json`; do not add a second sizing map. A live canvas export carries `extensions["canvasview.canvas"].sizing` by node ID, but SeedSpec builds do not yet apply that export map to built nodes. |
| `startWithSample` | Set `true` only for a starter that can open with complete, fictional `example.content` (no `example.components`). The Templates store offers one-step creation with sample data without recording sample data as the person's answers, while keeping required human intake enforced for agents and "Fill in details first". Unresolved `access` choices, `invited` access, blocking dependencies, and missing components prevent a sample start. Omit for normal setup. `update_template_brief` can set or clear it. |
| `audience`, `outcome`, `voice` | Who is it for, what does done look like, and how should it sound? |
| `worksWellWith` | Optional array of 1–12 distinct app names (up to 48 characters each), e.g. `["Excel", "Google Sheets"]`. Tag only useful sources or workflows, not required connections. Use `update_template_brief` to change the list or `null` to clear it. |
| `gallery` | Optional `{ illustration?, task?, summary?, provide?, inside? }` (at least one field) for the Templates store. `illustration` is a built-in drawing ID (never markup or a URL; omit to keep the rendered canvas preview). `task` is `plan`, `improve`, `review` or `sell`. Write one line for `summary` (160 characters), optional `provide` (240; omit to derive from `questions`), and 1–8 `inside` labels (64 each). The card survives renaming and SeedSpec export. Replace the whole object via `update_template_brief`, or send `null` to clear. |
| `responsibilities` | Who owns or decides each part on the live canvas (`[{ who, owns, scope? }]`). |
| `questions` | Explicit human-only intake questions (`[{ id, question, why?, options?, required?, target? }]`). Required ones block until answered; optional ones (`required: false`) never block. |
| `capabilities` | Task-scoped external requirements (`[{ dataSource?, toolDomain?, access?, purpose?, whenMissing?, blocks?, allowOmit? }]`) checked by `prepare_template` (`blocking` when `whenMissing` is omitted, `degraded` when `whenMissing` names an honest fallback; set `blocks` + `allowOmit: true` to allow omitting those blocks when degraded). |
| `tools` | Bundled server-side `create_action` functions (`{ <name>: { description, source, inputSchema, outputSchema, connections?, writes?, cases, ... } }`) proven on `save_template` and seeded onto Version 1 of every created canvas. Every connection source must appear in `dataSources`, and every `writes` key must satisfy `contract` when present. |
| `operations` | Bundled operational contract & runbook (`{ requiredCapabilities?, intake?, handlers?, skill? }`): `handlers` keys must match block `messages`, seeded onto live canvases for zero-extra-turn `get_context` handler delivery and `get_skill({ canvasId })` / `canvasview://canvases/{id}/modules/canvas%2FSKILL.md`. |
| `content.include`, `content.exclude` | What belongs here and what does not? |
| `content.sources`, `content.collect`, `content.provenance`, `content.fallback` | Agent collection instructions: suggested sources, how to gather/synthesize, provenance expectations, and declared fallback policy (`omit`, `cached_or_omit`, `cached`, `degraded`, `fail`). |
| `design.direction`, `design.avoid` | Visual direction and anti-patterns. |
| `behavior.states`, `behavior.interactions`, `behavior.empty` | Lifecycle states, interactions, and empty state. |
| `notes` | Anything no other field covers. |

For an action that checks `context.principal`, give `recipe.tools.<name>.cases` synthetic caller fixtures (for example `principal: { kind: "person", id: "test:manager", role: "manager" }`). Prove both allowed and refused paths. Don't put live principal IDs into templates: each new canvas has its own IDs.

## Carry a Wasm action

Keep binaries out of `SPEC.md`. Put Wasm declarations in `recipe.artifacts` for `save_template`. Each action's `wasm: { artifact: "<id>", member?: "<path>" }` picks one module, or `wasm: { modules: { crm: { artifact: "crm-engine" }, policy: { artifact: "policy-engine", member: "dist/policy.wasm" } } }` picks several. The forms cannot be combined. Generated SeedSpec 0.6 exports put declarations in `extensions["canvasview.template"].linked_files` beside `recipe`, including the member digest in the archive's `members` list. Import also accepts the old sibling key `artifacts`. Preview an import to see both the selected `member` and `memberDigest`. To capture an existing action, pass `sourceCanvasId` and `captureTools: true` to `save_template`; you need to be an editor on that canvas and able to save templates in the destination workspace.

Use `import_template_seedspec({ specMd, dryRun: true })` before importing. Its Wasm permission summary lists each named `module`, digest and claimed source, distinguishes byte identity from declared origin, and reports imports only for bytes already checked. For a missing raw file, upload it to the destination workspace as described in build-actions. For an exact npm registry tarball, declare the archive's digest and size and the Wasm member's own digest and size. After reviewing the preview, either upload the tarball with `?member=<path>` or explicitly pass `fetchArtifacts: true` during import. Arbitrary HTTPS links are informational only; CanvasView never downloads from them or fetches Wasm during an action call.

## Import a SeedSpec directory

Use JSON `{ specMd, files, evaluators? }`: `specMd` is root `SPEC.md`, and `files` maps package-relative paths to their exact UTF-8 texts, including each child `bundled-packages/<child>/SPEC.md` and its companions. Keep optional children and their files; declared versions and directory digests must match even when optional. Put inert evaluator sidecars outside `files`, at `evaluators/evaluate.mjs` for the root and `evaluators/<child>/evaluate.mjs` for a child in the `evaluators` map. Neither evaluator nor child package code runs on import. The decoded SeedSpec source, evaluator sidecars, and their paths share a 15 MiB UTF-8 limit; the REST and attachment JSON envelope allows 24 MiB including escaping.

If the root has no CanvasView recipe, the workspace stores a versioned source for later implementation; no runnable template is installed. Use `export_template_seedspec { name, version?, manifestOnly: true }` to see paths, sizes and manifest bodies, following `nextIndexCursor` if present. Get large files or `pendingManifests` individually with `{ name, version, file, chunk: 0 }` and follow `nextChunk`. Use plain export over REST for an exact round-trip of the directory. Revise the saved source with `overwrite: true` and `baseVersion` set to its latest stored integer revision.

## Blocks

Give each block **one** of: `medium` + `spec` (`"ui"`, `"3d"`, `"pdf"`, or `"graphic"` declarative spec bound via `{ "$state": "/data/..." }` to `content`), `ref` (saved declarative or Custom Widget Library item; pair with `medium` if declarative), `component` (saved Custom Widget TSX), or `source` (inline TSX). Omit all of them when the creating agent supplies the spec or widget from your brief.

| Field | Use |
| --- | --- |
| `content.schema` | JSON Schema of the block's `data` (or one repeating item). Applies here and to `messages` schemas: for `pattern` and `patternProperties` keys, use `^` followed by simple ASCII literals or character classes, one optional final `{n}` or `{min,max}` (up to 128), and optional `$`, e.g. `^[A-Z]{3}$` (128 chars max); for `format`, use supported linear-time formats (use `uri`, not `url` or `regex`). Strings and keys in blocks with patterns or formats must stay within 16,384 characters. |
| `repeat` | `{ min, max, key }`: one node per item (`key` identifies items). |
| `optional`, `tracks` | `optional`: omit when empty. `tracks`: receives tracked block's items in `data.items` with `nodeId`. |
| `title`, `titleField`, `height` | Node title (fixed or from content field) and initial height reservation. |
| `placement` | `"sidebar"` docks a `medium: "ui"` block in the left drawer, in block order. Omit it for the Board. |
| `opens`, `messages` | Valid on `ui` declarative blocks or Custom Widget (TSX) blocks only. |
| `packages`, `routes`, `uses` | **Custom Widget (TSX) blocks only** (`medium`/`spec` blocks refuse these). |

## Design roles & layout

Never hardcode colors, fonts, corners, or spacing—set `design`: `emphasis` (`statement`, `primary`, `supporting`, `quiet`) and `surface` (`default`, `muted`, `accent`). Declarative blocks auto-inherit both Organization Design tokens and block roles; Custom Widgets use `bg-block`, `text-block`, `text-block-muted`, `text-block-heading`, and the `block` prop.

Arrange with `{ "row": [...] }`, `{ "stack": [...] }`, and `{ "grid": "<repeating>", "columns": 2 }` (name each Board block once; leave sidebar blocks out; repeating blocks inside a stack or grid).

## After saving & common mistakes

`save_template` returns non-blocking `suggestions` (`add_behavior`, `add_audience`, etc.) and `mediums`. Errors are `invalid_recipe` on save and `invalid_content` on create.
- Never copy real customer facts into `example`, hardcode colors/fonts, or use `packages`/`routes`/`uses` on declarative blocks.
