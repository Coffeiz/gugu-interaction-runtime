# Core API reference

[中文](./API_zh.md) · English

Public interfaces, fields, and methods. See the [integration guide](./INTEGRATION.md) for workflows, the [Vue guide](./integration/VUE.md) for composables, and [visual strategies](./VISUAL_STRATEGIES.md) for the proxy lifecycle.

## 1. Core model

Runtime stores identities, DOM bindings, and geometry needed for interactions. The application owns project, file, permission, and connection data.

```text
Object     Interactive item that can be grabbed, sorted, moved, or connected
Surface    Layout region such as a list or canvas
Target     Semantic drop destination without its own Object identity
Session    Lifecycle of a drag, connection, or other interaction
Action     Interaction result consumed by the application
```

Register resources, bind DOM elements, and apply Actions to the application Store. Runtime manages hit testing, proxies, landing, layout, scrolling, and cleanup.

## 2. Imports

### Core

```ts
import { runtime, Runtime } from 'gugu-interaction-runtime'
```

Use the shared `runtime` for the application or instantiate `Runtime` for isolated tests and multiple instances. The root entry point also exports registry, Session, Action, adapter, layout, and motion types.

### Vue

```ts
import {
  provideRuntime,
  useObject,
  useSurface,
  useTarget,
  useRuntimeAction,
} from 'gugu-interaction-runtime/vue'
```

The composables bind refs, update reactive fields, and guard unmount with registration generations.

## 3. Register Objects, Surfaces, and Targets

### Object

```ts
const generation = runtime.objects.register({
  id: 'project:123',
  type: 'project-card',
  surfaceId: 'column:active',
  element: cardElement,
  abilities: ['move', 'sort'],
  selected: false,
})
```

| Field | Description |
| --- | --- |
| `id` | Globally unique application ID. Include a scope when useful. |
| `type` | Object type matched against Surface or Target acceptance rules. |
| `surfaceId` | Current Surface ID. Update it after the Object moves. |
| `element` | Real DOM element. Use `null` before mount and bind it with `setElement()`. |
| `abilities` | Interaction capabilities. Moving requires `move`. |
| `selected` | Whether the Object participates in group dragging. |
| `visual` / `visualMode` | Optional adapter and strategy override. The default strategy is `detach`. |
| `target` | Target declaration when the Object also accepts drops. |
| `node` | Canvas port declarations. |

Pass the registration generation to `unregister()` so stale unmounts cannot clear a newer Object with the same ID.

```ts
runtime.objects.unregister('project:123', generation)
```

Common methods include `get()`, `has()`, `setElement()`, `setSurface()`, `update()`, `snapshot()`, `subscribe()`, and `hasAbility()`.

### Surface

```ts
runtime.surfaces.register({
  id: 'column:active',
  type: 'project-column',
  element: columnElement,
  accepts: ['project-card'],
  layout: 'grid',
})
```

| Field | Description |
| --- | --- |
| `id` / `type` | Surface identity and semantic type. |
| `element` | DOM boundary used for hit testing. |
| `accepts` | Accepted Object types. An empty array admits all types. |
| `layout` | `grid` for list placement or `free` for continuous canvas coordinates. |
| `layoutElement` | Optional element used for FLIP and resize. |
| `measureLayout` | Optional callback for measuring natural dimensions behind a fixed shell. |
| `viewport` | Optional scroll viewport for visibility and automatic scrolling. |
| `camera` | Optional canvas scale and origin. |
| `motion` | Optional Surface resize parameters. |

Use separate layout and viewport declarations for floating or complex Surfaces. Hit testing still uses `element`. Common methods include `get()`, `has()`, `setElement()`, `update()`, `accepts()`, `snapshot()`, and `subscribe()`.

### Target

Use a Target for semantic destinations such as breadcrumbs, folders, or trash.

```ts
runtime.targets.register({
  id: 'folder:456',
  surfaceId: 'files:root',
  element: folderElement,
  accepts: ['file-item'],
  priority: 10,
  resolve: () => ({ folderId: 456 }),
})
```

The application receives the `resolve()` payload with the Action's target semantics. Common methods include `get()`, `setElement()`, `update()`, `findForSurface()`, `unregister()`, `snapshot()`, and `subscribe()`.

## 4. Visual and motion strategies

### Object types

Declare per-type behavior with `registerObjectType(type, registration)`.

```ts
runtime.registerObjectType('project-card', {
  defaultVisualMode: 'detach',
  motion: { enabled: true },
  affordances: { selector: '[data-card-affordances]' },
  releaseMode: 'physical',
  grabAlign: { align: 'pointer' },
})
```

Options include `visual`, `groupVisual`, `motion`, `releaseMode`, `grabAlign`, `proxyLayout`, `proxyZIndex`, `landingProxyZIndex`, `pointerInput`, `resolveMoveHit`, `resolveMoveTarget`, `resolveMoveLandingTarget`, `resolveFreeLandingRect`, `preserveMoveTarget`, and `camera`.

### VisualAdapter

The default adapter reads computed styles and handles DOM handoff. A custom adapter can implement these optional hooks.

```ts
interface VisualAdapter {
  resolveSource?(objectId: string): HTMLElement | null
  resolveTarget?(objectId: string, destination: unknown): HTMLElement | null
  captureVisualState?(element: HTMLElement, rect?: DOMRect): VisualSnapshot
  applyState?(element: HTMLElement, state: VisualState): void
  createProxy?(context: VisualLifecycleContext): VisualProxy
  updateProxy?(proxy: VisualProxy, context: VisualLifecycleContext): void
  land?(proxy: VisualProxy, target: HTMLElement | LandingRect, context: VisualLifecycleContext): void | Promise<unknown>
  reveal?(proxy: VisualProxy, target: HTMLElement, context: VisualLifecycleContext): void | Promise<void>
  dispose?(proxy: VisualProxy, context: VisualLifecycleContext): void
}
```

Application styles determine colors, shadows, corners, and content. Runtime coordinates handoff and mounts proxies under `document.documentElement`.

Use `configureMotion()` for `flip`, `resize`, `landing`, `group`, `controller`, and `freeLanding`. Override defaults per type with `motion.profile`. Physical release inherits velocity; `freeLanding.release` can scale or cap it for free-layout landing. Grab alignment defaults to center and supports pointer alignment and pixel offsets.

- Opt into `Surface.camera` through the Object type's `camera` option. Return free landing rectangles in viewport coordinates.
- `affordances.selector` accepts one or more selectors. Matching nodes are hidden during dragging, landing, and revealing and restored when idle.
- Free landing defaults to position stiffness 240, damping 30, and rotation decay 5. Duration and easing control the visual finish.
- Use `getObjectsInRect(surfaceId, rect)` to find registered Objects for marquee selection.

## 5. Start interactions and listen for results

Use `orchestrateMoveSession()` or `bindPointerSessionInput()` to wire pointer input. Lower-level integrations can manage a Session directly.

```ts
const handle = runtime.start({
  type: 'move',
  objectId: 'project:123',
  input: { kind: 'pointerdown', x: 0, y: 0 },
})

runtime.update(handle.id, input)
runtime.cancel(handle.id, 'cancelled')
handle.dispose()
```

Listen for semantic Actions and apply them in the application.

```ts
const stop = runtime.onAction(action => {
  switch (action.type) {
    case 'move':
    case 'move-group':
    case 'transfer':
    case 'sort':
      store.applyInteraction(action)
      break
  }
})
```

Call the returned `stop()` on teardown. Use `runtime.subscribe()` to observe registry and visual state.

## 6. Action types

| Type | Purpose |
| --- | --- |
| `move` | Move one Object. May include `toIndex`, `point`, and release velocity. |
| `move-group` | Move selected Objects. Includes `primaryObjectId` and `objectIds`. |
| `transfer` | Transfer between Surfaces without an insertion index. |
| `sort` | Reorder within a Surface. |
| `resize` | Resize an Object or layout region. |
| `link` | Report a legacy Object link. |
| `connection-create` | Create a connection between Node ports. |
| `connection-delete` | Remove a registered connection. |
| `connection-cancel` | Cancel a connection in progress. |

Actions include `objectId` and `timestamp`. Connection Actions identify the source and target Objects and ports. The application handles persistence, permissions, and recovery after failure.

## 7. Layout and floating Surfaces

Use a `runtime.layout` transaction or the higher-level `captureLayout()`, `scheduleLayout()`, and `runGroupToggle()` entry points. Group changes to one layout root in one transaction to coordinate resize, group toggles, and move FLIP.

Declare stable `data-layout-surface`, `data-layout-group`, and `data-layout-collection` markers. For a floating Vue Surface, `useSurface({ floating: true })` can discover the layout element and scroll viewport and report natural dimensions. Explicit options take precedence. See the [Vue guide](./integration/VUE.md) and [archived plans index](./archive/plans/README.md).

## 8. Vue and React adapters

Use the Vue composables for generation-aware cleanup. React and framework-free integrations can bind existing registrations through the DOM adapter.

```ts
const dom = createReactRuntimeAdapter(runtime)
dom.bindObject('project:123', element)
dom.bindSurface('column:active', columnElement)
```

`createVueRuntimeAdapter()` and `createReactRuntimeAdapter()` manage DOM refs, Target bindings, and layout mutations. Use `runLayoutMutation()` to capture before a change and schedule FLIP after the framework patches the DOM.

## 9. Integration boundaries

- Import from the package root or a subpath declared in `package.json`.
- Use the Surface and Target registries. The former `runtime.registerSurface()` and `runtime.registerTarget()` shortcuts were removed.
- Give Runtime exclusive control of the geometry it animates. Pause overlapping Vue transitions, application FLIP, or height animations during ownership.
- Keep the Store, file tree, permissions, and backend calls in the application.
- Keep proxy DOM outside application lists and let Runtime manage pointer input and cleanup.
