---
name: build-actions
description: Connect a CanvasView canvas to external REST/HTTP APIs and WebSocket feeds via server-side Canvas Actions shared by UI buttons (callAction / useAction / canvas.actions.<name>), Workflows, and headless MCP agents (call_action, zero browser open). Covers workspace Connections setup, POST/write endpoints, polls, WebSocket streams, persistent action storage, and hosted Modal compute.
---

# Build Canvas Actions

A Canvas Action is server-side code exposed at the canvas level. Both **UI buttons and widgets** (`callAction` in declarative `ui`, `useAction` / `canvas.actions.<name>(input)` in Custom Widgets) and **agents or Workflows over MCP/CLI** (`canvasview.call_action({ id, name, input })` or `canvasview actions call`, with zero browsers open) invoke the exact same function, while the widget sandbox keeps zero direct network access and secrets never enter widget code or chat.

| You need | Use |
| --- | --- |
| Input computed before creating the canvas | `data` |
| Live `GET` read from an approved REST endpoint on page load | `useData` / `fetchData` with `dataSources` (build-app) |
| Shared editable state across viewers and headless agents | `useSharedState` / `useCanvasState` / `useSharedMap` |
| **Button → external REST `POST`/`PUT`/`PATCH`/`DELETE` endpoint**, server-side validation/writes on `Database` tables or placed files, persistent storage, or **poll / WebSocket stream** callable from UI **and** `call_action` | Workspace Connection (`request_data_source`) and/or `tables` / `files` + `create_action` |

## Validate a shared-state snapshot

Inside an action, **`context.state` is write-only**: use `context.state.set(localKey, value)` for declared `writes`. There is no `context.state.get`. Have the caller read shared values (`useSharedState` in Custom Widgets or `get_canvas_state` over MCP) and pass a snapshot validated by `inputSchema`. Validation checks shape, not truth. For authoritative server reads, declare `tables: { runs: "read" }` and query `await context.tables.runs.query({})` instead. `context.storage` is private to the action.

`inputSchema` and `outputSchema` each describe an object. Top-level fields can be scalars (`string`, `number`, `integer`, `boolean`, optionally with `enum`), flat objects of scalars, or arrays whose `items` declare a scalar or a flat object with explicit `properties`. Instead of nesting `reasons: string[]` inside a row, use a separate top-level array of `{ run, reason }` rows.

Test with `dryRun: true`. Even if `execute` returns `ok: true`, check `result.passed`. Fix `result.issues` and rerun until it passes, then submit the same definition without `dryRun` to publish.

```js
const row = { type: "object", properties: { run: { type: "string" }, held: { type: "boolean" } }, required: ["run", "held"] };
const schema = { type: "object", properties: { runs: { type: "array", items: row } }, required: ["runs"] };
const result = await canvasview.create_action({
  id: "<canvas id>", name: "held_runs", description: "Filter a snapshot to held runs.", dryRun: true,
  source: "export default async function({ runs }) { return { runs: runs.filter(r => r.held) }; }",
  inputSchema: schema, outputSchema: schema,
  cases: [{ name: "only held", input: { runs: [{ run: "A", held: true }, { run: "B", held: false }] },
    expect: { output: { runs: [{ run: "A", held: true }] } } }]
});
return result;
```

## Wire a button to an external REST endpoint (4 steps)

1. **Check or request the workspace Connection:** call `list_data_sources`. If missing (or missing a write method like `POST`), call `request_data_source` with `name`, `baseUrl` (`https://...`), `methods: ["POST"]`, optional `pathPrefix`, `secretHeaders` / `secretQueryParams` / `secretPathParams` (names only—never values) or `urlSealed: true`, and `reason`. On MCP App hosts, call top-level `open_connection_card({ requestId, workspace })` right after so the Lead sees a live approval card in chat; otherwise share `approveUrl`. Wait for the "data_source.answered" feed notice (or user reply).
2. **Declare the connection on the canvas:** add `"dataSources": ["crm"]` to `create_canvas` / `update_canvas` / `patch_canvas`.
3. **Create the server-side Canvas Action (`create_action`):** bind `connections: { "api": "crm" }`, write a default-exported async function, and supply `inputSchema`, `outputSchema`, and at least one recorded case. Publish without `dryRun` only after `result.passed` is true:

```json
{
  "id": "<canvas id>",
  "name": "send_lead",
  "dryRun": true,
  "description": "POST a lead record to the approved CRM endpoint.",
  "connections": { "api": "crm" },
  "writes": ["lastSent"],
  "source": "export default async function(input, context) { const res = await context.connections.api.fetch(\"/leads\", { method: \"POST\", headers: { \"Content-Type\": \"application/json\" }, body: JSON.stringify(input) }); if (!res.ok) throw new Error(\"Endpoint returned \" + res.status); const body = await res.json(); await context.state.set(\"lastSent\", body); return body; }",
  "inputSchema": { "type": "object", "properties": { "email": { "type": "string" }, "note": { "type": "string" } }, "required": ["email"] },
  "outputSchema": { "type": "object", "properties": { "id": { "type": "string" } }, "required": ["id"] },
  "cases": [{
    "name": "creates a lead",
    "input": { "email": "ada@example.com", "note": "Interested" },
    "sources": [{ "source": "api", "method": "POST", "path": "/leads", "status": 201, "body": { "id": "ld_1" } }],
    "expect": { "output": { "id": "ld_1" }, "state": { "tools.send_lead.lastSent": { "id": "ld_1" } } }
  }]
}
```

4. **Connect a UI button to the action:** in Tier 1 declarative `ui` (see [endpoint-action.json](../../examples/endpoint-action.json)), bind `Button` `on.press` to `callAction` (and read shared output from `/shared/tools.<name>.<key>`):

```json
{
  "type": "Button",
  "props": { "label": "Send to CRM", "variant": "primary" },
  "children": [],
  "on": {
    "press": {
      "action": "callAction",
      "params": { "name": "send_lead", "input": { "email": { "$state": "/email" }, "note": { "$state": "/note" } }, "resultPath": "/result" },
      "onSuccess": { "set": { "/status": "sent" } },
      "onError": { "set": { "/error": "$error.message" } }
    }
  }
}
```

In Custom Widgets (Tier 2 TSX), use `const { call, pending, error, available } = useAction("send_lead")` (or `await canvas.actions.send_lead(input)`), keep its control disabled with `ActionUnavailable` beside it as the short reason when unavailable (never in its place), and read shared output via `useSharedState("tools.send_lead.lastSent", null)`.

## Polls, WebSocket streams, tables, files, packages & storage

- **`connections.<alias>.fetch(path, init)`**: calls the approved connection through the redacting gateway (credentials injected server-side; up to 20 requests/call, 256 KB body, 10 s timeout, no redirects).
- **`writes`**: declaring `writes: ["latest"]` writes shared state `tools.<name>.latest` (`{ "$state": "/shared/tools.<name>.latest" }` in `ui`, `useSharedState` in Custom Widgets). Expected state in `cases` uses the full `tools.<name>.<key>` name; `sources` in `cases` uses the connection alias.
- **Canvas `Database` tables (`tables`)**: declare `tables: { "<tableId>": "read" | "write" }` (up to 10 tables) to access `context.tables.<tableId>` inside the action:
  - `await context.tables.<id>.query({ search?, filters?, sorts?, groupBy?, aggregates?, offset?, limit? })` (at most 500 rows per page; works with `"read"` or `"write"`).
  - With `"write"`: `insert(rowOrRows)`, `upsert(rowOrRows)`, `update(rowId, cells)`, `updateWhere(filters, set)`, `remove(rowIdOrIds)`, `removeWhere(filters)`, and atomic `mutate({ insert?, upsert?, updateWhere?, deleteRowIds?, deleteWhere? })`—returns `{ tableId, version, changedRows, totalRows, insertedIds }` and broadcasts live deltas to every open `Database`, `Chart`, and `useTableQuery`.
  - In proving `cases`, seed in-memory tables with `tables: { <id>: { columns?, rows } }` and assert resulting rows with `expect: { tables: { <id>: [...] } }` (omitting `id` matches cell values without depending on generated row IDs).
- **Placed canvas files (`files: true`)**: set `files: true` to read files placed on the canvas (up to **5 MiB** per read):
  - `await context.files.list()` returns placed `{ id, name, type, size, sha256, placedAt }[]`.
  - `await context.files.read(idOrName, { as?: "text" | "json" | "bytes" })` reads by `att_…` ID or unambiguous exact filename (default `as: "text"`).
  - In proving `cases`, seed in-memory files with `files: { "wordlist.txt": "apple\nbanana\n" }` (or `{ content, encoding: "utf8" | "base64", id?, name?, type? }`).
- **Persistent action storage**: `context.storage.get(key)`, `put(key, value)`, and `delete(key)` persist across versions. An action keeps at most 24 MB. In a call or a poll, what it writes is saved when the call succeeds; a call that fails or times out saves none of it. Await everything the action starts: work still running when it returns is stopped. `context.trigger` is `"call"`, `"poll"`, or `"stream"`.
- **Caller policies**: `context.principal` is a read-only `{ kind, id, role }` from the host, never from `input`. Use `role` for this canvas's access level and `id` only within this canvas. The ID is different on a duplicate. Some calls have no caller (`null`); handle that explicitly. In a `call` action's case, set `principal: { kind: "person", id: "test:manager", role: "manager" }` beside `input` to prove a policy branch without using a real identity. Existing function actions expose the new field after you republish them.
- **npm packages**: declare exact versions in `packages` (e.g. `{ "date-fns": "4.1.0" }`) and use static ESM imports only (no dynamic `import()`, `require()`, local imports, or Node built-ins; 256 KB source and 256 KB bundled executable).
- **Wasm engines**: upload one import-free `.wasm` with authenticated `PUT /api/action-wasm/<sha256>?workspace=<workspace>` and `--data-binary @engine.wasm`. The Wasm binary limit is 7,999,884 raw bytes. Keep the bytes out of `execute` and the JavaScript. Pass `wasm: { artifact: { id, version, media_type: "application/wasm", digest: "sha256:<hex>", size, urls, license, source: { repository, commit } } }` to `create_action`. Call `new WebAssembly.Instance(context.wasm)` in the function; the loader already compiled the module. Run recorded cases before publishing. An artifact digest and each archive member's path/digest are pinned to that release. Selecting a different verified member of the same archive is allowed; check `member` and `memberDigest` in `list_actions`.
- **Several Wasm engines**: use `wasm: { modules: { crm: { artifact: crmDeclaration }, policy: { artifact: policyDeclaration } } }` instead of the single form. Read `context.wasmModules.crm` and `context.wasmModules.policy`; each is compiled and each declaration keeps its own digest and source. Add `member` beside that entry's `artifact` to use an archive member. Several names may share an artifact declaration; distinct releases need distinct artifact IDs. The Dynamic Worker module budget is 64 MiB for JavaScript plus all uncompressed module bodies, including separately named aliases. The forms cannot be combined.
- **Polling (`kind: "poll"`)**: set `intervalSeconds` (5–86,400); input must be optional. Runs while viewers are present (or `keepLive` is enabled on a funded hold).
- **WebSocket stream (`kind: "stream"`)**: request the connection with `request_data_source` passing `baseUrl: "wss://stream.example.com"` (stored as `https://`), `stream: true`, and any secret header/query names (`GET` permits the handshake). Open the socket with the `"Upgrade: websocket"` header, call `response.webSocket.accept()`, attach handlers to update shared state, and return promptly. Record gate cases with `status: 101` and `messages` (up to 50):

```js
export default async function(_input, context) {
  const res = await context.connections.feed.fetch("/prices", { headers: { Upgrade: "websocket" } });
  if (!res.webSocket) throw new Error("Expected WebSocket upgrade.");
  res.webSocket.accept();
  res.webSocket.addEventListener("message", (event) => {
    void context.state.set("latest", JSON.parse(String(event.data)));
  });
  return { connected: true };
}
```

## Built-in platform Modal compute (`run_sandbox`, `start_media_job`, and `modal: true`)

Hosted Modal compute needs the Business plan (Team gets `402 plan_upgrade_required`). Chat-only MCP clients without local shell/filesystem use these tools directly; coding agents with local compute may choose local or hosted execution:

- **One-off agent runs**: call `run_sandbox` (`<12s` Python/Node/FFmpeg) or `start_media_job` (`kind: "render" | "audio" | "sandbox"`) + `poll_media_job` (1080p30 L4 GPU HyperFrames renders and `-16 LUFS` ducked audio) to auto-place `.mp4`/`.webp`/`.png`/`.mp3` files onto the canvas as `placedFiles`.
- **UI-callable compute actions (`modal: true` on `create_action`)**: call `context.modal.sandbox(...)` (`<9s`) or `context.modal.spawnJob(...)` + `context.modal.pollJob(jobId)` with no `dataSources` approval (record gate cases with `source: "modal"`).
- **Approved images only**: a sandbox runs on one prebuilt image chosen with `preset`: `"media"` (default; Python 3.11, Node 22, FFmpeg, HyperFrames, numpy, scipy, soundfile, faster-whisper), `"node"` (Node 22), or `"python"` (Python 3.12). Packages cannot be installed: a request with `apt`, `pip`, or `npm` is refused (`sandbox_packages_not_allowed`), so write code against what the image already has.

## Preparation, templates & lower-level runtime

- CanvasView statically checks imports, packages, connection aliases, and state writes, bundles packages without executing submitted code, and runs every recorded case in an isolated throwaway runner before publishing. Failures preserve the live action. An existing `name` is refused unless you give `create_action` `replace: true` to update it intentionally. Inspect live actions with `list_actions` (or CLI `canvasview actions list`) and run history/health with `list_action_runs`. A canvas can hold up to 64 actions, within its repository budget.
- Bundle `create_action` definitions in reusable workspace templates via `save_template` (`recipe.tools` or `sourceCanvasId` + `captureTools: true`) so `create_canvas` provisions verified actions onto Version 1 automatically.
- Use `publish_actions` (and `test_action`) only when authoring a raw Durable Object class directly; see the [runtime format](https://app.canvasview.dev/agents/tool-runtime.md).
