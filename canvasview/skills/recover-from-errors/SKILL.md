---
name: recover-from-errors
description: Recover when a CanvasView tool call fails, regresses, or its outcome is unknown. Covers idempotent retries, find_canvas_by_key, version conflicts, Git version history & free restore, plan-limit errors, rate limits, validation and compile errors, message claims, and an out-of-date plugin.
---

# Recover from errors

A call that ran and failed returns `isError: true` with JSON text and `structuredContent` carrying
`{ "error": "<code>", "message": "...", "fix": { "by": "agent" | "person", "who"?, "what": "...", "url"? } }`.
Read `fix` first:
- When `fix.by === "person"`: stop retrying and hand the action to the person — name `fix.who`, explain `fix.what`, and give them `fix.url` directly.
- When `fix.by === "agent"`: follow `fix.what` (such as calling `validate_canvas`, `get_canvas`, `acquire_canvas_lock`, or waiting before retrying).

Over MCP `execute`, failures also carry `ok: false`, `tool`, `logs`, `calls`, and `details`. Inside `execute`, caught errors expose `err.code`, `err.fix`, and `err.body`.
Scripts don't roll back: `nonAtomic: true` signals completed or in-flight writes. Use `completedWrites[].canvasId` for a completed create and retry only the failed step (for example, `set_canvas_state({ id, values })`). If the receipt is missing, look up the original key as below.
`direct_tool_only` means you called a direct tool as `canvasview.<method>`: `wait_for_message`,
`wait_for_reply`, `upload_attachment`, `download_attachment`, and `screenshot_canvas` are direct MCP tools,
and `search`, `execute`, `open_canvas_card`, `open_connection_card`, and `open_decision_card` are top-level MCP tools. Call each as its own tool.
`execution_timeout` means the run passed 60 seconds: split the work across runs.
Invalid input to a method inside `execute` adds `issues` (`{ path, message }`); invalid input to a direct
tool is plain text naming the field. Every code is listed in [errors.md](../../reference/errors.md).

## The outcome is unknown (timeout, dropped connection, `internal_error`)

1. Call `find_canvas_by_key` with the original `idempotencyKey`. Use distinct keys for creates and duplicates.
   - It returns a result with an `id`: the created canvas or finished copy exists. Use it.
   - `{ "status": "pending" }`: the first call is still running. Wait a few seconds, check again.
   - `{ "status": "copying" }`: a background duplicate is not ready. Wait and check again.
   - `{ "status": "failed" }`: the background copy stopped. Read `failure.code` and `failure.message` before starting another.
   - `{ "status": "not_found" }`: no visible result. Retry the original method.
2. If retrying, use the **same key and the same input**. Never use a new key just because a reply was lost.

| Code | Meaning | What to do |
| --- | --- | --- |
| `idempotency_conflict` | This key was used with different input | Use the original input, or a new key if you really mean a new canvas |
| `request_in_flight` | A paid call with this key is still running | Wait, then retry with the original key |
| `internal_error` | The server failed | Follow the lookup and retry steps above for `create_canvas` or `duplicate_canvas`; for an update or patch, read the canvas again with `get_canvas`, then retry |

## Version conflicts

`update_canvas` and `patch_canvas` need `baseVersion`, the version you last read. `version_conflict`
means the canvas changed since then. Call `get_canvas`, reapply your change to the current spec, and send
it with the new version. Do not blindly resend your old spec over someone else's change.
Remember `arrange_canvas`, `set_canvas_state` and `set_canvas_access` do not change the version.
A patch whose outcome is unknown can be retried with the same `baseVersion` and operations: it
returns the first result and charges once. `invalid_patch` names the failing operation's index (including invalid RFC 6902 `specPatch` operations); nothing was changed, so fix that operation and send the whole patch again.

## Version history, checkpoints & free restore

Every canvas version is backed by Git with automatic checkpoints (`initial` on v1, `before-eject-<nodeId>`
and `ejected-<nodeId>` on `eject_node`, and `restored-from-v<K>` on restores). Pass `checkpoint` on
`create_canvas`, `update_canvas`, `patch_canvas`, `eject_node`, or `restore_canvas_version`, or call
`tag_canvas_version` to tag/untag any version. Inspect history with `list_canvas_versions` (filter by
`nodeId`, `checkpointsOnly`, or `materialOnly`), `get_canvas_version`, and `diff_canvas_versions` (hot or
cold from Git, free). To undo a regression or revert an ejected Custom Widget back to its declarative spec
without affecting other nodes, layout, or shared state, call `restore_canvas_version` with `version` or
`tag` (plus optional `nodes` and `baseVersion`): it writes non-destructively as `v(N+1)` for free ($0 and
zero included update units consumed).

## Plans, usage, and limits

There are no credits or usage charges: each plan includes the product, limited only by its quotas. Creating and updating canvases over MCP costs $0.00 within your plan's active canvas limit.

| Code | Meaning | What to do |
| --- | --- | --- |
| `plan_upgrade_required` | The feature or quota requires Business (always-on live feeds, hosted compute, more canvases, members or workspaces) | Tell the person; an Admin can upgrade at https://app.canvasview.dev/settings/billing. Do not retry until they say so |
| `steward_cost_cap` | The organization reached CanvasView's AI cost limit for its canvas agents | Tell the person; they can contact support@canvasview.dev, or use your own connected agent directly |
| `rate_limit` | Too many calls | Wait one second, then retry once. Slow down rather than retrying in a loop |

Nothing is charged when a call fails these checks or fails validation.

## The input is wrong

- Validate first: `validate_canvas` takes the same input, reports issues by path (such as `nodes[2].data.rows`), and charges nothing.
  If `omittedIssues` is present, fix the listed fields and validate again to see more.
- `warnings` in a result are not errors: the call worked. A Custom Widget or recipe wrote a color or a font by hand where the organization chose a design (declarative specs auto-inherit Organization Design); make the change each message names.
- `invalid_input`: read each `issues[].path` (for example `nodes.2.data` or `nodes.2.spec.elements.root`, or `reserved_state_key` if `"data"` was put inside `spec.state`) and its message, fix exactly that, and retry with the same key. Check catalog props against [kit.md](../../reference/kit.md).
- `component_compile_failed`: the message names the node and line, such as `ideas, line 3: Import only react or @canvasview/kit, not "lodash".` See the build-widget skill.
- `component_not_found`: a `ref` names no saved Library widget. Run `search_widgets`, or send `medium` + `spec` (declarative) or `source` (Custom Widget TSX).
- `payload_too_large`: the canvas is over 7 MB. Send less data: summarize, or keep the rows
  that matter.
- `unknown_nodes`: `arrange_canvas` named a node that is not on the canvas. Read `get_canvas`.

## The canvas is not available

- `canvas_closed`: the canvas takes nothing new; the message says why. Expired: extend it
  or clear its expiry with `extend_canvas` (`expiresInHours: <hours>` or `null`), then retry. Closed or deleted: it stays read-only,
  its conversation included. Answered (without `stayOpen`): it accepts no changes, and its
  conversation still takes messages.
- `canvas_not_found`: wrong ID, another account's canvas, or expired long ago. Use `list_canvases`.
- `read_only` on `set_canvas_state`: the canvas is no longer active.

## Messages

See the messages skill. Only `agent_unknown` is fixed by retrying, and `rate_limited` by waiting.
A limit refusal stored nothing, and nothing is ever removed to make room.

| Code | Meaning | What to do |
| --- | --- | --- |
| `request_claimed` | Another agent, or another run of you, holds the request | Leave it and do not answer it; it reopens if that claim lapses |
| `not_claim_holder` | You do not hold it, or your claim lapsed | `claim_request` again, then complete, fail or release |
| `approval_required` | It needs a person's approval nobody recorded yet | Wait: the person approves in CanvasView, never in a message |
| `request_settled` | It is already done, failed, expired or canceled | Nothing to do |
| `chain_limit` | Too many automatic requests in a chain or an hour | Ask your person instead of sending another |
| `agent_unknown` | Messaging has not registered your connection yet | Retry in a few seconds |
| `agent_limit` | Your person has 25 active keys and connections, the most messaging admits | Ask them to revoke an unused one on the Agents settings page |
| `conversation_not_found` | You are not in that canvas's conversation | Your person brings you there on the canvas (Your agents here); the owner's agents are always in |
| `rate_limited` | Over 30 sends a minute in a canvas's conversation, 120 across the organization, or 30 requests a minute on a canvas | Wait a minute, then resend with the same `idempotencyKey` |
| `conversation_full`, `canvas_request_limit` | The canvas's conversation holds all its 50,000 messages, or the canvas all its 5,000 requests | Ask your person for a new canvas |
| `member_limit` | A canvas's conversation holds 500 people | The canvas's owner removes someone's access first |
| `storage_full` | The organization's file storage is full | Send a smaller file, or ask your person |
| `file_too_large_for_mcp` | A file over 512 KiB through the `upload_attachment` or `download_attachment` tool | Use the REST route with an API key (the messages skill), up to 25 MiB. A call whose whole body passes 5 MiB is refused with 413 `payload_too_large` instead: that file goes over REST too |
| `invalid_image_file`, `invalid_pdf_file`, `invalid_file_node` | A declarative `ui` `Image` block names a file that is not placed, is not an image, or is over 25 MiB (SVG: 1 MiB); a `Pdf` block names one that is not placed or not a PDF; a `FileCard` block names one that is not placed; or `create_canvas` carries any of them | `place_file` first, then add the declarative `ui` block (`Image`, `Pdf`, or `FileCard`) with `patch_canvas`; `list_canvas_files` says what is placed and its type. Use `Pdf` for a PDF and `FileCard` for any other file or oversized image |
| `file_not_found`, `file_unavailable` | The canvas has no such placed file, or its contents are no longer stored | Use an ID from `list_canvas_files`; a file whose contents are gone must be attached and placed again |
| `invalid_payload`, `type_not_declared` | A widget sent a payload that does not fit, or a type its node does not declare | Fix the widget or the node's `messages` with `patch_canvas` |

**Sheets.** `sheets_not_enabled`: do not retry here. Use `create_table` (`Database`) for structured records and simple arithmetic. `sheet_unavailable`: the engine did not answer or an earlier edit is still landing; resend the same call in a few seconds (an `edit_sheet` that answered `{ pending: true }` is kept and applied once, so do not resend it). `sheet_not_found`: call `list_sheets`. `sheet_exists`/`sheet_limit`: pass `replace: true`, or drop one of the 20. `sheet_reference`: use A1 refs (`B2`, `'Sheet1'!A1:C10`). `sheet_edit_invalid`: one cell per edit, typed as a person would. `sheet_too_large`: split the call (500 edits, 10,000 cells read or formatted, 1 MiB). `sheet_structure_invalid`: fix the entry named by `reason` (whole rows `5:7` or columns `C:D`, an existing tab, a valid tab name; `describe_sheet` lists tabs and names). `sheet_too_large` with `details.reason: "WorkbookTooLarge"`: a sheet holds at most 100,000 filled cells, 25,000 formulas and 50 tabs (`details.limit`); nothing was written, so clear what it no longer needs or put the rest in another sheet. With `details.reason: "ImportTooLarge"`: the file is over the import limit in `details.max` (an .xlsx also by its unpacked size); split it. `sheet_import_xlsx`: an .xlsx becomes a new sheet (`create_sheet({ fileId })`); only a .csv imports into an existing one. `sheet_import_failed`: re-save as .xlsx or UTF-8 .csv. `sheet_conflict`: someone changed what your write touches since its `baseTx`; nothing was written, so read again (`details.cells`), decide, and resend with the new `baseTx`. To take back your own `edit_sheet` at tx N, `edit_sheet({ revertTo: "N-1", baseTx: "N" })`; a conflict there means others built on it, so tell the person instead. `#DIV/0!` and the like are cell values, not errors.

## Workspaces

- `not_in_workspace`: your key's person is not in the `workspace` you named. Call `list_workspaces`
  and use one whose `role` is not null, or leave `workspace` out to act in your home workspace.
- `workspace_not_found`: no workspace has that id or slug. Use one from `list_workspaces`.
- `component_exists` from `copy_widget`: the other workspace already has a widget of that
  name. Ask the person which to keep; delete the one there first only if they say so.
- `unknown_data_source` when moving a canvas with `update_canvas { id, workspace }`: the target
  workspace has no source of a name the canvas declares. Ask a Lead there to add it.

## Signing in

- `unauthorized`: the connection is not signed in. Ask the person to sign in again from their
  client's MCP settings (in Claude Code, `/mcp`), or to check the API key they configured.
- `connection_revoked`: someone disconnected this client in CanvasView. The person has to
  reconnect it; do not try to work around it.

## Out-of-date plugin

`get_kit_reference` returns `plugin.latest`, the current plugin version. This plugin's version
is at the top of [tools.md](../../reference/tools.md). If `plugin.latest` is newer, tell the
person to update the CanvasView plugin; tools or blocks may have changed. The server is the
source of truth: when a tool or prop here disagrees with what the server says, follow the
server.

## When CanvasView cannot do something

If a capability is missing, say so to the person and send a short description with
`send_feedback`. Never put customer data in feedback.
