---
name: organization-design
description: Use before building, changing or restyling any CanvasView canvas, declarative spec, or component. Reads the organization's 12-field design-system skill and applies it across UI, 3D, PDF, Graphic, deliverables, and TSX.
---

# Follow the organization's design

An Admin configures up to 12 Organization Design fields in `/settings/design` (accent, brand colors, body/heading fonts, radius, density, light/dark brand logos, Graphic surface, PDF page/margin/header/footer defaults, 3D mood/lighting/backdrop, and standing guidance). CanvasView writes that choice as the `design-system` skill for your organization's agents.

1. Call `get_skill` with `{ "name": "design-system" }` (over MCP inside `execute`: `return await canvasview.get_skill({ name: "design-system" });`).
2. **Tier 1 declarative specs (`ui`, `3d`, `pdf`, `graphic`) & deliverables (`.pdf`, `.svg`, `.png`, 3D PNG)** automatically inherit Organization Design tokens, embedded fonts, logos, and medium defaults.
3. **Tier 2 TSX components** (`kind: "component"`) must follow the returned `design-system` skill using kit classes (`bg-accent`, `bg-brand-1`..`6`, `bg-block`, `bg-surface`, `font-sans`, `font-heading`) rather than hardcoded colors or fonts.
4. If `found: false`, carry on with the neutral kit.

Re-read `design-system` at the start of each new piece of work: Admin updates apply immediately across declarative mediums and compliant TSX components.
