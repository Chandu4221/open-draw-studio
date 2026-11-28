# OpenDraw Studio Document Model & Metadata Contracts

This document defines the wireframe domain schema, structural invariants, and metadata namespaces used by OpenDraw Studio.

## 1. Document Structure

A document is an immutable snapshot representing a complete drawing scene:

```ts
export interface Document {
  readonly schema: {
    readonly version: number;
  };
  readonly shapes: Readonly<Record<ShapeId, Shape>>;
}
```

### Invariants

- **R-041 — Version-Only Schema; No Timestamps**: Documents store `schema.version` and zero temporal fields (`createdAt`, `updatedAt`). Recency is a save/file-layer concern, never document data.
- **R-016 — Canonical Truth**: SVG strings, canvas DOM elements, and UI state are derived projections and never persisted in document state.

## 2. Shape Record & Studio Extension Seam

Shapes are plain typed data records:

```ts
export interface Shape {
  readonly id: ShapeId;
  readonly kind: ShapeKindId;
  readonly parentId: ShapeId;
  readonly boundingBox: BoundingBox;
  readonly label?: string;
  readonly content?: string;
  readonly fill?: string | null;
  readonly stroke?: string | null;
  readonly strokeWidth?: number | null;
  readonly fillStyle?: FillStyle | null;
  readonly meta: ShapeMeta;
}
```

### Fields

- **`id`**: Branded string identifier (`ShapeId`).
- **`kind`**: From closed `SHAPE_KINDS` registry (`rect`, `ellipse`, `line`, `pen-path`, `text`, `group`).
- **`parentId`**: References parent container ID, or canvas root identifier (`isRootId(shape.parentId)`).
- **`boundingBox`**: Coordinate frame `{ x, y, width, height }` in canvas world units.
- **`label`**: Human-authored descriptive label (R-042). Display names are derived dynamically.
- **`content`**: Textual body for text shapes or path data for vector strokes.
- **`fill`, `stroke`, `strokeWidth`, `fillStyle`**: Direct visual parameters.
- **`meta.pluginData`**: Namespaced forward-compatibility data storage (R-044).

### Studio Plugin Data Namespaces

Studio stores wireframe semantics and responsive settings under namespaced plugin keys:

- **`open-draw:semantics`**: `SemanticTag { id: string, platform?: PlatformId, properties?: Record<string, string | number | boolean> }`
- **`open-draw:root-platform`**: Root target platform (`web`, `android-native`, `flutter`, `ios`).
- **`open-draw:root-role`**: Root architectural role (`screen` | `component`).
- **`open-draw:design-style`**: Target design style preset (`minimal`, `material-3`, `ios-clean`, etc.).
- **`open-draw:root-style`**: Canvas vector rendering style (`minimal`, `hand-drawn`, `crayon`).
- **`open-draw:theme`**: Color palette tokens `{ primary, background, surface, text }`.
- **`open-draw:dark-mode`**: Boolean dark mode flag for screen preview.
- **`open-draw:responsive`**: Responsive rules `{ hiddenOn?: DeviceType[], order?: Record<DeviceType, number> }`.

## 3. Tree Hierarchy & Root Resolution

- **R-026 — Root Resolution**: Platform, design style, theme, and root role are properties of root shapes (`isRootId(parentId)`) only. Nested children inherit these from their root ancestor.
- **R-024 — NONE Baseline**: Untagged shapes baseline to `NONE` and are completely valid geometry.
- **R-025 — Non-Destructive Tagging**: Switching root platforms evaluates foreign-tag conflicts dynamically as presentation warnings; child tags are never deleted or silently coerced.

## 4. Transactional Mutation Pipeline

All mutations to the document occur through typed transactions:

1. One or more typed commands (`CreateShape`, `MoveShapes`, `DeleteShape`, `SetShapePluginData`, etc.) are dispatched.
2. The transaction applies commands sequentially to produce a new immutable `Document`.
3. Validation verifies tree integrity, coordinate bounds, and plugin data envelopes (R-006, R-044).
4. History records forward and inverse operations for deterministic undo/redo.
