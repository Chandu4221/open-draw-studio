# OpenDraw Project Rules

Binding rules for OpenDraw Studio contributors and AI agents. Every contributor must follow these rules.

- Rules are **numbered** (`R-###`).
- Core architectural specifications and contracts are documented in `docs/architecture/` and `docs/contracts/`.
- **Drift protocol:** any noticed drift from these rules is (1) flagged immediately, (2) reproduced by a RED failing test committed **first**, (3) fixed second. Never "fix quietly."
- **Review gate:** every PR description must name the rule(s) it implements (e.g. "implements R-008").

---

## Licensing & Product

- **R-001 — Licensing purity.** The core is MIT. No dependency, asset, or font may require attribution or carry viral licensing. This is a founding product constraint, not a legal formality.
- **R-002 — Zero runtime dependencies by default.** `dependencies: {}` in `packages/*` unless a micro-dependency (<2KB, clean license, explicit sign-off) is explicitly approved.
- **R-003 — Bundled assets only.** No runtime fetches to third-party CDNs (fonts, icons, maps). Material Symbols (Apache-2.0) is bundled/self-hosted. Passes R-001; still never from Google's CDN.
- **R-004 — One product, dependencies as black boxes.** This repository delivers OpenDraw Studio (`apps/studio`) and its workspace domain packages (`profiles`, `semantics`, `export-markdown`, `ui`). External dependencies—including the vector canvas engine `@open-draw/canvas` installed via npm—are strictly treated as external black boxes. Studio documentation describes only Studio capabilities and integration contracts, never dependency internals.

## Code Doctrine

- **R-005 — No string literals in internals.** Every stringly concept (semantic types, platform ids, device types, actions, commands, states, event names) has ONE canonical `as const` registry from which a TS type is derived (`keyof typeof`). Internals carry zero string literals — typed ids (including branded ids like `ShapeId`), no `===` against quoted strings. A typo is a compile error, never a runtime bug.
- **R-006 — Boundaries validate loudly.** At serialization boundaries (document load, plugin data, profile input), validate and convert to typed values immediately. Unknown data = typed error thrown, never silent fallback, coercion, or guessing.
- **R-007 — No `enum`.** Use `as const` objects — one artifact that is both runtime registry and type source.
- **R-008 — Functional core, imperative shell.** Behavior = small, independent, pure functions over plain typed data. Side effects (DOM, events, timers, storage) live only in thin imperative shells. Shared context is passed explicitly as a parameter — no globals or singleton reach-ins.
- **R-009 — State machines are pure tables.** `(state, event) → state` transition tables + adapters. No scattered booleans, no implicit mode flags.
- **R-010 — Anti-god-object.** Cohesion by module: all functions for a concept live in one home; module internals are not exported. No source file over ~300 lines. Guard against the opposite failure — over-fragmentation ("functional soup") — the same way.
- **R-011 — Named actions only.** Input bindings map events to named actions from a registry; they never implement behavior. Actions live in the interaction system.

## Naming & Structure

- **R-012 — Uniform registry layout.** For closed registries (actions, commands, shape types, states): one item = one folder = one `index.ts`, always — no file/folder mixing by weight. Registry index exports `export const X = { ... } as const`. Structure is uniform; contents carry the weight.
- **R-013 — Registry shorthand keys.** `{ move, resize }`, never `{ move: move }` — a mismatch must be unwritable.
- **R-014 — Naming conventions** (lint-enforced): packages `@open-draw/<kebab-case>`; files/dirs `kebab-case`; types `PascalCase` nouns; commands `PascalCase` verb-object (`CreateShape`); functions/variables `camelCase`; const registries `SCREAMING_SNAKE`; enum-like const-object members `camelCase`; serialized keys `kebab-case`, frozen once. Every exported name's kind must be guessable from casing alone; every string findable by Ctrl+click, never by grep.
- **R-015 — Tests named by behavior.** `describe` = subject, `it` = behavior in plain language.
- **R-039 — Explicit over short.** A name states exactly what it is — no abbreviation a future developer or AI agent must decode. The geometry frame is `BoundingBox` as both type and field (`shape.boundingBox`); the device form-factor registry is `DeviceType`. "Read it and get it." Renaming toward explicitness is doctrine, not churn.

## Architecture

- **R-016 — Document is the single source of truth.** The document model is canonical; SVG is a rendering result. Canvas never caches its own copy of truth; mutations go through typed commands only. Test for placement: "does this survive save + reload?" — yes → document; no → transient canvas state.
- **R-017 — Camera is a transform, never geometry.** Pan/zoom never rewrites shape coordinates.
- **R-018 — Commit-boundary events only.** One gesture = one committed transaction = one change event with the batch. Subscribers observe and react; they are never commanded to update. Transient interaction state (drag previews, hover) is NOT reactive — imperative shell, directly.
- **R-019 — Named events from the registry.** A small typed event set (`documentChanged`, `selectionChanged`, `historyChanged`). No signal graphs, no auto-tracking reactivity engines. Fine-grained reactivity lives only inside Studio's React UI, via a thin event→state adapter.
- **R-020 — Package boundaries are enforced mechanically.** Dependency-cruiser validates workspace boundaries in CI: packages in `packages/` cannot import `apps/`; `@open-draw/ui` does not depend on workspace packages; only `apps/` imports `ui`; cross-package imports use package entrypoints. A boundary that is not lint-enforced is not a boundary.
- **R-021 — Render styles never alter geometry or semantics.** Regular, crayon, and hand-drawn are rendering extensions of the same shape identity. Deterministic, seeded variation. Defined fallback to the standard renderer.
- **R-022 — Clean-room references.** Pattern-level study of tldraw/excalidraw/Figma is allowed and encouraged. Copying code from them is forbidden — incompatible licensing poisons the founding differentiator.
- **R-041 — Version-only schema; no timestamps, ever.** Serialized documents carry `schema: { version }` and nothing time-related — no `createdAt`, no `updatedAt`, anywhere in drawing data. Recency is a save/file-layer concern, never document data. Rationale: timestamps serve sync-conflict/recency/audit roles this engine does not need, and cost undo churn, injected clocks, fixture stability, and diff noise.
- **R-042 — Labels describe for humans; ids identify for machines.** Neither does the other's job. `label` is the only human-authored stored field; display names are DERIVED (label → semantic display name → `SHAPE_KIND_LABELS` fallback) and never stored.
- **R-044 — Opaque plugin data forward compatibility namespace.** `meta.pluginData` is an opaque forward-compatibility namespace; R-006 applies to the envelope (`PluginId` format and JSON-serializability check at serialize time — a non-serializable value is a typed throw), never to contents. Document serialization and parsing preserve unknown `PluginId` entries byte-stably without interpreting or dropping them.

## Semantics & Platforms

- **R-023 — Platform-coupled semantics.** Each platform profile (WEB, ANDROID_NATIVE/Material3, FLUTTER, IOS) is a data module carrying its own semantic vocabulary, root semantic (PAGE / SCREEN), and device types. The canvas core ships no universal tag list. Adding a platform = data, not code.
- **R-024 — NONE is the untagged default.** A shape with no semantic tag is complete and valid (intrinsic geometry tag only, rectangle→rectangle). NONE is not a fallback; it is the baseline.
- **R-025 — Foreign tags are flagged, never deleted.** When a root's platform changes, tags from another platform remain stored, marked CONFLICTED, and surfaced as warnings (inspector + export). Only a deliberate user action retags or clears to NONE. Silent conversion = silent data loss = forbidden.
- **R-026 — Root resolution.** Platform, design style, theme, and root role are properties of ROOT shapes (immediate children of the canvas) only. Nested children inherit by tree position and never store these. Validation rejects platform/style meta on non-roots. Multiple roots with different platforms may coexist in one document.
- **R-027 — Child responsive vocabulary is exactly two controls:** ORDER (flex order) and VISIBILITY (per device type). Nothing else. No per-child widths, no per-class geometry, no media queries, no free-text breakpoints.
- **R-028 — [Superseded by R-040] Device form-factors.** See R-040 for canonical `DeviceType` vocabulary.
- **R-029 — Shapes hidden at the active device type render as ghosts** (dashed/dimmed, click-to-reenable). Presentation only; the document stores only the visibility boolean.
- **R-030 — Pure solver is spec truth.** Responsive reflow is a pure `derive(scene, deviceType)` function. The browser is a visualizer; browser measurements never feed the export. Active device type is transient view state, not persisted.
- **R-031 — Overlays cannot detach.** Chips, handles, and any overlay ride the shape's group (transform-invariant by construction), counter-scale under zoom, and are presentation state only — never stored in the document.
- **R-040 — Device form-factors are DeviceTypes** (supersedes R-028). The registry is `DEVICE_TYPES` / `DeviceType` / `DEVICE_TYPE_BY_VALUE` in `device-types.ts`. The keys (`mobile`, `tablet`, `laptop`, `desktop`, `largeScreen`) and serialized values (kebab-case) are the truth in code.

## Workflow & CI/CD

- **R-032 — Branch naming:** `<type>/<kebab-case-summary>` with conventional-commit types: `feat`, `fix`, `docs`, `refactor`, `test`, `build`, `chore` (`perf` reserved; `ci` folds into `build`). One branch = one concern. Short-lived; deleted after merge.
- **R-033 — Commit/PR titles use the same type vocabulary.** When in doubt, the smaller-scope type wins — the changelog must not over-promise.
- **R-034 — main is always green.** No merge without green CI. No direct pushes to main. No releases from non-main commits; the release workflow verifies the tag commit is on main.
- **R-035 — Tiered pipeline.** Tier 1 (PR): format/lint/typecheck/unit, fast. Tier 2 (main): full gate incl. build + E2E, once per merge. Tier 3 (tag): cached build + deploy only.
- **R-036 — [Superseded by R-045] Tag release hosting.** See R-045 for Cloudflare Pages production deployment.
- **R-037 — Squash-merge PRs** so conventional-commit titles feed the tag changelog automatically.
- **R-038 — No invention.** Unresolved questions are escalated for decision, never invented into code. Spike, don't assume. If an implementation detail isn't covered by a rule or decision, it's a discussion, not a judgment call.
- **R-043 — Agent delegation protocol.** Work may be offloaded to an AI agent only when the ruling it implements already exists (rule or contract); decisions are never delegated. Every deliverable must include: (1) decision inventory, (2) quoted rules, (3) verification commands executed and verified.
- **R-045 — Consolidated single-app architecture & Cloudflare Pages deployment** (supersedes R-036). The repository maintains a single unified application (`apps/studio`). In development (`pnpm dev`), Studio functions as the local development environment. Production releases are built from `apps/studio` with `--base=/` and deployed to Cloudflare Pages (`https://open-draw.pages.dev/`) on verified git tags on `main` (`v*.*.*`, R-034). GitHub Pages and standalone playground are retired.

---

## Changelog

- **2026-10-29** — Initial ruleset seeded (R-001…R-038) from founding design sessions.
- **2026-10-31** — Appended R-039…R-043: naming explicitness (R-039), DeviceType vocabulary (R-040 supersedes R-028), version-only schema / no timestamps (R-041), derived display names (R-042), agent delegation protocol (R-043), opaque plugin data (R-044).
- **2026-11-10** — Appended R-045: codified single-app consolidation of Studio into `apps/studio`, retirement of playground, and migration to Cloudflare Pages.
- **2026-11-28** — Consolidated active rules to align strictly with current Studio v0.10+ architecture, updating R-020 package boundaries to reflect npm `@open-draw/canvas` and workspace layout.
