---
name: organization-design
description: Use when building or restyling CanvasView canvases, widgets or deliverables in a workspace.
---

# Follow the workspace's design

Read `get_skill({ name: "design-system", workspace })` for the current workspace; omit `workspace` for home. `get_design_system` returns structured tokens. If `found: false`, use the neutral kit.

Declarative UI, 3D, PDF, Graphic and their downloads inherit the design. In Custom Widgets, use kit classes such as `bg-accent`, `text-accent-foreground`, `bg-block`, `font-sans` and `font-heading` so both themes follow changes.

Organization purpose, standing rules and workspace intake questions can apply even without custom styling. Check `get_context` or `get_guidance` for the target workspace.
