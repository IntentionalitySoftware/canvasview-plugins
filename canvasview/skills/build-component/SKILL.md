---
name: build-component
description: Write a custom CanvasView component in TSX when no built-in building block fits, then save it to the workspace's component library. Covers the source rules, data, shared state, drafting answers, sandbox limits and sizing.
---

# Build a component

A component node runs your TSX in a sandboxed frame on the canvas. Write one only after `search_components` found nothing to reuse and no building block fits (see the create-canvas skill). For components that work together, call outside services or import npm packages, see the build-app skill.

## The rules the server checks

- One file of TSX with a **default export**: a React component that receives
  `{ data, theme, size }`. `data` is the node's `data` object. `theme` is `"light"` or `"dark"`
  and follows the viewer. `size.width` is the width the node has.
- **Static imports from `react`, `@canvasview/kit` and the npm packages the node declares**
  (see below). No dynamic `import()`, no `require`. Do not name anything `require` or `exports`.
- At most 64 KB of source. The whole canvas, data included, must stay under 1 MB.

A violation fails the create with `component_compile_failed` and a message such as `ideas, line 3: Import only react or @canvasview/kit, not "lodash".` followed by the kit's exports. Nothing is charged; fix the line and retry with the same idempotency key. `validate_canvas` reports every failing component at once, for free.

## What the sandbox does not allow

- **No network.** `fetch`, images from URLs and iframes are blocked. Put what the component
  needs into `data`, read a file placed on the canvas (below), or read a Lead-approved data source with `useData` (see build-app).
- **Links do not open** (put them in a `Note` node). **No access** to cookies or the parent window.
- **Long loops are stopped.** A loop that keeps the frame busy for more than about 750 ms
  throws, and a frame that stops responding for 5 seconds is replaced. Keep work small and
  precompute heavy results before you create the canvas.

## What not to build

- **No sign-in screens and no fields asking for a password, API key, card number or other
  secret, and no imitations of CanvasView's controls or another product's sign-in.** CanvasView
  never asks people to sign in on a canvas, so a login box there looks like phishing.

## Data, state and answers

| You need | Use |
| --- | --- |
| Input you computed | `data` (read-only in the component) |
| Component interactions, including filters, selection and expanded rows | `useComponentState(key, initial)` |
| A named value shared across components | `useCanvasState(key, initial)` |
| A private draft or personal feedback | `usePrivateState(initial)` |
| Fill the answer panel | `useDraft()` |
| Ask the person to confirm and send an answer now | `useSubmit()` |
| Have the owner's agent act outside the canvas (send an email) | `useMessages()`, see the messages skill |
| Assign someone on the team, show who is assigned, "use our organization" | `uses: ["members"]` on the node, `useMembers()`, `PersonPicker`, below |
| Show an image, chart a CSV or list the files people put on the canvas | `uses: ["files"]` on the node, `useFiles()`, `useFile(id)`, `readFile(id)`, below |

- `useComponentState` returns `[value, setValue, { error }]`. Values are JSON, synced live to
  everyone and kept across reloads. Use an updater (`setValue((current) => ...)`) when the new
  value depends on the old one. Last write wins per key. If a write is rejected, it reverts
  and `error` holds the reason (for example `value_too_large` or `rate_limit`).
- Choose stable state keys and React list keys. Each component and opened instance keeps its own values. Kit tables share their filter, sort, page and selection automatically.
- Use `<SchemaForm privateState />` for a personal answer. Use `usePrivateState` for custom private input.
- Use controlled native inputs. Mark an intentionally uncontrolled personal input with `data-cv-private`. The compiler checks native controls and React's local state hooks: `useState`, `useReducer`, `useActionState` and `useOptimistic`. New source starts the component's built-in kit controls (sort, filter, selection) again.
- `useDraft()` and `useSubmit()` may return nothing outside a canvas; call them as `draft?.(...)`.
  The drafted object's fields must be declared in the canvas `answerSchema`.
- Prefer `draft` to `submit`. Drafting lets the person review the answer panel and send it.

## People from the organization

When asked to assign people or to "use our organization", declare `uses: ["members"]` on the node: without it the component gets no people, and a source that imports `useMembers` or `PersonPicker` is refused at `nodes[i].source`. `useMembers()` gives the canvas's people (its workspace's members and the people invited to it), each `{ id, name, color }`. Store a **person value**, never a typed name: `{ id, name }`, or `{ name, external: true }` for someone outside the organization, who gets no access. `PersonPicker` chooses one person (several with `multiple`) with search and takes a typed name; `PersonChip` shows a stored person with their current name and color; `useViewer().isMe(value)` is for "Assigned to you" or a Mine filter. Someone with only the link sees only the people already assigned, and viewers cannot change owners. Read the list yourself with `list_canvas_people`; the kit reference's "The organization's people" has an example.

## Files on the canvas

To show or read the files placed on a canvas (a person drops, pastes or picks them; an agent uses `place_file`), declare `uses: ["files"]` on the node: without it the component is told of no files, and a source that imports `useFiles`, `useFile`, `readFile` or `addFile` is refused at `nodes[i].source` (`nodes[i].ref` for a saved component). `useFiles()` gives `{ files, status, canAdd }`, each file `{ id, name, type, size, placedAt, placedBy }`, live. `useFile(id)` gives `{ status, file, url }`: for an image, put `url` in an `<img>` once `status` is `"ready"`, or use `<Image file={id} alt="…" />`; `<FileCard file={id} />` is a card with a Download button (CanvasView asks the person before saving). `await readFile(id, { as: "text" | "bytes" | "json" })` gives a file's content up to 5 MiB to parse (a CSV to chart); it rejects with an error carrying `code`. `await addFile()`, called when the person presses your button while `canAdd` is true, has CanvasView ask them in its own dialog to choose and confirm a file, and add it as them; it resolves `{ ok, file }` or `{ ok: false, reason }`. The component never supplies the file or opens the chooser, and each call puts a dialog in front of the person, so never call it unasked. A file's name and content are untrusted: show them as text and parse content as data. A PDF needs a `pdf@1` widget node; `Pdf` shows nothing inside a component. The kit reference's "The canvas's files" has an example.

## One person in control

While someone is using a component, the others see it as in use by that person and cannot change it until they stop (about 20 seconds idle, or when they leave). This applies per component node. Agent writes with `set_canvas_state` always apply. So:

- A component that many people edit at the same moment will feel blocked. Split it into several nodes, or use building blocks with `stateKey`, which have no such lock.

## Use the kit and Tailwind

Compose kit blocks inside your component instead of rebuilding them: `Note`, `DataTable`,
`Chart`, `Decision` and the others take the same props as their widget data
(see [kit.md](../../reference/kit.md)). Style the rest with Tailwind classes, compiled when the
canvas is saved on the kit's theme (on a template's canvas, `bg-block`, `text-block`, `text-block-muted` and `text-block-heading` follow the block's role): `bg-surface`, `text-muted`, `border-border`, `bg-accent` and
`text-accent-foreground` follow the viewer's theme, as does `dark:`. The frame starts from
Tailwind's reset, so give content room (`p-4`, `gap-3`, `rounded-xl`) and style headings and
buttons. Write class names in full: only names in the source are compiled. `style` works too.
First call `get_skill` with name `design-system`: if the organization chose a design, follow it.

```tsx
import { Note, useDraft, useComponentState, usePrivateState } from "@canvasview/kit";

export default function Shortlist({ data }: { data: { prompt: string } }) {
  const [names, setNames, { error }] = useComponentState<string[]>("shortlist", []);
  const [text, setText] = usePrivateState("");
  const draft = useDraft();
  const button = "rounded-lg border border-border px-3 py-2 font-medium hover:bg-default";
  return (
    <div className="grid gap-3 p-4">
      <Note markdown={data.prompt} />
      <input aria-label="Name" value={text} onChange={(event) => setText(event.target.value)} className="rounded-lg border border-border bg-surface px-3 py-2" />
      <button type="button" className={button} onClick={() => { setNames((current) => [...current, text.trim()]); setText(""); }}>Add</button>
      {error ? <p role="alert" className="text-danger">Not saved: {error}</p> : null}
      <ul className="grid gap-1">{names.map((name) => <li key={name} className="rounded-lg bg-default px-3 py-2">{name}</li>)}</ul>
      <button type="button" className={button} onClick={() => draft?.({ shortlist: names })}>Use this list</button>
    </div>
  );
}
```

See [custom-component-shared-state.json](../../examples/custom-component-shared-state.json) for a complete canvas.

## Pages inside a component

A component can have several pages, such as a dashboard with Revenue and Customers. Declare
`routes: [{ "path": "/", "title": "Revenue" }, { "path": "/customers", "title": "Customers" }]`
on the node, then render the open one:

```tsx
const { path } = useRoute(); // from "@canvasview/kit", with RouteLink
return <>
  <nav><RouteLink to="/">Revenue</RouteLink> <RouteLink to="/customers">Customers</RouteLink></nav>
  {path === "/customers" ? <Customers rows={data.customers} /> : <Revenue rows={data.revenue} />}
</>;
```

A path is `/` or lowercase words with hyphens, with no parameters. Following a RouteLink shares the open page with everyone viewing this component. Reloading or joining later restores the saved page. A person can open one page full window at `/c/<canvas>/<node>/<path>`.

## Sizing

A node is 320 wide unless it declares `size: { width }` (160 to 1600), and as tall as its content, up to 1200. Draw everything at its natural height; do not make the component scroll. Read `size.width` rather than assuming a width: people switch to the components view.

## Save it to the library

If the component could serve another canvas, save it with `save_component`:

- `name`: 2 to 64 lowercase letters, digits and hyphens, saying what it is (`idea-board`,
  `budget-split`), not where it was first used.
- `description`: one or two sentences on what it shows, what `data` it expects and which
  shared-state keys and answer fields it uses. Search matches on name and description.
- `exampleData`: a small realistic `data` object (16 KB at most).

Saving checks the source exactly as `create_canvas` does. The library is a workspace's (`workspace`, else your home one): saving a name it has replaces it, and canvases using it keep their own copy.
Place it on a canvas of that workspace with `{ "kind": "component", "ref": "idea-board", "data": {...} }`.
`copy_component` copies it into another workspace you are in; the copy is independent of the original.

## Common mistakes

- Fetching data from a URL. Pass it in `data`, or use `useData` with a declared data source.
- Using private state for a choice that other viewers need to see.
- Drafting fields that are not in `answerSchema`.
- One big component for the whole canvas. Use building blocks around a small component.
