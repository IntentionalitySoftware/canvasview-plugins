---
name: build-widget
description: Write a Custom Widget (Tier 2 sandboxed TSX) when Core Widgets and declarative ui, 3d, pdf, or graphic specs do not fit (or after eject_node). Covers source rules, data, shared state, drafting answers, sandbox limits, sizing, and saving to the unified Library.
---

# Build a Custom Widget (Tier 2 TSX)

A Custom Widget node (`kind: "widget"`) runs your TSX in a sandboxed frame. Pair Custom Widgets with Core Widgets and Tier 1 declarative nodes (`ui`, `3d`, `pdf`, `graphic`) on the same canvas—check `search_widgets` first for reusable pieces, or upgrade an existing declarative node in-place via `eject_node`. Reach for a Custom Widget whenever you want bespoke visual layouts, rich comparison cards, interactive client portals (`PinGate`), live board tallies/summaries (`uses: ["board"]`), custom calculators or algorithms, WebGL shaders, npm `packages`, `uses: ["members"|"files"|"access"|"board"]`, or `SchemaForm` / `RouteLink` / `ActionUnavailable` (TSX-only). For multi-node apps, `dataSources`, or npm `packages`, see build-app.

## The rules the server checks

- One TSX file with a **default export** accepting `{ data, theme, size }` (`theme`: `"light"` or `"dark"`; `size.width`: node width).
- **Static imports from `react`, `@canvasview/kit`, and declared `packages`** only. No dynamic `import()`, no `require`, and do not name identifiers `require` or `exports`.
- At most 256 KiB of UTF-8 source; whole canvas (including `data`) under 7 MiB.

A violation fails with `component_compile_failed` (naming node, line, and valid exports) and charges nothing. Run `validate_canvas` first (free).

## What the sandbox does not allow

- **No network.** `fetch`, remote images, and iframes are blocked. Pass inputs in `data`, read placed files (`uses: ["files"]`), or call an owner-approved data source via `useData` / `fetchData` (see build-app).
- **Styles are inline only.** No `<link>`, `@import`, webfonts or `url()` to an address: they would be blocked and the widget would show unstyled, so saving refuses them. Use Tailwind classes or the `style` prop, the organization's fonts (`font-sans`, `font-heading`), and `data:` images or placed files. `screenshot_canvas` lists any load the frame blocked.
- **Links do not open** (use `Note` or declarative `ui` for links). **No access** to cookies or the parent window.
- **Long loops stop**: work exceeding ~750 ms throws; unresponsive frames (>5 s) reset. Precompute heavy work before saving.
- **No sign-in screens or secret input fields in canvas UI**: never render inputs that ask viewers for passwords, API keys, or card numbers, or mimic CanvasView chrome. To call authenticated external APIs, use Lead-approved workspace Connections (`request_data_source` with `secretHeaders` / `secretQueryParams` / `secretPathParams` + `create_action` or `useData` / `fetchData`), where secrets stay on the server.

## Data, state and answers

| You need | Use |
| --- | --- |
| Precomputed read-only input | `data` prop |
| Node-scoped live state (filters, selection, single values) | `useWidgetState(key, initial)` |
| Named state shared across nodes | `useCanvasState(key, initial)` |
| Shared ordered list edited by multiple viewers | `useSharedList(prefix, initial?)` |
| Shared key-value map edited by multiple viewers | `useSharedMap(prefix, initial?)` |
| Per-person votes / sign-offs (writer-bound on server) | `useSharedGroup(prefix, { bound: true })` (`set(me, value)`) |
| Personal draft or feedback | `usePrivateState(initial)` |
| Fill the answer panel | `useDraft()` |
| Request human confirmation to submit | `useSubmit()` |
| Have the owner's agent act externally | `useMessages()` (see messages) |
| Organization people / assignment | `uses: ["members"]`, `useMembers()`, `PersonPicker` |
| Read/show/add placed canvas files | `uses: ["files"]`, `useFiles()`, `useFile(id)`, `readFile(id)` |
| Live board introspection (tallies, frames, notes, stickers, nodes) | `uses: ["board"]`, `useBoard({ kinds?, fields? })`, `useBoardSelection()`, `readFrame`, `stickersOn`, `arrowsFor`, `inFrame`, `byKind` |
| Live query over a `Database` table | `useTableQuery(tableId, query)` |
| Write/update/delete rows in a `Database` table | `useTableMutation(tableId)` (`insert`, `upsert`, `update`, `updateWhere`, `remove`, `removeWhere`, `mutate`) |
| Custom responsive D3 SVG/HTML | `useD3Container(renderFn, deps)` |

- `useWidgetState` / `useSharedState` return `[value, setValue, { error, loaded }]` (JSON, synced live). Always pass a functional updater `setValue(prev => next)` when deriving from current state — functional updaters send `expectedVersion` and automatically reapply onto the fresher server value on `version_conflict`, so concurrent writes are never silently dropped.
- For lists or maps edited concurrently in group mode (`useGroupMode()`), prefer `useSharedList(prefix, initial?)` (ordered items stored per key) or `useSharedMap(prefix, initial?)` (key-value entries stored per key) over a whole array/object in `useSharedState`: two viewers editing different items never touch the same key or conflict at all. For per-person sign-offs or votes, use `useSharedGroup(prefix, { bound: true })` with `set(me, value)` so unbound keys are ignored, and read server-verified display names from `authors[id]`.
- Use `<SchemaForm privateState />` for personal answers, or `usePrivateState`. Keep native controls controlled (or mark uncontrolled personal inputs `data-cv-private`); the compiler checks `useState`, `useReducer`, `useActionState`, `useOptimistic`.
- Call `draft?.(...)` and declare every drafted field in `answerSchema`. Prefer `draft` over `submit` so people can review first.

## People, files, and board

- **Members (`uses: ["members"]`)**: `useMembers()` returns `{ id, name, color }`. Store `{ id, name }` (or `{ name, external: true }` for outsiders). `PersonPicker` picks people, `PersonChip` renders them, `useViewer().isMe(value)` matches the viewer. Read the list yourself with `list_canvas_people`.
- **Files (`uses: ["files"]`)**: Attach images or assets via `place_file_from_signed_url` (fetches a signed/public `https://` URL up to 25 MiB and returns `file.id` without adding a loose board node) or `place_file`, then pass `file.id` in `data` and render `<Image file={id} alt="…" />` or `<FileCard file={id} />`. `useFiles()` returns `{ files, ... }`; `useFile(id)` returns `{ status, file, url }`; `await readFile(id, { as: "text" | "bytes" | "json" })` reads up to 5 MiB (e.g., CSV parsing); `await addFile()` prompts the user to attach a file when `canAdd` is true. A PDF requires a declarative `ui` node with `Pdf` or a `medium: "pdf"` node (`Pdf` renders nothing inside a Custom Widget). See [kit.md](../../reference/kit.md).
- **Board (`uses: ["board"]`)**: `useBoard({ kinds?, fields? })` subscribes live to frames, nodes (with full `meta.data`), open/closed instances, sticky notes, text, shapes, arrows, and stickers without an MCP round-trip. Narrow `kinds` (e.g. `["frame", "note", "sticker"]`) so unrelated node edits never re-clone across the iframe. Pair with pure helpers `readFrame(board, frameId?)`, `stickersOn(board, targetId)`, `arrowsFor(board, targetId)`, `inFrame(board, frameId)`, and `byKind(board, ...kinds)`. Call `board.focus(itemId)` inside a click handler to pan the viewer's own camera, `await board.getViewport()` for on-demand viewport bounds, and `useBoardSelection()` for the viewer's current selection. Never exposes TSX source, declarative spec AST, ink strokes, or user IDs/emails.

## One person in control

While one person uses a Custom Widget node, others see it locked until idle (~20 s) or closed (`set_canvas_state` always applies). Split collaborative parts into declarative nodes with `stateKey` (no lock), or call `useGroupMode()` when safe for concurrent edits.

## Use the kit and Tailwind

Compose `@canvasview/kit` blocks (`Note`, `DataTable`, `Chart`, `Decision`, etc. — inspect individual exports or hooks via `read_kit`, or read [kit.md](../../reference/kit.md)) alongside full Tailwind class names (no dynamic strings). Call `get_skill` `{ name: "design-system" }` first and use `bg-background`, `bg-surface`, `text-foreground`, `text-muted`, `border-border`, `bg-accent`, `text-accent-foreground`, `bg-brand-1`..`6`, `font-sans`, `font-heading`, `dark:`, and template role classes (`bg-block`, `text-block`, `text-block-muted`, `text-block-heading`).

```tsx
import { useDraft, useWidgetState, usePrivateState } from "@canvasview/kit";

type Option = { id: string; title: string; subtitle: string; price: string; score: number; tags: string[] };

export default function ShortlistCompare({ data }: { data: { eyebrow: string; heading: string; options: Option[] } }) {
  const [selected, setSelected, { error }] = useWidgetState<string[]>("selected", []);
  const [minScore, setMinScore] = usePrivateState(0);
  const draft = useDraft();
  const visible = data.options.filter((item) => item.score >= minScore);
  const toggle = (id: string) => setSelected((cur) => (cur.includes(id) ? cur.filter((x) => x !== id) : [...cur, id]));

  return (
    <div className="bg-background text-foreground font-sans p-5 grid gap-4">
      <header className="flex flex-wrap items-end justify-between gap-3 border-b border-border pb-3">
        <div>
          <p className="text-xs font-medium uppercase tracking-wider text-muted">{data.eyebrow}</p>
          <h2 className="text-xl font-heading font-semibold tracking-tight">{data.heading}</h2>
        </div>
        <div className="flex items-center gap-3">
          <label className="flex items-center gap-2 text-xs text-muted">
            Min <span className="font-semibold text-foreground tabular-nums">{minScore}</span>
            <input type="range" min={0} max={95} step={5} value={minScore} onChange={(e) => setMinScore(Number(e.target.value))} className="accent-current w-24" />
          </label>
          <span className="rounded-full border border-border bg-surface px-3 py-1 text-xs font-medium tabular-nums">{selected.length} picked</span>
        </div>
      </header>
      {error ? <p role="alert" className="text-sm text-danger">Not saved: {error}</p> : null}
      <div className="grid gap-3 sm:grid-cols-2">
        {visible.map((item) => {
          const picked = selected.includes(item.id);
          return (
            <button key={item.id} type="button" onClick={() => toggle(item.id)}
              className={`text-left rounded-xl border p-4 grid gap-2.5 transition-colors ${picked ? "border-accent bg-surface ring-1 ring-accent" : "border-border bg-surface hover:border-foreground/30"}`}>
              <div className="flex items-start justify-between gap-2">
                <div><div className="text-sm font-semibold">{item.title}</div><div className="text-xs text-muted">{item.subtitle}</div></div>
                <span className="text-sm font-semibold tabular-nums">{item.price}</span>
              </div>
              <div className="h-1.5 w-full rounded-full bg-background overflow-hidden"><div className="h-full rounded-full bg-accent" style={{ width: `${item.score}%` }} /></div>
              <div className="flex flex-wrap gap-1.5">{item.tags.map((t) => <span key={t} className="rounded-md border border-border bg-background px-2 py-0.5 text-xs text-muted">{t}</span>)}</div>
            </button>
          );
        })}
      </div>
      <footer className="flex items-center justify-between gap-3 border-t border-border pt-3">
        <span className="text-xs text-muted">Pick your shortlist, then send to Answer.</span>
        <button type="button" disabled={selected.length === 0} onClick={() => draft?.({ shortlist: selected })}
          className="rounded-lg bg-accent px-4 py-2 text-sm font-medium text-accent-foreground disabled:opacity-40">Send {selected.length || ""} to Answer</button>
      </footer>
    </div>
  );
}
```

See [contract-app.json](../../examples/contract-app.json) and [files-chart.json](../../examples/files-chart.json) for full canvases.

## Routes, sizing, and visual self-check

- **Multi-page Custom Widgets**: declare `routes: [{ path: "/", title: "Overview" }, { path: "/details", title: "Details" }]` and render with `useRoute()` + `RouteLink` (each person's page link shares per widget; `/c/<canvas>/<node>/<path>` opens full-window on the Focus surface).
- **Sizing & widescreen default**: Always set `size: { width }` (or `{ width, height }`; width `160–3200`, optional `height` `80–2400` defaulting to `240`) to match what the widget displays—suggested checkpoints: ~380–460 for focused cards, ~560–720 for calculators or split views, and ~760–1120 for comparison grids, dashboards, or portals. Height grows naturally up to 2400 without inner scrolling (pass explicit `height` on tables, boards, PDFs, or fixed-height visual containers); read `size.width` responsively. Across multi-node canvases, favor a widescreen desktop spread (~16:9, placing companion panels beside wide widgets rather than in a tall vertical scroll stack) unless the task calls for another layout.
- **Visual self-check**: after creating a Custom Widget node or making major layout/UI changes, call the direct tool `screenshot_canvas` with `{ id, nodeId }` (and optionally `viewport: "mobile"` or `theme: "dark"`) to inspect rendered output and catch iframe runtime/heartbeat errors, zero-height renders, clipping, or awkward density. Skip screenshots on minor data-only patches.

## Save to the unified 5-medium Library

For `dataSchema` (and widget `messages` schemas), `pattern` and `patternProperties` keys must use a `^` prefix, ASCII letters, digits, spaces, `_`, `-` or simple character classes, one optional final `{n}` or `{min,max}` (up to 128), and optional `$` (examples: `^item_`, `^[A-Z]{3}$`, 128 characters max); use `enum` for fixed choices. For `format`, use linear-time formats (`date`, `time`, `date-time`, `duration`, `uri`, `uri-reference`, `uri-template`, `email`, `hostname`, `ipv4`, `ipv6`, `uuid`, `json-pointer`, `json-pointer-uri-fragment`, `relative-json-pointer`—use `uri`, not `url` or `regex`). Schemas with patterns or formats require strings and keys of at most 16,384 characters.

Save reusable Custom Widgets via `save_widget` (`name` 2–64 lowercase/digits/hyphens, searchable `description`, optional Draft-7 `dataSchema` <= 16 KB, `cases` 1–10 named `{ name, data }` payloads <= 64 KB, `exampleData` <= 16 KB, `packages`, `routes`, and `note`) or promote an existing canvas node with `save_from_canvas` (automatically capturing `packages` and `routes`). Every save increments a monotonic `version`; reuse the latest with `{ kind: "widget", ref: "<name>", data }` (or pin `{ ref: "<name>", refVersion: N }`), inspect or restore history with `list_widget_versions` / `restore_widget_version`, or copy across workspaces via `copy_widget`.

## Review use

For an existing canvas, managers can call `read_canvas_engagement({ canvas })` and `list_canvas_engagement_events({ canvas, node })`. Use `read_canvas_usage({ canvas, groupBy: "version" })` to compare visits and interactions across revisions. Check the version and sample coverage. Missing samples say nothing about demand. Lots of inputs can mean exploration or friction. Confirm with the person before redesigning.

## Common mistakes

- Hardcoding titles, prose copy, numbers, or dataset rows inside TSX literals without reading `{ data }`: pass them in `node.data` and read `{ data }` so teammates can edit copy for free in **Edit Content** and future refreshes use `patch_canvas` with `data` without recompiling TSX.
- Leaving rich multi-column layouts squeezed into a narrow width instead of sizing the node for its content.
- Fetching URLs instead of `data` / `useData`, storing shared choices in `usePrivateState`, or drafting undeclared `answerSchema` fields.
- Building one giant monolithic Custom Widget when composing focused Custom Widgets alongside Core Widgets and declarative nodes (`pdf`, `graphic`, `3d`, `ui`) would be cleaner and easier to collaborate on.
