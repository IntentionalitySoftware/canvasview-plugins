---
name: build-widget
description: Use when writing or editing a sandboxed CanvasView Custom Widget in TSX, including after eject_node.
---

# Build a Custom Widget

A `kind: "widget"` node runs in a sandboxed frame. Use `read_kit` for imports and signatures (over MCP: `read_kit({ medium: "tsx", names: ["useWidgetState"] })`). `SchemaForm`, `RouteLink` and `ActionUnavailable` are TSX-only.

## Source and sandbox

- One TSX file, default export receiving `{ data, theme, size }`. `theme` is `"light"` or `"dark"`. Pass editable content in `node.data` so people can change it without recompiling.
- Use the available desktop width to show controls and results together. Reflow as `size.width` narrows. For tools people operate independently, prefer separate canvas nodes over sections inside one widget.
- Use static imports from React, `@canvasview/kit`, `@canvasview/bridge` or declared `packages`. No dynamic imports, `require` or identifiers named `require` or `exports`. Limit: 256 KiB UTF-8 source, 7 MiB whole canvas.
- For npm, declare exact versions in `packages`, including peers but not the provided React 19 or React DOM. Versions must be at least three days old, not deprecated and free of malware advisories. `validate_canvas` checks packages and compilation before saving.
- No direct network, external images, iframes, cookies or parent window. Links don't open; use declarative `ui` for external links. Long loops throw after about 750 ms; unresponsive frames reset after 5 seconds.
- Never mimic CanvasView chrome or collect passwords, API keys or payment details. Reach services through approved `dataSources` for reads and Canvas Actions for durable writes (see `build-actions`). Secrets stay on the server.
- Follow the workspace's `design-system`. Write Tailwind classes in full so the compiler sees them. Kit tokens (`bg-surface`, `text-foreground`, `font-heading`, `bg-block`) follow the theme and template role. Use inline styles or classes, not remote fonts, stylesheets or image URLs.

## State and answers

| Scope | Kit |
| --- | --- |
| Private to one viewer until unmount | `usePrivateState(initial)` or `<SchemaForm privateState />`. Control personal inputs or mark uncontrolled ones `data-cv-private`. |
| Shared within the widget or instance | `useWidgetState(key, initial)` |
| Shared canvas-wide | `useCanvasState(key, initial)`. `useSharedState` is canvas-wide on a root widget but instance-local in a child. See `build-app` for contract scopes. |
| Concurrent edits to separate items | `useSharedList(prefix)` or `useSharedMap(prefix)`; declare `<prefix>:*` under a contract. |
| Writer-bound votes or sign-offs | `useSharedGroup(prefix, { bound: true })`, `set(me, value)` and server-verified `authors[id]` |
| Live `Database` records | `useTableQuery(tableId, query)` and `useTableMutation(tableId)` |
| Answer panel | `useDraft()` fills declared `answerSchema` fields for review. `useSubmit()` requests human confirmation. |
| Request to the owner's agent | `useMessages()` and declared `messages` |

By default, one viewer controls the widget until idle or closed. `useGroupMode()` removes that lock for concurrent use. A frame can reload: keep durable values in server-backed state, not React state.

Until `loaded`, the initial value isn't evidence that a key is empty. A functional update sends `expectedVersion` and retries against newer state. Show rejected writes:

```tsx
import { useWidgetState } from "@canvasview/kit";

export default function Counter({ data }: { data: { label: string } }) {
  const [count, setCount, { loaded, error }] = useWidgetState("count", 0);
  return <>
    <button type="button" disabled={!loaded} onClick={() => setCount(n => n + 1)}>
      {data.label}: {loaded ? count : "…"}
    </button>
    {error && <p role="alert">Not saved: {error}</p>}
  </>;
}
```

## Capabilities and navigation

- `uses: ["members"]`: `useMembers()` and `PersonPicker`. Store `{ id, name }` from the canvas or `{ name, external: true }` for outsiders. Assignment grants no access.
- `uses: ["files"]`: `useFiles()` lists placed files. `useFile(id)` returns status, file and URL. `readFile(id, { as: "text" | "bytes" | "json" })` reads up to 5 MiB. `addFile()` prompts when `canAdd`. Use `Image` with alt text or `FileCard`. `Pdf` renders in declarative `ui`, not inside TSX.
- `uses: ["board"]`: `useBoard({ kinds, fields })` subscribes to board items; `useBoardSelection()` is local. `board.focus(itemId)` in a click handler pans just that viewer's camera.
- `uses: ["access"]`: `PinGate` or `useAccessSession()` for a configured portal. See `work-with-people` for access codes and protected targets.
- Declare `routes` with `{ path, title }` entries. `useRoute()` and `RouteLink` navigate within a widget. `/c/<canvas>/<node>/<path>` opens it in Focus.

## Check the rendered widget

Give the content enough room to avoid clipping and unnecessary nested scrolling. Keep controls labeled and keyboard accessible. For unavailable actions, leave the control disabled with a reason beside it. After creation or major changes inspect the direct `screenshot_canvas({ id, nodeId })` image and diagnostics for runtime failures, blocked loads and zero-height renders. Check media the screenshot can't load in a browser.

## Library reuse

`save_widget` saves source, `packages`, `routes` and usage guidance. Optional contract: `dataSchema` <= 16 KB, `cases` 1–10 named `{ name, data }` payloads <= 64 KB. `save_from_canvas` captures a live node. Reuse the latest with `{ kind: "widget", ref, data }`, or pin `refVersion`. `list_widget_versions` and `restore_widget_version` manage history.

For `dataSchema` and `messages`, `pattern` and `patternProperties` keys require `^`, simple ASCII literals or character classes, at most one final `{n}` or `{min,max}` (up to 128), and optional `$`, e.g. `^[A-Z]{3}$`. Patterns are limited to 128 characters. Use supported linear-time formats (`uri`, not `url` or `regex`). Strings and keys with patterns or formats are limited to 16,384 characters.
