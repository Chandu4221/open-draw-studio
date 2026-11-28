# OpenDraw Studio Roadmap

The milestone history and future directions for OpenDraw Studio.

Status legend: ✅ shipped · 🚧 in progress · ⬜ planned

## Milestones

| #   | Milestone                     | Scope summary                                                                       | Status                                                  |
| --- | ----------------------------- | ----------------------------------------------------------------------------------- | ------------------------------------------------------- |
| 1   | Workspace stabilization       | pnpm + Turbo workspace, per-package configs, CI/CD, LICENSE, rules                  | ✅ v0.1.0 (2026-10-29, commit `8aeb785`)                |
| 2   | Document model core           | Contracts, shape model, validation, commands, transactions, history                 | ✅ (2026-10-30, commit `35f0582`)                       |
| 2b  | Minimal working canvas        | Camera, selection, tools, hit-test, SVG renderer, drag/move/resize                  | ✅ (2026-10-31, commit `c3dcdb6`)                       |
| 3   | Document ops & SDK            | Serialization, input bindings, stable public API surface                            | ✅ (2026-10-31, commit `d3385d4`)                       |
| 4   | Extension system              | Shape capabilities, custom renderers, plugin registration/validation/fallback       | ✅ (2026-10-31, commit `5d22972`)                       |
| 5   | Semantic wireframing          | Semantic types, inspector schemas, hierarchy, platform/style profiles, inheritance  | ✅ (2026-11-01, commit `15aa6e5`)                       |
| 6   | Export & visual extensions    | Markdown handoff, overlays, crayon rendering, more adapters                         | ✅ (2026-11-01, commit `387d628`)                       |
| 7   | Engine externalization        | Canvas engine decoupled into standalone external npm dependency (`@open-draw/canvas`) | ✅ (2026-11-05, commit `c2d4e91`)                       |
| 8   | Edge deployment pipeline      | Cloudflare Pages deploy, private repository support, tag-gated releases             | ✅ (2026-11-10, commit `14127e6`, R-045)                |
| 9   | Spatial sorting & indexing    | Spatial auto-sorting, layer reordering, $O(1)$ child index, hit-test optimizations | ✅ (2026-11-18, commit `f424a96`)                       |
| 10  | Multi-select workbench        | Multi-select batch inspector (align, distribute, style), tree outline, context menu | ✅ (2026-11-20, commit `44b400f`, `925e856`)            |
| 11  | AI directives & root theming  | WCAG 2.1 AA prompt directives, dark mode switch, root theme palettes, style inheritance | ✅ v0.10.0 (2026-11-22, commit `e453dea`)             |
| —   | Maintenance & polish          | Media frame overlay parenting, isolated component scope export                      | ✅ v0.10.1 (2026-11-25, commit `55e8956`)               |
| 12  | Advanced transformations      | Shape rotation (handle, hit test, SVG transform) and shape skewing                  | ⬜ planned                                              |
| 13  | Responsive reflow add-on      | Experimental `@open-draw/reflow`: pure layout solver, rows/cols/order/wrap, tests   | ⬜ planned                                              |

## Recent Shipped Highlights

- **v0.10.1**: Media frame overlay parenting and isolated component scope export.
- **v0.10.0**: Hand-drawn marker and wax crayon stroke styles with instant root inheritance.
- **v0.9.10**: Landing page frontpage wireframe parity and interactive showcase.
- **v0.9.9**: Cloudflare Pages automated tag deployment (`https://open-draw.pages.dev/`), retired standalone playground.
- **v0.9.8**: Shape fill styles inspector and two-way canvas selection sync.
- **v0.9.7**: 3x3 rounded corners control and high-polish wireframe renderers.
- **v0.9.6**: Two-way shape hover focus outlines, tree guide rails, and semantic enhancements.
