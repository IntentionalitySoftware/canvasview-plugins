---
name: build-tools
description: Give a CanvasView canvas server-side tools shared by both the human UI (callTool / canvas.tools.<name>) and headless agents over MCP (call_tool, with zero browser open). Use for backend saves/syncs/writes to approved data sources, reshaped lookups, persistent tool storage, and polls or WebSocket streams into shared state.
---

# Build tools

A tool is server-side code attached to a canvas. Both **components in the browser** (`callTool` in declarative `ui`, `canvas.tools.<name>(input)` in TSX) and **agents over MCP** (`canvasview.call_tool({ id, name, input })`, even with zero browsers open) invoke the exact same function, while the component sandbox keeps zero network access. Write components as the build-component skill describes.

| You need | Use |
| --- | --- |
| Input you computed before creating the canvas | `data` |
| Live `GET` read from an approved service when a viewer opens the page (or a human-click-only request) | `useData` / `fetchData` with a data source (build-app) |
| Editable domain state shared across viewers and headless agents (`get_canvas_state` / `set_canvas_state`) | `useSharedState` / `useCanvasState` / `useSharedMap` |
| Durable backend write (save, publish, sync, close), reshaped lookup, persistent tool storage, or poll/stream feed callable from UI **and** headlessly via `call_tool` | A tool (`create_tool`) |

## Upload a function

Use `create_tool` for a new tool. CanvasView generates the runtime wrapper and manifest.

```json
{
  "id": "<canvas id>",
  "name": "date_label",
  "description": "Format a date for display.",
  "source": "import { format } from \"date-fns\"; export default async function(input) { return { text: format(new Date(input.date), \"MMMM d, yyyy\") }; }",
  "packages": { "date-fns": "4.1.0" },
  "inputSchema": {
    "type": "object",
    "properties": { "date": { "type": "string" } },
    "required": ["date"]
  },
  "outputSchema": {
    "type": "object",
    "properties": { "text": { "type": "string" } },
    "required": ["text"]
  },
  "cases": [{
    "name": "a date",
    "input": { "date": "2026-11-19T12:00:00Z" },
    "expect": { "output": { "text": "November 19, 2026" } }
  }]
}
```

1. Export a default JavaScript function with `(input, context)` arguments.
2. Declare each imported package with an exact version in `packages`.
3. Supply input and output schemas.
4. Supply at least one case.
5. Send `dryRun: true` to check the executable before publication.
6. Send the same input without `dryRun` to publish it.

The tool becomes callable through `callTool` (declarative `ui` action), `canvas.tools.date_label(input)` (TSX), and `call_tool` (agent).
A name that exists replaces that tool only after every tool passes the gate.

### Connections, state and storage

`connections` maps a local alias to an approved source: `{ "market": "quotes" }`.
Declare the source in the canvas's `dataSources` before uploading the function.
A declaration does not approve a source or grant more access.

```js
export default async function(input, context) {
  const response = await context.connections.market.fetch(
    "/quote?symbol=" + encodeURIComponent(input.symbol)
  );
  if (!response.ok) throw new Error("The source could not return a quote.");
  const quote = await response.json();
  await context.state.set("latest", quote);
  return quote;
}
```

- Declare `writes: ["latest"]` for this example. CanvasView writes `tools.<name>.latest`.
- Read that full key with `{ "$state": "/shared/tools.<name>.latest" }` in declarative `ui` or `useSharedState` in a TSX component.
- Use `context.storage.get(key)`, `put(key, value)`, and `delete(key)` for tool-local persistent data.
- Use `context.trigger` to distinguish `call`, `poll`, and `stream` executions.
- Use connection aliases in case recordings. Use full state keys in expected state.
- Set `kind: "poll"` with `intervalSeconds` for polling.
- Set `kind: "stream"` for a WebSocket feed. Its source is requested like any other: `request_data_source` with `baseUrl: "wss://..."` (stored as `https://`), `stream: true` and the `secretHeaders` names it needs. GET is what allows the handshake.
- Open the socket with `context.connections.market.fetch(path, { headers: { Upgrade: "websocket" } })`.
- Accept `response.webSocket`, attach message handlers, and return the initial output promptly.

### Built-in platform Modal compute (`run_sandbox`, `start_media_job`, and `modal: true`)

Hosted Modal compute may consume organization credits. Chat-only MCP clients without local shell/filesystem use these tools directly to run containers, render videos, and place media onto the canvas; coding agents with local compute may run locally or choose hosted compute when GPUs, zero-disk file placement, or UI-callable canvas buttons fit better:

- **One-off agent runs (zero wrapper tool needed)**: call `run_sandbox` for fast `<12s` Python/Node/FFmpeg runs, or `start_media_job` (`kind: "render" | "audio" | "sandbox"`) + `poll_media_job` for 1080p30 L4 GPU HyperFrames renders and `-16 LUFS` sidechain-ducked Whisper audio mixes. `run_sandbox` and `poll_media_job` automatically transfer rendered `.mp4`, `.webp`, `.png`, and `.mp3` outputs onto the canvas as `placedFiles` ready for `Video`, `Audio`, `Image`, and `FileCard` blocks.
- **UI-callable canvas tools (`modal: true` on `create_tool`)**:
  - `await context.modal.sandbox({ preset, gpu?, expected_sec?, budget_micro_usd?, network_mode?, command, files?, output_files? })` runs an isolated sandbox synchronously (`POST /sandbox`, `<9s`).
  - `await context.modal.spawnJob("sandbox" | "render" | "audio", payload)` and `await context.modal.pollJob(jobId)` submit and poll longer GPU renders (`POST /jobs/<kind>`, `GET /jobs/<id>`) without hitting the 10-second tool HTTP timeout.
  - CanvasView stamps `X-CanvasView-Org` and `X-CanvasView-Canvas` (enforcing a `50,000` micro-USD default execution cap, `250,000` micro-USD circuit breaker, `1` active instance per canvas, and `canvasview.dev`-only sandbox egress) and keeps Modal credentials outside the tool isolate. Record gate cases with `source: "modal"`.

### Preparation and checks

CanvasView checks static imports, package versions, literal connection accesses, and literal state writes.
Computed accesses are checked during case execution and by runtime capability checks.
Only approved, declared sources can receive requests.
Secrets stay outside the function and its packages.

Preparation bundles packages and generates the executable without evaluating submitted code.
The gate loads and tests the final executable in isolation.
A failure preserves the current live tool.
The repository keeps source, declarations, and package artifact hashes in `tools/<name>/function.json`.
It describes the last `create_tool` upload. A push that edits `tool.js` leaves it unchanged.
The stored `tool.js` is the executable tested by the gate.
Calls and repository pulls use that executable without rebuilding packages.
Use `create_tool` again to rebuild changed function source or declarations.

### Bundle tools inside workspace templates

When saving a reusable template via `save_template`, place the same `create_tool` definitions (without `id`, `name`, or `dryRun`) under `recipe.tools: { <name>: { description, source, inputSchema, outputSchema, connections?, writes?, cases, ... } }`, or pass `sourceCanvasId` with `captureTools: true` to lift live `create_tool` functions from an existing canvas (zero live customer storage is copied). `save_template` proves every bundled tool against its recorded `cases` before saving, and `create_canvas { template, content }` seeds them onto Version 1 automatically.

Function source is limited to 256 KB. The final executable, including packages, must fit the tool's 256 KB limit.
Packages must meet the component package policy: exact versions, release age, denylist, and registry checks.
Dynamic imports, `require()`, local imports, Node built-ins, and runtime package downloads are unsupported.
Use smaller package entry points when a bundle exceeds the limit.

## Lower-level tools

Use `publish_tools` when you need to supply the runtime class directly.
Read the [runtime format](https://app.canvasview.dev/agents/tool-runtime.md) for its files, capabilities, examples, and failure behavior.
