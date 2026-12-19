---
name: organization-design
description: Use before building, changing or restyling any CanvasView canvas, declarative spec, or Custom Widget. Reads the workspace's 12-field design-system skill and applies it across UI, 3D, PDF, Graphic, deliverables, and Custom Widgets.
---

# Follow the workspace's design

A workspace Lead (or organization Admin) configures up to 12 Workspace Design fields in `/w/<workspace>/settings/design` (accent, brand colors, body/heading fonts, radius, density, light/dark brand logos, Graphic surface, PDF page/margin/header/footer defaults, 3D mood/lighting/backdrop, and standing agent rules). CanvasView writes that choice as the `design-system` skill for agents working in that workspace.

1. Read the structured visual tokens with `get_design_system({ workspace? })` (over MCP inside `execute`: `return await canvasview.get_design_system();`, or REST `GET /api/design-system`), or call `get_skill` with `{ "name": "design-system", "workspace": "<workspace>" }` for the Markdown skill guide (omit `workspace` for your home workspace).
2. **Tier 1 declarative specs (`ui`, `3d`, `pdf`, `graphic`) & deliverables (`.pdf`, `.svg`, `.png`, 3D PNG)** automatically inherit the workspace's Design tokens, embedded fonts, logos, and medium defaults.
3. **Custom Widgets — Tier 2 TSX** (`kind: "widget"`) must follow the returned `design-system` skill using kit classes (`bg-accent`, `bg-brand-1`..`6`, `bg-block`, `bg-surface`, `font-sans`, `font-heading`) rather than hardcoded colors or fonts.
4. **Organization purpose, standing guidance & clarifying questions:** Even when visual tokens remain neutral, `design-system` includes the organization's `organizationPurpose` (captured from onboarding or `/settings/design`), standing rules, and workspace rules/questions. Read them directly via `get_guidance` (also surfaced in `get_context`). Organization Admins update `purpose` and/or org-wide `guidance` with `set_organization_guidance`, and Workspace Leads update workspace rules and standing intake questions with `set_workspace_guidance`.
5. If `found: false`, carry on with the neutral kit.

Re-read `design-system` at the start of each new piece of work: workspace design updates apply immediately across declarative mediums and compliant Custom Widgets.
