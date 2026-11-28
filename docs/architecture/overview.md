# OpenDraw Studio Architecture Overview

This document describes the architectural principles, package boundaries, and data flow of OpenDraw Studio.

## 1. Core Principles

- **R-004 — One Product, Dependencies as Black Boxes**: This repository delivers OpenDraw Studio (`apps/studio`) and its workspace domain packages (`profiles`, `semantics`, `export-markdown`, `ui`). External dependencies—including the vector engine `@open-draw/canvas` installed via npm—are strictly treated as external black boxes. Studio documentation describes only Studio capabilities and integration contracts, never dependency internals.
- **R-008 — Functional Core, Imperative Shell**: Semantic resolution, conflict computation, layout calculations, and export formatting are pure functions over immutable data. Side effects (DOM listeners, localStorage draft persistence, rendering) live in thin imperative shells.
- **R-016 — Document is Single Source of Truth**: The document model is canonical; SVG markup is a derived rendering projection. Studio mutates documents exclusively through typed commands.
- **R-020 — Mechanically Enforced Package Boundaries**: Dependency rules are verified by dependency-cruiser and ESLint in CI.
- **R-045 — Consolidated Single-App Architecture**: Studio (`apps/studio`) serves as both the local developer environment and production application, deployed to Cloudflare Pages on verified git tags.

## 2. Package Dependency Hierarchy

```
@open-draw/profiles (platform definitions: Web, Android, Flutter, iOS; styles)
       │
@open-draw/semantics (semantic resolution, conflicts, display names, tree walk)
       │
@open-draw/export-markdown (AI directives, Markdown tree, ASCII sketch, JSON parity)
       │
@open-draw/ui (shared design tokens, components, icons, toast provider)
       │
apps/studio (wireframing studio workbench, Vite, React 19, Allotment)
```

External dependencies (such as `@open-draw/canvas`, `react`, and `allotment`) are imported via npm and treated as black boxes.

## 3. Package Responsibilities

| Package                          | Purpose                                                                                                                                       | Permitted In-Repo Dependencies                                            |
| :------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------ |
| **`@open-draw/profiles`**        | Target platform vocabularies (`web`, `android-native`, `flutter`, `ios`), device types, and visual style presets                              | None (pure domain data)                                                   |
| **`@open-draw/semantics`**       | Wireframe semantic tag resolution, foreign-tag conflict computation, display name derivation, and hierarchical tree walk (`walkSemanticTree`) | `@open-draw/profiles`                                                     |
| **`@open-draw/export-markdown`** | Structured AI-directed Markdown export, 80-column deterministic ASCII sketch layout, and machine-readable JSON parity export (`exportJson`)   | `@open-draw/semantics`                                                    |
| **`@open-draw/ui`**              | Reusable UI design tokens, components (buttons, badges, segmented controls, cards, property rows), icons, and toast notification host         | External React only; no workspace packages                                |
| **`apps/studio`**                | Semantic wireframing application mounting the vector canvas with custom renderers, inspector panels, tree outline, and export modals          | All workspace packages (`profiles`, `semantics`, `export-markdown`, `ui`) |

## 4. Production Deployment

- **Edge Deployment**: OpenDraw Studio is built from `apps/studio` with `--base=/` and deployed directly to Cloudflare Pages (`https://open-draw.pages.dev/`) on verified git tags on `main` (`v*.*.*`, R-034, R-045).
- **Workspace Privacy**: All workspace packages (`profiles`, `semantics`, `export-markdown`, `ui`) remain private in this repository to power OpenDraw Studio.
