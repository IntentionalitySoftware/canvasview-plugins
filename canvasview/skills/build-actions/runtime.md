# Lower-level tool runtime


A tool has a name (a lowercase letter, then up to 39 letters, digits or underscores) and three files:
- **`tool.js`**: one module, up to 512 KB, no npm imports. It must `export class Tool extends DurableObject`
  (imported from `cloudflare:workers`) with `async fetch(request)`. `await request.json()` gives
  `{ input, trigger, principal }`; `trigger` is `"call"`, `"poll"` or `"stream"`. Answer with
  `return Response.json(output)`. A thrown error or a status outside 200 to 299 fails the call.
- **`tool.json`**, the manifest, up to 32 KB; unknown fields are refused. Required: `purpose` (1 to
  500 characters), `kind`, `input`, `output`. Optional: `sources` (up to 5 data source names),
  `writes` (up to 20 shared-state keys, or prefixes ending `.*` or `:*`), `intervalSeconds` (5 to
  86400; required for a poll, refused otherwise), `readOnly` (default false), `timeoutMs` (100 to 10000).
- **`cases.json`**: an array of 1 to 20 cases, up to 256 KB. A case is `{ name, input, sources, expect, principal? }`.
  `sources` holds up to 20 recorded answers `{ source, method, path, status, body }` (`method` defaults
  to GET, `status` to 200; `path` starts with `/` and carries the query exactly as the tool writes it).
  `expect` is optional: `{ output, state }`, the exact output and the exact shared-state values written.

`input` and `output` are `{ "type": "object", "properties": {...}, "required": [...] }`. A property is
a string, number, integer or boolean, an array of those, or a flat object or array of flat objects.
A field not in `properties` is refused, in input and in output. Input: 64 KB at most. Output: 768 KB.
Both limits count UTF-8 bytes of the JSON. Return a range or page for larger data.

## Call, poll, stream

- `call`: runs when a component or an agent calls it. The output goes only to the caller.
  An MCP `execute` script can process the full result, but its answer has a separate 256 KB
  limit. Return just the needed rows or a summary from the script. An oversized MCP answer
  can be refused after the action ran; don't retry writes just because the answer was too large.
- `poll`: the canvas calls it every `intervalSeconds` with input `{}`. Nobody receives its output.
- `stream`: the canvas starts it once. Open a WebSocket to a source with
  `fetch(url, { headers: { Upgrade: "websocket" } })`, call `response.webSocket.accept()`, write each
  message to shared state and return at once. Its case records `status: 101` and `messages` (up to 50).

A poll or a stream requires no input and reaches people only through shared state. Both stop when
the last page leaves or all have been silent for five minutes, and start again when someone returns.

## Verified caller

For direct calls, the host supplies `principal: { kind: "person" | "agent", id, role }` separately from `input`.
The role is the caller's effective `viewer`, `participant`, `editor`, or `manager` role when the canvas admits the call. A later call sees role changes; calls already admitted to the queue keep their admission.
The ID is opaque, stable for the same subject on this canvas, and different on other canvases. It never exposes a real user, key, organization, workspace, or canvas ID.
An agent's ID identifies its credential, not its human owner. A Portal guest is identified only within their verified session.
Polls, streams, and calls by the canvas's own workflows or steward receive `null`.
Changing the locally parsed JSON cannot change the host's principal. Function actions get a frozen `context.principal`.

Proof uses no real principal. To test a call policy, set `principal` beside `input` in a case, with a synthetic `id` such as `"test:manager"`.
For a read-only recording, supply the same synthetic value to `test_action` with `live: true`; without it the recording has no caller.
Treat opaque IDs as local policy data: a duplicated canvas uses fresh IDs and does not copy private action storage.

## What a tool can use

- **Wasm engines**: declare one `wasm: { artifact }` in `tool.json` and use `import engine from "./tool.wasm"`, or declare `wasm: { modules: { crm: { artifact }, policy: { artifact } } }` and use `import crm from "./wasm/crm.wasm"` and `import policy from "./wasm/policy.wasm"`. Declarations can select `member` from a verified archive. Imports are compiled `WebAssembly.Module` objects; no `.wasm` files belong in Git. The Dynamic Worker module budget is 64 MiB for JavaScript plus all uncompressed module bodies.
- **Data sources**: `fetch("https://<source>.source/<path>?<query>")`. The source must be in the
  manifest's `sources`, approved by a Lead of the canvas's workspace (`list_data_sources`, `request_data_source`) and
  declared in the canvas's `dataSources`. CanvasView attaches the secrets; the tool never sees them.
  Only your Accept and Content-Type headers are kept. Only methods the Lead allowed pass. Redirects
  are refused. Any other host answers 403. At most 20 requests a call, 256 KB a request body.
- **Its own data**: `this.ctx.storage.kv` (`get(key)`, `put(key, value)`) and
  `this.ctx.storage.sql.exec(...)`, a private SQLite database. It survives new versions of the tool
  and is erased when the tool is removed or the canvas is deleted. A tool runs one call at a time, so
  reading then writing is safe. Every case starts with an empty database. A tool cannot set alarms.
- **Shared state**: `await this.env.CANVAS.setState(key, value)`, for a key the manifest lists in
  `writes`. Without a contract the key must start `tools.<name>.`; with one, the contract must
  declare it. JSON up to 128 KB, 20 writes a second. It throws when refused. Every write is stored,
  but pages hear a key at most 10 times a second: the first write at once, then the latest.
- **Limits**: 64 tools a canvas; 10 seconds a call (or `timeoutMs`); 5 seconds of CPU; 8 calls in flight
  per canvas, on active canvases only. A canvas's actions hold at most 16 MiB of code together (`tools_too_large`),
  and a duplicate copies at most 7.9 MB of them with their cases (`tools_copy_too_large`). An action written this way, or any stream, that runs past its CPU time is turned off at once, or returned to its last working version, until an editor publishes a fix. Agents and people the owner named (invited as participant or above, or members) call actions; anyone with only the link gets `invite_required`, so on a public canvas collect answers and call the action yourself. A person's call, and each write the action makes during it, is recorded for that person in `get_write_log`.

## Work in this order

1. Write the three files. For an action that only reads, set `readOnly: true`.
2. `test_action` with `{ id, name, tool: { code, manifest, cases } }` runs the gate, makes nothing live
   and returns `{ passed, issues, cases }`. No source is contacted: an unrecorded request fails the case.
3. To record a case instead of writing one, call `test_action` with `tool: { code, manifest }`,
   `live: true` and `input`. A `readOnly` action then runs once against the real source, GET only, and
   the result's `case` is ready to save in `cases.json`. Streams cannot be recorded this way.
4. `publish_actions` with `{ id, tools: { <name>: { code, manifest, cases } } }` gates every action the
   canvas would hold, then makes them live. A refusal is `tools_invalid` and changes nothing.
   `remove: [name]` deletes an action with its data. Check with `list_actions`, try with `call_action`.
   Each publish is a commit; to use Git instead: `get_repository_token`, push, `pull_repository`.
5. Call it from a node: in declarative `ui`, trigger the `callAction` catalog action and read shared action state via `{ "$state": "/shared/tools.<name>..." }`; in a Custom Widget (TSX), `await canvas.actions.<name>(input)` rejects with `error.reason` and `useAction` never rejects. When `available` is false, keep the control, disabled, with `ActionUnavailable` beside it as the short reason, never in its place; after a failed call, pass it `error`.

## A complete example

A stock price everyone on the canvas sees, with the price seen before it. The canvas declares
`"dataSources": ["quotes"]`. `tools/quote/tool.js`:
```js
import { DurableObject } from "cloudflare:workers";
export class Tool extends DurableObject {
  async fetch(request) {
    const { input } = await request.json();
    const response = await fetch("https://quotes.source/quote?symbol=" + encodeURIComponent(input.symbol));
    if (!response.ok) return new Response("quotes answered " + response.status, { status: 502 });
    const { symbol, price } = await response.json();
    const previous = this.ctx.storage.kv.get("price:" + symbol);
    this.ctx.storage.kv.put("price:" + symbol, price);
    const quote = previous === undefined ? { symbol, price } : { symbol, price, previous };
    await this.env.CANVAS.setState("tools.quote.latest", quote);
    return Response.json(quote);
  }
}
```

`tools/quote/tool.json`:
```json
{ "purpose": "The latest price of a stock, and the price this canvas saw before it.", "kind": "call",
  "input": { "type": "object", "properties": { "symbol": { "type": "string" } }, "required": ["symbol"] },
  "output": { "type": "object", "required": ["symbol", "price"], "properties": { "symbol": { "type": "string" }, "price": { "type": "number" }, "previous": { "type": "number" } } },
  "sources": ["quotes"], "writes": ["tools.quote.latest"], "readOnly": true }
```

`tools/quote/cases.json`:
```json
[{ "name": "first quote", "input": { "symbol": "ACME" }, "sources": [{ "source": "quotes", "method": "GET", "path": "/quote?symbol=ACME", "status": 200, "body": { "symbol": "ACME", "price": 101.5 } }],
   "expect": { "output": { "symbol": "ACME", "price": 101.5 }, "state": { "tools.quote.latest": { "symbol": "ACME", "price": 101.5 } } } }]
```

`components/quote.tsx`:
```tsx
import { ActionUnavailable, useSharedState, useAction } from "@canvasview/kit";
type Quote = { symbol: string; price: number; previous?: number };
export default function QuoteCard({ data }: { data: { symbol: string } }) {
  const { call, pending, error, available } = useAction<Quote>("quote");
  const [latest] = useSharedState<Quote | null>("tools.quote.latest", null);
  return (
    <div className="grid gap-3 p-4">
      <button type="button" disabled={!available || pending} onClick={() => void call({ symbol: data.symbol })} className="rounded-lg border border-border px-3 py-2">Look up {data.symbol}</button>
      {!available || error ? <ActionUnavailable what="Price" error={error} /> : null}
      {latest ? <p>{latest.symbol}: {latest.price}{latest.previous === undefined ? "" : ` (was ${latest.previous})`}</p> : null}
    </div>
  );
}
```

## When an action fails

- **The gate** returns issues `{ path, code, message }`; `path` is `["tools", "<name>", "<file>", ...]`.
  Common codes: `"manifest_invalid"`, `"tool_class_missing"`, `"source_not_approved"`,
  `"tool_load_failed"`, `"case_unrecorded_request"`, `"case_output_invalid"`, `"case_expectation_failed"`.
- **A call** fails with `tool_unavailable`, `"tool_failed"`, `tool_timeout`, `invalid_tool_input`, or
  in a widget also `read_only`, `invite_required`, `offline` or `rate_limit`; `call_action` adds `tool_not_found` and `tool_busy`.
- **Health**: an action that fails its first 3 calls after going live, or more than half of its last
  20, is marked failing: the canvas goes back to the last commit whose actions worked, or the action
  answers `tool_unavailable`. It counts only when the failures came from at least two callers or from
  the canvas's own poll or stream, so one caller's bad input cannot take an action down for everyone.
  `list_action_runs` shows each call's outcome and each action's `reason`.

## Common mistakes

- Fetching a URL. Use `https://<source>.source/...` for a source named in the manifest.
- Naming a source the canvas does not declare in `dataSources`: the gate says `"source_not_approved"`.
- A case whose recorded `path` differs from the tool's request, even by one query parameter.
