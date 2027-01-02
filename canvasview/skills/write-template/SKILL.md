---
name: write-template
description: Use when creating a canvas from a template, saving a reusable recipe or importing a SeedSpec package into a workspace.
---

# Canvas templates

A runnable template turns `content` into canvas nodes and seeds a live SeedSpec. A recipe-free SeedSpec (`implementationRequired: true`) is source for a build, not a `create_canvas` template. Neither grants tool or write permissions.

## Use a recipe

`search_templates` finds workspace recipes and sources. Use `templateSource: "canvasview"` to select a provided original over a workspace copy. Call `prepare_template({ name, workspace, templateSource, availableToolDomains, hostProfile })` for the chosen recipe. `get_template` gives full block specs when needed.

| Result | Meaning |
| --- | --- |
| `readiness.blocking` | Resolve missing dependencies before creation: e.g. a required Connection or write method, verified Wasm or tool domain. Request missing Connections with `request_data_source`. |
| `readiness.degraded` | Follow the declared `whenMissing` or block fallback. Record missing sources, omissions and provenance in `seedspec.notes`. Never invent live values or substitute zeros. |
| `pendingContent` | Gather or derive from authorized sources according to the block schema, `collect`, `provenance` and `dependsOnHumanQuestions`. Missing content isn't a question for the person. |
| `unansweredQuestions` | Use explicit answers already in context. Ask only for unresolved required human input, including standing workspace questions. Optional questions don't block creation. |

For `validate_canvas` and `create_canvas`, pass the same `idempotencyKey`, `template`, target workspace, `content` keyed by block name (object or array for `repeat`), and `answers` keyed by question ID. Pin `templateDigest` to `prepared.template.package.digest` from preparation and retain the selected `templateSource`. Include `searchId` when using a search result.

Create only after validation passes and required intake is resolved. Required blocks need real content unless a declared fallback permits omission (`omitted_fallback_block`). For an absent Library widget or a block without an implementation, `components: { <block>: { source } }` supplies inline TSX. Check `missing_component_ref` warnings for skipped blocks. Inspect the rendered result before delivery (see `create-canvas`).

## Author a recipe

`save_template` requires `recipe` with `name`, `purpose`, `blocks` and a **synthetic** `example`. Never copy customer facts or live principal IDs into examples. Each block needs its own `purpose`.

- **Implementation:** choose `medium` + `spec` (`ui`, `3d`, `pdf`, `graphic`), Library `ref` (with `medium` for declarative), saved TSX `component`, or inline TSX `source`. Omit these for a block filled by the creating agent. Only TSX blocks take `packages`, `routes` or `uses`. `opens` and `messages` work on `ui` and TSX.
- **Data:** `content.schema` describes one block's data or one repeated item. Bind declarative content with `{ "$state": "/data/..." }`. The schema pattern and format limits in `build-widget` apply here and to `messages`.
- **Repetition:** `repeat: { min, max, key }` makes one node per item. `titleField` reads its title from content. `tracks: "orders"` gives another block the expanded orders in `data.items`, including `nodeId`. `optional: true` or `repeat.min: 0` allows omission.
- **Intake:** use `questions: [{ id, question, why?, options?, required?, target? }]`, `requires` (`access` or `title`) or `content.questions` for human decisions. Put agent work in `content.sources`, `collect`, `provenance` and `fallback` (policies: `omit`, `cached_or_omit`, `cached`, `degraded`, `fail`). `responsibilities` scopes expand from block names to live node IDs.
- **Dependencies:** `capabilities` declares `dataSource` or `toolDomain`, access and purpose. Without `whenMissing` a missing dependency blocks creation. To allow omission when degraded, specify `blocks` and `allowOmit: true`.
- **Design:** declarative blocks inherit workspace design and block roles (`design.emphasis`, `design.surface`). Custom Widgets receive `block` and use `bg-block`, `text-block`, `text-block-muted`, `text-block-heading`. `blocks.<name>.sizing` applies to each expanded node.
- **Layout:** if supplying a plan, name each Board block once in `row`, `stack` or `grid`. Put repeating blocks inside a stack or grid. Leave `placement: "sidebar"` blocks out of the plan; only `ui` can dock.

`startWithSample: true` lets a person explicitly open a complete fictional `example.content` in the store, without recording it as their answers. No `example.components`, missing implementations, blockers, unresolved access or invited access. Agent creation still requires human intake.

## Actions and approvals

`recipe.tools` bundles `create_action` definitions. Declare connection sources in `dataSources` and writes in the contract when present. `save_template` proves all recorded cases before saving. For caller policies, use synthetic `principal` fixtures for allowed and refused paths. Version 1 gets the verified actions automatically.

`recipe.operations` holds `requiredCapabilities`, `intake`, `handlers` and a Markdown `skill`. Handler keys match declared block `messages`. `get_context({ canvasId })` includes matching handlers on open requests; `get_skill({ canvasId })` reads the runbook. An ephemeral host may not be around for later requests.

`requiresApproval: true` gates **claiming** a request, not its delivery or permission to act externally. With no stronger approval specified, owner-targeted widget requests require owner approval; member-targeted requests and `send_request` require addressee approval under that gate. Only a person can approve. Runbooks cannot override workspace rules or `approval_required`.

## Revise or promote

Use `update_template_brief` for changes to guidance, questions or operations without resending blocks. To promote a live canvas, pass `sourceCanvasId` and `note` to `save_template`. `captureTools` copies action definitions without live storage; `captureOperations` copies the runbook and handlers. Each defaults on when its recipe field is omitted. Offer an upgrade to active canvases only when intended (`notifyActiveCanvases`, `upgradeHint`). `list_template_versions` and `restore_template_version` manage history.

## Import and export

Preview with `import_template_seedspec({ specMd, dryRun: true })` before importing. For a directory, `specMd` is root `SPEC.md`; `files` maps relative paths to exact UTF-8 text, including optional children under `bundled-packages/`. Versions and directory digests must match. Supply inert evaluator sidecars separately in `evaluators` keyed by `evaluators/evaluate.mjs` or `evaluators/<child>/evaluate.mjs`. Neither child code nor evaluators run on import. Limit: 15 MiB decoded including paths and evaluators; 24 MiB for the REST or attachment JSON envelope.

Without a root recipe, import saves a versioned source. Revise with `overwrite: true` and the latest integer `baseVersion`. `export_template_seedspec({ name, manifestOnly: true })` lists paths, sizes and manifests; follow `nextIndexCursor`. Read files with `{ name, version, file, chunk: 0 }` and `nextChunk`. Use plain REST export for an exact directory round-trip.

### Wasm

Keep binaries out of `SPEC.md`. `save_template` uses `recipe.artifacts`; a generated SeedSpec 0.6 export uses `extensions["canvasview.template"].linked_files` beside `recipe`. Choose one form per action:

- `wasm: { artifact: "crm-engine", member: "dist/crm.wasm" }` (`member` only for archives).
- `wasm: { modules: { crm: { artifact: "crm-engine" }, policy: { artifact: "policy-engine" } } }`.

Review the import preview's permissions, module, digest, claimed origin, `member` and `memberDigest`. Byte identity doesn't establish origin. Upload missing raw files to the destination workspace (see `build-actions`). For exact npm tarballs, pin digest and size for both archive and member. Upload with `?member=<path>` or explicitly opt into `fetchArtifacts: true` on import. Other HTTPS URLs are informational; actions never fetch Wasm at call time.
