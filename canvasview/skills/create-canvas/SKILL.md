---
name: create-canvas
description: Create a CanvasView canvas when someone needs people to decide, review, approve or work on something together and the answer must come back to you. Covers choosing building blocks, the answer schema, reusing saved components and sending the link.
---

# Create a canvas

A canvas is a page of components that people open by link. Over MCP, inspect schemas with `search` and run SDK calls inside `execute` (`await canvasview.validate_canvas(...)`, `await canvasview.create_canvas(...)`),
then send the link (or `open_canvas_card` in MCP App hosts) and read back structured answers and shared state. Creating a canvas costs money (see `get_balance`), so get it right the first time.

## 1. Start from the purpose

Before you write any nodes, answer three questions, in your head or with the person:

- **What must come back?** A choice, a yes or no, a few numbers, a ticked list, free text. This becomes the `answerSchema`. If nothing comes back and people simply work on it together, make a canvas with no answer form (below).
- **Who will use it?** One decider, a reviewer, a whole team at once. This decides the access mode (see the work-with-people skill). Component interactions are shared. Mark personal drafts explicitly private.
- **What do they need to see to answer well?** Only the evidence that changes the answer. Leave out everything else, and never send secrets or data the person should not see.

Then pick the shape:

- **Decision canvas**: one question, evidence, and an input block that drafts the answer. This is the default.
- **A canvas people keep working in**: leave out `answerSchema` (and `question` if the title says enough). People work over time (a board, a shared list, a live table); there is no answer panel, the canvas never
  becomes `answered`, and it stays open until you close it or it expires. Keep values in shared state automatically. Give a value a `stateKey` to read it by name with `get_canvas_state`; refresh data with `patch_canvas`.
  Blocks there need no `field`: there is no answer to draft into.
- **Open decision**: an `answerSchema` with `stayOpen: true` accepts any number of answers.
- **Your agent acts outside the canvas** (sends an email): message types on a component, in the messages skill.

## Reuse a whole canvas

Before building a new canvas, call `search_templates` with a short description of the workflow (or empty query to browse). It matches by name, purpose, aliases and semantic fit, and returns a `searchId` alongside matching templates (including CanvasView's own `fromCanvasView` templates). Read a match with `get_template`, then check it with `validate_canvas` and create it with `create_canvas { idempotencyKey, template: "<name>", content: {...}, searchId, useCase }`:
- Pass `searchId` from `search_templates` (or `search_components`) and an optional one-sentence `useCase` (without secrets or account names) on `validate_canvas` and `create_canvas`—even when no template matched and you build a custom canvas. That lets the team turn recurring missed searches into templates.
- If `validate_canvas` returns `questions` (missing required fields or choices the recipe marks in `requires`, such as `access`), answer them from your available context first; ask the person only when your context does not settle the choice.
- `title`, `expiresInHours`, `stayOpen` and `access` still override the template's defaults.

When a person reviewing or editing a canvas states a standing team preference ("on every internal handoff, put X at the top"), check `template` on `get_canvas` to see if the canvas came from a template, confirm the reusable wording with them, and save or update the template with `save_template` (including `note` and `sourceCanvasId`). Earlier versions stay in history (`list_template_versions` / `restore_template_version`). Read the write-template skill first.

If a canvas conversation receives a message saying its template has a newer version, call `get_template` to inspect it, `list_template_versions` to read what changed and why, and follow the Preference line in the message (`ask_user`: ask the person before patching; `apply_if_safe`: patch if live data and edits are preserved; `info_only`: leave the canvas as is).

## 2. Reuse before you write

1. If the request resembles an earlier canvas, call `search_components` first (an empty query lists the most used). Reuse a match with `{ "kind": "component", "ref": "<name>", "data": {...} }`. `get_component` returns the source if you need to fork it.
2. Otherwise use the built-in building blocks as widget nodes. They cover most needs:

| Need | Block (widget) |
| --- | --- |
| Context, instructions | `Note` (`note@1`) |
| One record, labeled fields | `RecordDetail` (`facts@1`) |
| Rows of data | `DataTable` (`table@1`) |
| Trends, comparisons over time | `Chart` (`chart@1`) |
| Headline numbers with change | `MetricTiles` (`metric@1`) |
| Two to four options side by side | `Comparison` (`comparison@1`) |
| A contract or long text, a diff | `DocumentViewer` (`document@1`) |
| Dated events | `Timeline` (`timeline@1`) |
| A message thread to read; results of checks | `Conversation` (`conversation@1`); `StatusList` (`status-list@1`) |
| An image, a PDF to read, or any file to download, once the canvas exists: `place_file`, then `patch_canvas` (the messages skill) | `Image` (`image@1`); `Pdf` (`pdf@1`); `FileCard` (`file@1`) |
| Pick one option | `Decision` (`decision@1`) |
| A few typed fields | `SchemaForm` (`form@1`) |
| Tasks with owners, to do, doing, done | `Checklist` (`checklist@1`), or `Board` (`board@1`) for cards in columns |
| Approve or reject a statement | `Approval` (`approval@1`) |
| Explore numbers live | `Calculator` (`calculator@1`) |

3. Write a new component only when no block fits, for example a custom interaction or a layout the blocks cannot express. Follow the build-component skill, and save it with `save_component` if reusable.
   First call `get_skill` with name `design-system`: if the organization chose a design, follow it.

Give each node, widget or component, a `title` in the reader's words, such as "Open tickets"; without one its heading is the widget type, or "Made by an agent" on a component.
Exact props for every block are in [kit.md](../../reference/kit.md) (also returned by `get_kit_reference`). Exact tool inputs are in [tools.md](../../reference/tools.md).

## 3. Wire answers correctly

Input blocks (`Decision`, `SchemaForm`, `Checklist`, `Approval`, `Calculator`) draft into the answer panel when you give them `field`. Every `field` must be declared in `answerSchema`:

- `Decision` with `field: "choice"` → `choice` as a string, ideally an `enum` of the option values. With `requireReason: true` it also drafts `choiceReason`; declare that too.
- `Checklist` → an `array` with `items: { "type": "integer" }` (the indexes of the items done). People pick owners of its items and of `Board` cards from the workspace's people; to set one, give `owner` a person: `{ "id", "name" }` with an `id` from `list_canvas_people`, or `{ "name": "Acme legal", "external": true }` for an outsider. A plain name is refused.
- `Approval` and `Calculator` → an `object`.
- `SchemaForm` → an `object` in `field`, or with `spread: true` one answer field per property.

Mark only what you truly need as `required`: an answer missing a required field is rejected. After the first answer the canvas becomes `answered` and accepts no more changes, unless you set `stayOpen: true`.

## 4. Create it

```json
{
  "idempotencyKey": "vendor-renewal-2026-11-acme-v1",
  "title": "Vendor renewal",
  "question": "Should we renew with Acme?",
  "nodes": [
    { "id": "context", "kind": "widget", "widget": "note@1", "data": { "markdown": "Contract ends **1 December**." } },
    { "id": "choice", "kind": "widget", "widget": "decision@1",
      "data": { "options": ["Renew", "Switch"], "field": "choice" } }
  ],
  "edges": [{ "from": "context", "to": "choice" }],
  "answerSchema": {
    "type": "object",
    "properties": { "choice": { "type": "string", "enum": ["Renew", "Switch"] } },
    "required": ["choice"]
  }
}
```

- **Idempotency key**: one unique key per canvas you intend to create, derived from the task (not random on every attempt). Retrying with the same key and the same input never creates
  or charges twice. Changing the input under the same key is an `idempotency_conflict`.
- Node `id`s are yours: short, stable, readable (`context`, `costs`, `choice`). Edges and `arrange_canvas` refer to them.
- `expiresInHours` defaults to a week (168) unless a Lead or an Admin changed it; the maximum is 2160 (90 days).
- `workspace` (an id or slug from `list_workspaces`) creates it there, else in your home workspace; it uses that workspace's saved components, templates and data sources.
- `tags`: file recurring or related canvases at creation with up to 10 workspace tag names (1 to 40 characters, case-insensitive). For a recurring series (such as a daily brief or weekly ops review), pass `{ "name": "Weekly ops", "stacked": true }` so the tag starts stacked on the Canvases list without overriding the workspace if someone later unstacks it. To change tags on an existing live canvas for free (no new version), read its current `tags` with `get_canvas` and call `update_canvas` with `id` and `tags` alone (mixing `tags` with `spec` fails with `tags_alone`). Use `list_canvases` with `tag` to find earlier issues in a series.
- With edges, nodes are laid out top to bottom along them; without edges, in a grid.

The result has `id`, `url`, `version`, `tags` and `unitsLeft` (included updates left).

### Stages in frames

A tool canvas with stages declares a `kind: "frame"` node for each (`size` 240 to 6000 by 160 to 4000, default 960 by 640) and names it in each member's `frame`. A frame clips overflow, takes no edges and counts toward the 100 nodes.

```json
{ "id": "brief", "kind": "frame", "title": "Step 1: Brief" },
{ "id": "brief-form", "kind": "component", "ref": "brief-form", "frame": "brief" }
```

## 5. Send the link

Give the person the `url` with one sentence on what you need from them and by when, then follow the work-with-people skill to wait for the answer, a message with an `answer` typed part in your feed (`wait_for_message { canvases: [canvas], contents: ["answer"] }`). A link gives View only, signed in or not: only people invited by address (`access.invited`, participant or above) and members of the organization who have the canvas answer, vote, comment or send from it, signed in. Invite by address everyone else who should take part.

## Start from an example, and validate first

Call `list_examples` and start from the closest with `get_example`: a complete, working `create_canvas`
input. Replace its `idempotencyKey` and sample data. Before `create_canvas`, `update_canvas` or
`patch_canvas`, send the same input to `validate_canvas`: it runs the real call's checks (all but an image, PDF or file node's file, which only the real call checks), charges
nothing, and returns `issues` with a `path` into your input, or `priceMicroUsd` when valid. Fix them all.

- [decision-with-evidence.json](../../examples/decision-with-evidence.json): a vendor choice with evidence and a reason.
- [data-review.json](../../examples/data-review.json): metrics, table, chart and a verdict form.
- [approval.json](../../examples/approval.json): a document with highlights and an approval, invited people only.
- [group-poll.json](../../examples/group-poll.json): a live team poll; the organizer closes it and submits the result.
- [launch-board.json](../../examples/launch-board.json): a team board with no answer form, a board and a table to refresh.
- [custom-component-shared-state.json](../../examples/custom-component-shared-state.json): one custom component with `useSharedState`.
- [checklist-review.json](../../examples/checklist-review.json) and [calculator-decision.json](../../examples/calculator-decision.json): a shared checklist or calculator, then a decision.

## Common mistakes

- An input block's `field` missing from `answerSchema`, or the reason field forgotten.
- Writing a component for something `DataTable` or `Decision` already does.
- Sending the whole dataset when ten rows decide the question. The canvas limit is 1 MB.
- A new idempotency key on every retry, which can create and charge for duplicate canvases.
- Asking several unrelated questions on one canvas. Make one canvas per decision.
