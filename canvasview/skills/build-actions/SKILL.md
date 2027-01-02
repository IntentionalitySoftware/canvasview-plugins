---
name: build-actions
description: Use when a CanvasView app needs server-side logic, REST writes, polls, WebSocket feeds, persistent action storage, Wasm or hosted compute.
---

# Build Canvas Actions

`create_action` publishes a server function for widgets, Workflows and agents. UI and headless calls (`call_action({ id, name, input })`) share validation, authorization and effects. For a simple live read, `useData` or `fetchData` with an approved source may suffice (see `build-app`).

## Caller and data

Use host-provided `context.principal` (`kind`, canvas-local `id`, `role`) for caller policy, never an identity from `input`. Handle `null` explicitly. In `call` cases supply a synthetic `principal` beside `input`, e.g. `{ kind: "person", id: "test:manager", role: "manager" }`. IDs change on duplication.

`context.state` is **write-only**; there is no `context.state.get`. Pass a snapshot from `useSharedState` or `get_canvas_state` as input. Validation checks shape, not truth. For authoritative reads, declare `tables: { runs: "read" }` and query `await context.tables.runs.query({})`.

`inputSchema` and `outputSchema` each describe an object. Top-level fields can be scalars (`string`, `number`, `integer`, `boolean`, optionally with `enum`), flat objects of scalars, or arrays whose `items` declare a scalar or a flat object with explicit `properties`. Instead of nesting `reasons: string[]` inside a row, use a separate top-level array of `{ run, reason }` rows.

## Prove and publish

Supply a default-exported async function and at least one recorded case. Test with `dryRun: true`. `execute` returning `ok: true` doesn't mean the cases passed: check `result.passed` and resolve `result.issues`. Publish the passing definition without `dryRun`.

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

The isolated runner checks imports, aliases, writes and cases before publication. A failure leaves the live action intact. To replace an existing name deliberately, set `replace: true`. `list_actions` shows live definitions; `list_action_runs` shows health and history. Limit: 64 actions per canvas, subject to repository space.

## Connect an endpoint

Check `list_data_sources` for the needed host, path and methods. If missing, use `request_data_source` with the HTTPS base URL, methods, prefix, reason and secret header/query/path **names only** (or `urlSealed: true`). For WebSockets use `wss://`, `stream: true` and GET for the handshake. Credentials stay on the server, never in code or chat.

Show the Lead the direct `open_connection_card({ requestId, workspace })` in MCP App hosts, otherwise `approveUrl`. Check the "data_source.answered" notice or `list_data_sources` for approval; a request alone grants nothing.

For an approved `crm` source, declare `dataSources: ["crm"]` on the canvas. The action maps an alias to it with `connections: { api: "crm" }`. Use the alias in code and recorded `sources`, but the full state key in `expect`:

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

The gateway allows up to 20 requests per call, 256 KB request bodies, 10 seconds and no redirects. `context.state.set("lastSent", value)` needs `writes: ["lastSent"]`; it updates `tools.send_lead.lastSent` for all viewers.

- Declarative `ui`: bind `Button` → `on.press` → `callAction`, show `onError` feedback, and read `/shared/tools.send_lead.lastSent`. See [endpoint-action.json](../../examples/endpoint-action.json).
- TSX: `useAction("send_lead")` returns `{ call, pending, error, available }`. Keep unavailable controls visible but disabled with `ActionUnavailable` beside them. `call(input)` sets `error` on failure; `canvas.actions.send_lead(input)` rejects instead.

## Resources and background work

- `tables: { orders: "read" }` or `"write"` grants `context.tables.orders` access (up to 10 tables). `query` returns at most 500 rows per page. A write grant adds `insert`, `upsert`, `update`, `updateWhere`, `remove`, `removeWhere` and atomic `mutate`. Cases seed `tables: { orders: { columns, rows } }`; assert rows via `expect.tables.orders` (omit generated IDs).
- `files: true` enables `context.files.list()` and `context.files.read(idOrName, { as: "text" })` for placed files (5 MiB per read). Use an ID or unique exact name. Also supports `json` and `bytes`. Seed cases with `files: { "orders.csv": "..." }`.
- `context.storage` is private per action and persists across versions (24 MiB). `get`, `put` and `delete` operate on keys. Call and poll storage writes commit only on success. Await all work; outstanding work stops on return.
- `context.trigger` is `"call"`, `"poll"` or `"stream"`. Polls and streams cannot require input. Set `intervalSeconds` (5–86,400) on polls. Background feeds run with viewers present or `keepLive` enabled.
- For `kind: "stream"`, record `status: 101` and up to 50 `messages`. Accept the WebSocket, attach handlers and return promptly:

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

## Packages, engines and compute

- `packages` takes exact npm versions. Use static ESM imports only; no `require`, dynamic or local imports or Node built-ins. The final bundled executable must fit in 512 KiB.
- For import-free Wasm, use authenticated `PUT /api/action-wasm/<sha256>?workspace=<workspace>` with `--data-binary @engine.wasm`. The Wasm binary limit is 7,999,884 raw bytes. Keep bytes out of `execute`. Declare `wasm: { artifact: { id, version, media_type: "application/wasm", digest: "sha256:<hex>", size, urls, license, source: { repository, commit } } }`. Instantiate the compiled `context.wasm` with `new WebAssembly.Instance(context.wasm)`.
- For multiple engines **instead**, use `wasm: { modules: { crm: { artifact: crmDeclaration }, policy: { artifact: policyDeclaration } } }` and `context.wasmModules.crm` etc. Add `member` beside an archive `artifact`; verify `member` and `memberDigest` in `list_actions`. Digests and paths are pinned per release. Distinct releases need distinct artifact IDs. The Dynamic Worker module budget is 64 MiB for JavaScript and uncompressed modules, including aliases.
- Hosted Modal compute requires Business. Use `run_sandbox` (<12s) or `start_media_job` + `poll_media_job` for one-off jobs. For actions declare `modal: true` and use `context.modal.sandbox` (<9s) or `spawnJob` / `pollJob` on `context.modal`. Record cases with `source: "modal"`. Only prebuilt `media`, `node` or `python` presets are allowed; no package installation.

For raw Durable Object classes only, see the [runtime format](https://app.canvasview.dev/agents/tool-runtime.md) for `test_action` and `publish_actions`.
