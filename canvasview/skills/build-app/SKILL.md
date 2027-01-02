---
name: build-app
description: Use when CanvasView widgets share state, open child instances, read live data or need the same actions for people and headless agents.
---

# Build an app

Use the desktop width to keep each interaction's controls and results in view together. Prefer separate canvas nodes for work people can do independently: one person can run a meeting timer while another edits the agenda.

People and agents work on the same server-backed data. `get_context({ canvasId }).controls` lists what agents can operate without an open browser. A React click handler alone cannot serve them.

| Working data | UI | Headless |
| --- | --- | --- |
| Shared values | `/shared/...` and `stateWrite`, or `useCanvasState` | `get_canvas_state`, `set_canvas_state` |
| Records | `Database`, `useTableQuery`, `useTableMutation` | `query_table`, `mutate_table` |
| Spreadsheet cells (when `sheetsEnabled`) | `Sheet` | `read_sheet`, `edit_sheet` |
| Server validation or backend writes | `callAction`, `useAction` or `canvas.actions.<name>()` | `call_action` |

Put durable backend changes in the same `create_action` function for both callers, with the same permission checks and effects. A `fetchData` write from a widget runs only in an open browser (`component_browser_only_write`). Keep personal drafts private.

## Shared state contract

When widgets coordinate, `contract.state` maps each key or prefix (`inputs.*`, `votes:*`) to `{ schema, writers }`. Writers are node IDs or `"any"`. `contract.roles` maps node IDs to `{ purpose, reads, writes }`. See [contract-app.json](../../examples/contract-app.json).

`validate_canvas` checks node IDs, declarations and writers. At runtime, `undeclared_key`, `schema_mismatch` and `not_a_writer` reject writes. `null` clears a key. When changing a contract, update or clear incompatible values in the same patch (`set_state`) to avoid `state_conflict`.

## Child instances

Declare `opens` on the parent, referencing a saved Library widget. For example:

```json
{ "opens": { "email": { "ref": "email-reader", "key": "emailId", "title": "subject" } } }
```

`openInstance` in declarative `ui` or `canvas.open("email", input)` in TSX opens one instance per `emailId` under that parent. `subject` supplies the label. Reopening focuses the instance and updates its `data` for named participants. Link-only viewers can open, minimize and close unless `access: "named"`; removal requires participant or member access. `opens` nests up to 3 levels (500 instances/canvas, 150/parent, 64 KB input).

Inside an instance `useSharedState` is local to that instance; `useFamilyState` spans its root and descendants; `useCanvasState` spans the canvas. Declare family and instance keys in `contract.scopes`. Parents can read child state with `useOpenedState`. `get_canvas` lists instances; `change_instances` manages them. Closing preserves state, removing erases it.

## Live data

Declare approved workspace sources on the canvas, e.g. `dataSources: ["orders"]`. Check `get_context().dataSources` or `list_data_sources`. For a missing permission, connection or WebSocket feed, see `build-actions`. A pending request isn't approval.

- Canvases with sources default to sign-in. Set link access only when explicitly intended: **anyone who can open the canvas can trigger GET reads** via `useData` or `fetchData`.
- Source writes require an invited participant or higher, or qualifying membership, and appear in `get_write_log`. A viewer or link alone is insufficient.
- Keep paths under the approved prefix. The gateway injects credentials (256 KB sent, 1 MB received, JSON/text, 10 s timeout, no redirects, 60 req/min per viewer, 600/canvas).
