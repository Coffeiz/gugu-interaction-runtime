# Runtime design

[中文](./DESIGN_zh.md) · English

See the [API reference](./API.md) for public contracts and the [integration guide](./INTEGRATION.md) for setup.

## Overview

Register Objects and Surfaces, subscribe to Actions, and provide styling or a VisualAdapter as needed. Runtime manages input, hit testing, motion, landing, reveal, cancellation, and cleanup.

```text
Vue / React
  ├─ Register Objects ─┐
  ├─ Register Surfaces ├─> Runtime ─> Session / Hit / Move / Motion / Layout
  └─ Subscribe to Actions ┘                         │
                                           └─> Application Store/API
```

## Background

Gugu-web's dragging, group folding, and drawer resizing exposed three recurring problems: competing writes to geometry, framework transitions continuing while Runtime owns an element, and handoff before the destination DOM is ready.

## Design goals

Keep interaction execution separate from application rendering and persistence. Capture layout geometry before and after a change. Relative FLIP subtracts the parent's displacement; free-layout neighbors are excluded because they do not reflow. When a Surface has distinct hit and layout nodes, use `layoutElement` and `measureLayout` to supply the animation node and natural size.

```
Application layer (Project / File / Calendar / Mind)
  Decides what to change and persist
        ↓
Vue（Components / Store / Interaction Hooks）
  Renders real DOM and application state
        ↓
Interaction Runtime
  Coordinates interactions, temporary visuals, and animation
```

```html
<div data-layout-surface data-surface-type="kanban-column">...</div>
```

### Clipping boundaries and temporary visuals

The Surface clips its real content. Expanded group roots allow visible overflow, and a collapsing content wrapper can clip temporarily. Runtime mounts proxies and landing visuals under `document.documentElement` and removes them as it reveals the real node.

### Visual adapters and handoff

Application styles own color, shadow, and corners. Runtime coordinates the shared visual state and uses the current destination snapshot during handoff, including hover styles. Keep pointer handling centralized. A compact proxy can change footprint while application Grid or Flexbox styles retain ownership of content layout. The following sketch illustrates the responsibility split; use the [visual strategies guide](./VISUAL_STRATEGIES.md) for current adapter signatures and examples.

```ts
type VisualPhase =
  | 'idle'
  | 'pressed'
  | 'dragging'
  | 'landing'
  | 'revealing'

interface VisualState {
  phase: VisualPhase
  hovered: boolean
  selected: boolean
  grabbed: boolean
}

interface VisualAdapter {
  getSourceElement?(): HTMLElement | null
  createProxy?(snapshot: VisualSnapshot): HTMLElement
  applyState?(element: HTMLElement, state: VisualState): void
  captureStyle?(element: HTMLElement): VisualSnapshot
}

interface VisualSnapshot {
  rect: DOMRect
  borderRadius: string
  boxShadow: string
  background: string
  opacity: string
  transform: string
}
```

## Core principles

### 1. Object ownership and channel leases

Channel leases coordinate geometry writes inside Runtime. Object and Surface ownership let the framework pause competing transitions, for example with `:css="!controlled"`. Components can still update content and DOM structure.

```ts
type ControlMode = 'vue' | 'runtime'
```

### 2. Ownership follows the affected layout

A Session can acquire source and destination Surfaces, affected siblings, and ancestor groups as their layout changes. The Session releases only the leases it acquired.

```ts
interface Session {
  objects: Set<ObjectId>
  surfaces: Set<SurfaceId>
  takeObject(id: ObjectId): void
  takeSurface(id: SurfaceId): void
}
```

### 3. Return control to Vue during handoff

Wait for the destination DOM, align temporary visuals and the real node, then clean up before resuming framework transitions. The following stages are design sketches rather than the current public enum. An invalid drop can cancel without a move Action; regrab starts a new Session from the current visual position. Failed business writes are recovered at the Store/API boundary. Interrupted Sessions skip the normal success path.

```
idle
  ↓ pointerdown
prepare        # Identify participants, acquire ownership, and measure geometry
  ↓ Input qualifies as a drag
active         # Follow input, hit-test, and update sibling layout
  ↓ pointerup
release        # Resolve the destination and produce an Action
  ↓
landing        # Animate to the destination
  ↓
saving         # Apply the Action through the application Store/API
  ↓
handoff        # Wait for Vue to render and complete handoff
  ↓
done → disposed
```

```ts
type SessionState =
  | 'idle' | 'prepare' | 'active' | 'release'
  | 'landing' | 'saving' | 'handoff'
  | 'done' | 'cancelled' | 'disposed'
```

### 4. Object declarations and Session lifecycle

Objects declare identity, current Surface, DOM, and capabilities. Runtime selects the appropriate behavior and coordinates the primary Object and its participants.

```ts
interface ObjectItem {
  id: string
  type: string          // 'project-card' / 'file-item' / 'mind-note' ...
  surfaceId: string
  element: HTMLElement | null
  abilities: string[]    // 'move' / 'sort' / 'resize' / 'link' ...
}
```

```ts
interface Session {
  mainObject: ObjectId
  objects: Set<ObjectId>
  surfaces: Set<SurfaceId>
}
```

### 5. Visual handoff checklist

1. Pause Vue transitions for owned Objects and skip TransitionGroup or application FLIP for owned Surfaces.
2. Allow application data and DOM updates to proceed.
3. Restore temporary geometry and visibility before releasing ownership.
4. Protect resources now owned by a newer Session from stale cleanup.
5. Suppress duplicate enter or move transitions on the handoff frame.

### 6. How Runtime orchestrates behavior

Runtime coordinates input, visual adapters, hit testing, and layout. Context is scoped to the Session. Layout measurements can be reused within a Runtime instance and invalidated after registry or external layout changes.

```ts
runtime.start({ type: 'move', objectId, input })
runtime.update(sessionId, input)
runtime.release(sessionId, input)
runtime.cancel(sessionId, reason)
runtime.interrupt(sessionId, reason)
```

```ts
interface BehaviorContext {
  session: Session
  visual?: VisualAdapter
  hit?: HitResolver | null
  emitAction?: (action: Action) => void
}
```

### 7. Layer boundaries

Core owns semantic registries, ownership, and dispatch. DOM code runs hit testing, measurement, and playback. Framework adapters bind refs and synchronize patch timing. The application owns Store updates, permissions, persistence, and rollback.

```text
interaction/
├── core/   # Framework independent: Runtime、Session、Store、Owner、Behavior、Action
├── dom/    # Browser APIs: Input、Measure、Hit、Visual、Motion、Layout
└── adapters/ # Vue and React DOM lifecycle adapters
```

## Non-goals

Runtime does not replace framework rendering or state management. Adoption can proceed one interaction at a time. New interaction types should reuse Session and ownership where appropriate.

## Documentation map

- [Archived plans](./archive/plans/README.md) explain the design history.
- [Core integration](./INTEGRATION.md) covers application registration, templates, and Action handling.
- [Visual strategies](./VISUAL_STRATEGIES.md) covers proxies and adapter customization.
