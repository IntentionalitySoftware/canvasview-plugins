---
name: build-app
description: Build a multi-node app on a CanvasView canvas (combining Core Widgets, Tier 1 declarative ui nodes, and/or Custom Widgets in Tier 2 TSX) that shares state under a contract, opens child instances, calls approved data sources, or uses TSX-only npm packages.
---

# Build an app

An app combines multiple nodes on one canvas—preferring Core Widgets and Tier 1 declarative `ui` nodes alongside Custom Widgets (Tier 2 TSX) where custom logic is needed. Upgrade an existing declarative node to a Custom Widget in-place via agent-only `eject_node` if requirements outgrow declarative specs. For external agent actions, see messages.

## Dual-headed architecture (UI + headless MCP parity)

Every multi-node app or studio you build on CanvasView is **both** a live human interface and a headless server surface (`get_context({ canvasId }).controls`):

- **Keep mutable working state in server-backed state or tables**: store editable domain models in `useCanvasState` / `useSharedMap` / `/shared/...` (declared in `contract.state`) or `Database` tables (`create_table` / `mutate_table`), and, when `get_context().sheetsEnabled` is true, calculations in a `Sheet` (`create_sheet` / `edit_sheet` / `read_sheet`). Agents can then batch-read and mutate the app via `get_canvas_state` / `set_canvas_state` / `mutate_table` with zero browsers open, and any open browser updates live.
- **Put durable backend writes in `create_action`, not React `onClick` `fetchData`**: a `fetchData(..., { method: "POST" })` handler inside a widget only runs when a human clicks in an open browser (`validate_canvas` warns with `component_browser_only_write`). Wrapping save, publish, sync, or close writes in `create_action` (see build-actions) lets UI buttons (`callAction` / `canvas.actions.<name>()`) and headless MCP agents (`call_action`) execute the exact same server-side transaction.

## Several nodes, one contract

Use a `contract` when multiple declarative `ui` or Custom Widget nodes coordinate over shared state (`stateWrite` / `/shared/...` in declarative `ui`; `useCanvasState` / `useWidgetState` in Custom Widgets):

1. **Declare `contract`**: `state` maps each key (or prefix like `inputs.*` or `votes:*`) to `{ schema, writers }` (`writers`: node IDs or `"any"`). `roles` gives each node `{ purpose, reads, writes }`.
2. **Validate (`validate_canvas`)**: catches missing role nodes, undeclared keys, and disallowed writers (`warnings` flag literal TSX keys missing from `roles`).
3. **Create & iterate**: start with declarative `ui` nodes or TSX placeholders (`export default () => null`), then refine declaratively via `patch_canvas` (`update_node` `specPatch`) or TSX `update_node { id, source }`.
4. **Save as a recipe** (write-template): `search_templates` matches on role purposes and state keys.

At runtime, undeclared keys (`undeclared_key`), bad shapes (`schema_mismatch`), or unauthorized writers (`not_a_writer`) are rejected (`null` clears any key). Contract changes that break stored state raise `state_conflict` unless cleared/updated in the same call (`set_state`). See [contract-app.json](../../examples/contract-app.json).

## Opening child instances (`opens`)

Both **declarative `ui` nodes** (`openInstance` action) and **Custom Widgets (Tier 2 TSX)** (`canvas.open`, `canvas.remove`, `useOpened`, `useOpen`) can open saved Library widgets as child instances:

```json
{ "id": "inbox", "kind": "declarative", "medium": "ui", "spec": { ... },
  "opens": { "email": { "ref": "email-reader", "key": "emailId", "title": "subject" } } }
```

- `ref` must exist in the workspace Library (`save_widget` / `save_from_canvas` first, else `component_not_found`).
- `key` deduplicates open instances (reopening updates `data`); `title` picks the label field (max 120 chars).
- Link viewers can open/minimize/close unless `"access": "named"` restricts to invited/member users; removing requires participant/member access. `opens` nests up to 3 levels (500 instances/canvas, 150/parent, 64 KB input).
- Instance state: `useSharedState` in an opened instance stays scoped to that instance; `useFamilyState` shares across parent + children; `useCanvasState` is canvas-wide (`useOpenedState` reads child keys from parent). Declare instance/family scopes in `contract.scopes`.
- `get_canvas` lists `instances`; `change_instances` opens, closes, removes, renames, or colors (`#rrggbb`) nodes/instances for free. Add `"frame": "<frameId>"` to send opened instances into a frame.

## Live data from an approved data source (`dataSources`)

Both **declarative `ui` nodes** (`fetchData` catalog action) and **Custom Widgets (Tier 2 TSX)** (`useData`, `fetchData`) can query Lead-approved workspace services without exposing secrets:

1. Check `list_data_sources` (or `get_context().dataSources`). If the source is missing, call `request_data_source` with the whole proposal (`methods`, `pathPrefix`, `secretHeaders` / `secretQueryParams` / `secretPathParams` names or `urlSealed: true`, `stream: true` for a WebSocket feed), then call top-level `open_connection_card({ requestId, workspace })` on MCP App hosts (or give the person `approveUrl`), and keep building what does not need it. When a Lead answers, a `notice` item of kind "data_source.answered" arrives in your feed (`wait_for_message` returns it; `notice.data.status` is `approved` or `dismissed`), so you need not ask the person whether it is done. `list_data_sources` shows the same answer in `answeredRequests` for 30 days.
2. Declare `"dataSources": ["orders"]` on the canvas spec (missing declarations fail with `unknown_data_source`).
3. Canvases with `dataSources` default to sign-in access (set `access.mode: "link"` only if the user explicitly wants an open link).
4. **Reads vs. writes**: anyone who can open the canvas can trigger `GET` reads (`useData` / `fetchData`); `POST`/`PUT`/`PATCH`/`DELETE` writes require an invited participant+ or workspace/org member (`invite_required` or `forbidden` for link-only/viewers) and are logged in `get_write_log`. **Prefer `create_action` (build-actions) for writes** so both UI buttons (`canvas.actions.<name>()` / `callAction`) and headless agents (`call_action`, zero browser open) share one server-side path; reserve `fetchData` writes strictly for interactions that intentionally require a live human click.
5. **Limits**: paths must stay under the source's base URL/prefix (256 KB sent, 1 MB received, JSON/text, 10 s timeout, no redirects, 60 req/min per viewer, 600/canvas). Refusals return `data_source_not_declared`, `invalid_data_path`, `invite_required`, or `rate_limit`.

```tsx
import { canvas, DataTable, useData } from "@canvasview/kit";

export default function Orders() {
  const { data, error, refresh } = useData<{ rows: Record<string, string>[] }>("orders", { path: "/open", query: { limit: 50 } });
  if (error) return <p role="alert">Could not load orders ({error.code}).</p>;
  // Backed by create_action({ name: "close_orders", connections: { orders: "orders" }, ... }) so call_action works headlessly too:
  const close = () => void canvas.actions.close_orders({ all: true }).then(refresh);
  return <div><DataTable rows={data?.rows ?? []} /><button type="button" onClick={close}>Close all</button></div>;
}
```

## Files people put on the canvas

Placed files (`place_file` or user drop) render in declarative `ui` via `Image`, `Pdf`, and `FileCard` (`addFile` action prompts upload), or are read programmatically in Custom Widgets (Tier 2 TSX) with `uses: ["files"]` (`useFiles()`, `readFile(id, { as: "text" | "bytes" | "json" })` up to 5 MiB, `addFile()`).

## npm packages (Custom Widgets only)

`3d` (45 components + `Scene3D`), `pdf` (14 + `PdfPreview`), and `graphic` (9 + `Graphic`) are **built-in declarative mediums**—do not install npm packages for standard 3D, PDF, or graphic visuals. Declare `packages` on a Custom Widget node (`kind: "widget"`, or after `eject_node`) only when you need specialized algorithms, maps, or custom charts:

```json
{ "id": "map", "kind": "widget", "packages": { "d3-geo": "3.1.1", "topojson-client": "3.1.0" },
  "source": "import { geoNaturalEarth1, geoPath } from \"d3-geo\";\n..." }
```

- Exact versions only (up to 12; no `^`, `latest`, URLs, or git specs); must exist on npm, be >3 days old, not deprecated, and free of malware advisories (`validate_canvas` checks `nodes[i].packages.<name>` for free).
- Include peer dependencies; never declare `react` or `react-dom` (React 19 is provided). Max 8 MB bundled per widget; runs in the sandbox with no network.
