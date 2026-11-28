# OpenDraw Studio

An AI-native semantic wireframing and design workbench deployed live at [https://open-draw.pages.dev/](https://open-draw.pages.dev/).

> **Status:** Alpha. APIs and document schemas are in active development and subject to change.

## Features

- **Semantic Wireframing:** Platform profiles (Web, Android Native, Flutter, iOS) with dynamic semantic tags, device visibility filters, and visual chip overlays.
- **Structured Markdown Export:** Hierarchical document export generating Markdown specifications and deterministic 80-column ASCII spatial sketches for AI-assisted implementation.
- **Presentation Styles:** Instant wireframe styles (minimal clean lines, hand-drawn marker, and wax crayon) with deterministic root-level inheritance.
- **Pure Document Projections:** Machine-readable JSON parity export joined with universal Chip IDs (`#s-xxxx`) for complete AI prompt and codegen alignment.

## Workspace Layout

- **`packages/profiles` (`@open-draw/profiles`)**: Platform definitions (Web, Android Native, Flutter, iOS) and visual style presets.
- **`packages/semantics` (`@open-draw/semantics`)**: Semantic wireframing resolution, conflict computation, and hierarchical tree walk.
- **`packages/export-markdown` (`@open-draw/export-markdown`)**: AI prompt directives, parent-relative Markdown, ASCII sketches, and JSON export.
- **`packages/ui` (`@open-draw/ui`)**: Shared design tokens, buttons, badges, segmented controls, cards, and toast notification host.
- **`apps/studio`**: Semantic wireframing and design studio web application deployed to Cloudflare Pages.

## Documentation

- **[Architecture Overview](docs/architecture/overview.md)**: Package hierarchy, responsibilities, and deployment architecture.
- **[Document Model Contract](docs/contracts/document-model.md)**: Canonical document model, invariants, and Studio plugin data namespaces.
- **[Project Rules](docs/rules/RULES.md)**: Numbered project rules (`R-001`…`R-045`), code doctrine, and conventions.
- **[Roadmap](docs/roadmap.md)**: Milestone status and future development.

## Getting Started

### Prerequisites

- Node.js >= 22
- pnpm >= 11

### Installation

```bash
pnpm install
```

### Running Locally

To launch the development server for the Studio app:

```bash
pnpm dev
```

- Studio: `http://localhost:5173` (or next available port)

### Verification

To run formatting checks, linters, dependency cruise, naming checks, typechecking, tests, and builds:

```bash
pnpm check
```

## Current Limitations

- **Hierarchical Containers Only (No Arbitrary Grouping):** Composition is managed through semantic containers (Pages and Sections); freeform shape grouping (`group` shape) is not implemented.
- **Single-Line Plain Text:** Text shapes support plain UTF-8 text editing; rich-text styling (bold, italics, lists) and arbitrary rotation are declared non-goals.

## License

MIT License. Copyright (c) 2026 Chandra Shekhar. See [LICENSE](LICENSE) for details.
