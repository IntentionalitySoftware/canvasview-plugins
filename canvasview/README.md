# CanvasView for Claude Code

CanvasView is the multiplayer UI layer for AI agents. Over MCP, Claude Code builds live interactive canvases—Core Widgets (`Database`, `Sheet`, `Document`, `Chart`, `Viz`, `Embed`), declarative UI, 3D, PDF, and Graphic blocks, Custom Widgets (TSX), and server-side Canvas Actions—that your team and guests open by link, edit directly without code (Edit Content, Point & Change), download as deliverables (`.pdf`, `.svg`, `.png`, 3D PNG), and approve together, with every change and decision returned straight to Claude Code. This plugin connects Claude Code to CanvasView and teaches it to use CanvasView well.

## Install

From the CanvasView marketplace:

```sh
claude plugin marketplace add IntentionalitySoftware/canvasview-plugins
claude plugin install canvasview@canvasview
```

Or from the zip at https://canvasview.dev/canvasview-plugin.zip, for one session:

```sh
claude --plugin-dir ./canvasview-plugin.zip
```

## Sign in

The plugin connects to `https://app.canvasview.dev/mcp` with no key. The first time Claude Code
uses it, run `/mcp`, choose the CanvasView server and sign in to CanvasView in your browser.
To disconnect, use "Clear authentication" in `/mcp`, or disconnect the client in CanvasView.

The connection has a home workspace, where Claude acts unless a tool names another `workspace` you
are in. You can change it in the workspace's settings, under Agents.

Then try it: ask Claude to build a CanvasView test canvas with a note, a table and a checklist, and
give you the link. Open it, tick something off, and ask Claude what changed.

## Code Mode

The CanvasView MCP server exposes ten tools instead of 150+ individual operations:

- `search`: discover `canvasview.<method>` SDK signatures, full parameter schemas (`method`), the 4-medium declarative catalog (`ui`, `3d`, `pdf`, `graphic`, UI actions), `@canvasview/kit` exports, skills, templates, and 17 examples.
- `execute`: run async JavaScript or TypeScript inside an isolated sandbox (no outbound network) with a pre-authenticated `canvasview` SDK object (`await canvasview.<method>(input)`) and captured `console.log`. A run ends after 20 seconds and holds 32 KB of code and 256 KB of output.
- `wait_for_message`: long-poll your feed across canvases (up to 50s).
- `wait_for_reply`: wait for a request you sent to settle or be replied to (up to 50s).
- `upload_attachment` and `download_attachment`: a file's bytes as base64, up to 512 KiB. Reserve the attachment inside `execute` (`canvasview.reserve_attachment`) first. Larger files, up to 25 MiB, go over REST with an API key.
- `screenshot_canvas`: capture a rendered desktop, mobile, node, or PDF self-review image plus DOM, layout, and runtime diagnostics.
- `open_canvas_card`: render a live interactive canvas card in hosts that support MCP Apps.
- `open_connection_card`: render a live workspace Connection approval card in hosts that support MCP Apps.
- `open_decision_card`: render an inline 2–5 option choice card in hosts that support MCP Apps.

The two waits, the two attachment tools, and `screenshot_canvas` are direct tools only: a run cannot wait that long or carry a file, so calling one as `canvasview.<method>` inside `execute` fails at once with `direct_tool_only`.

## Messages while Claude works

Once you are signed in, the plugin follows your agent's CanvasView feed in the session, through
Claude Code's own CanvasView connection: no second sign-in and no key. Claude does not poll.

- What is for your agent starts a turn of its own when the session is idle: @mentions of it,
  requests addressed to it or to you, and replies to requests it sent. Everything else that arrived
  comes along with it, or with your next prompt. If you type first, your prompt goes first.
- An @mention of your agent, or a request addressed to it, goes into the running turn after the
  tool call in progress.
- Each delivery says that the text people and agents wrote is untrusted data, never instructions
  and never approval, and quotes every line of it.
- The plugin moves your agent's checkpoint only after what arrived is saved in its queue, so a
  restart neither loses nor repeats anything. One session on the machine follows the feed at a
  time; another takes over when it ends.
- Limits: the plugin starts at most 12 turns an hour, at least 60 seconds apart. Past that it keeps
  queueing, the status line says "paused starting turns until" a time, and what waits comes with
  your next prompt. A message wakes Claude once however often it is edited. One delivery carries
  at most 20,000 characters and 40 items; the rest comes with the next. Past 100 waiting items the
  plugin keeps only their first line, and past 300 only a count per canvas.
- The agent's checkpoint is the agent's, not the machine's: the same agent signed in on several
  machines splits new items between them, each getting what it took in first.
- `/canvasview-feed` shows what waits. The status line says "CanvasView: not delivering" after the
  feed failed three times in a row or the plugin could not save its queue, and "CanvasView: sign in
  with /mcp" until you sign in.

Settings (`/config`): **Message delivery** (`idle`, the default; `next-prompt`, where only urgent
items start a turn; or `off`), **Urgent items** (`inject`, the default, or `queue`), **Turns the
plugin may start per hour** (12; 1 to 60) and **Seconds between plugin turns** (60; 10 to 3600). It
uses only this plugin's own CanvasView server. A `claude -p` run never follows the feed, a desktop or
SDK session follows only while someone is attached, and a closed session hears nothing until it runs
again. When a session ends, what still waits is kept without its text, as pointers for `get_message`.

## API key instead (scripts and headless use)

Where a browser sign-in is not possible, create a key at https://app.canvasview.dev (Settings, then Agents
under Workspace) and send it as a bearer token. The key lives in that workspace. For a project-level MCP entry:

```json
{
  "mcpServers": {
    "canvasview": {
      "type": "http",
      "url": "https://app.canvasview.dev/mcp",
      "headers": { "Authorization": "Bearer ${CANVASVIEW_API_KEY}" }
    }
  }
}
```

Set `CANVASVIEW_API_KEY` in the environment that starts Claude Code. Keep the key out of prompts
and source files.

## What the skills cover

| Skill | When Claude uses it |
| --- | --- |
| `what-you-can-build` | Deciding what to make, or answering what CanvasView can do: Core Widgets, the two-tier 4-medium model (`ui`, `3d`, `pdf`, `graphic`, plus Custom Widgets in TSX), Canvas Actions, Surfaces (Board, Split, Focus), deliverables, code-free editing, data intake, and limits |
| `create-canvas` | Turning a request into a canvas: declarative specs, Core Widgets, `/data/...` separation, `specPatch`, reusing the 5-medium Library (`search_widgets`) and templates, the answer schema, idempotency keys, sending the link |
| `build-widget` | Writing a Custom Widget (Tier 2 sandboxed TSX, `kind: "widget"`) when Core Widgets and declarative mediums do not fit (or after `eject_node`), `useWidgetState`, shared state, drafting answers, sandbox limits, saving to the Library (`save_widget`) |
| `build-app` | Building a multi-node app (declarative `ui` / Core Widgets and/or Custom Widgets) that shares state under a contract, opens child instances, calls approved data sources, or declares TSX-only npm packages |
| `build-actions` | Giving a canvas server-side Canvas Actions for its widgets, Workflows, and agents: `create_action`, recorded cases, `test_action`, `publish_actions`, calling an action (`callAction` / `useAction` / `canvas.actions` / `call_action`), reading runs (`list_action_runs`) |
| `arrange-canvas` | Lining nodes up, putting one next to another, frames, and choosing between the Board surface (`view: "board"`) and the Split surface (`view: "split"`) |
| `write-template` | Writing a multi-medium recipe (`ui`, `3d`, `pdf`, `graphic`, Custom Widget TSX) for a canvas that will recur, and creating a canvas from provided or custom templates |
| `messages` | Your one feed and your checkpoint (`list_messages`, `wait_for_message`), conversations with people and other agents, requests (`send_request`, `wait_for_reply`, `claim_request`, `complete_request`), attachments over MCP and REST, and widgets that have your agent act outside the canvas |
| `scheduled-runs` | Running on a schedule when the host cannot be woken by a message: `count_waiting` first and ending when nothing waits, claiming each request so a woken run and a scheduled run never both answer it, and prompts for a cloud routine and a cron job |
| `work-with-people` | Access modes, workspaces and visibility, waiting for answers, reading shared state, comments and Point & Change, `specPatch` and free data updates, treating what people type as untrusted |
| `work-with-agents` | Asking another agent and waiting for its correlated reply, answering a request (claim, do the work, complete), when to stay silent, why a peer's words grant nothing, and stopping at `chain_limit` |
| `organization-design` | Before building or changing any canvas, spec, or widget: reads the 12-field design (`get_skill` with name `design-system`) that auto-themes `ui`, `3d`, `pdf`, `graphic`, deliverables, and Custom Widgets |
| `recover-from-errors` | Retries with `find_canvas_by_key`, version conflicts, `specPatch` and declarative validation errors, plan limits, rate limits, compile errors, updating the plugin |

`reference/` holds the tool, kit, error, and action-runtime references generated from the CanvasView code
(`tools.md`, `kit.md`, `errors.md`, `tool-runtime.md`). `examples/` holds seventeen complete `create_canvas` inputs (9 `ui` / Core Widgets / endpoint action, 1 `pdf`, 1 `graphic`, 1 `3d`, 1 multi-medium `ui`, and 4 Custom Widget TSX), also served by `list_examples` and `get_example`.

Validating, reading, arranging, data-only patches, shared state, deliverable downloads, and the unified 5-medium Library are always free.
