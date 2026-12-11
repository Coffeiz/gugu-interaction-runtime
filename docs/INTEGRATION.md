# Core integration guide

[中文](./INTEGRATION_zh.md) · English

For fields and signatures, see [API](./API.md) · [Vue](./integration/VUE.md) · [Visual strategies](./VISUAL_STRATEGIES.md)

## Quick start

Register the type, Object, and Surface, then subscribe to Actions. Supply the DOM elements and application Store and unsubscribe on teardown. Vue applications can use the composables.

```ts
import { runtime } from 'gugu-interaction-runtime'
// Register this policy once per Object type.
runtime.registerObjectType('project-card', {
  defaultVisualMode: 'detach',
  affordances: { selector: '[data-card-affordances]' },
})

runtime.objects.register({
  id: `project:${project.id}`,
  type: 'project-card',
  surfaceId: `column:${project.status}`,
  element: cardElement,
  abilities: ['move', 'sort'],
})

runtime.surfaces.register({
  id: `column:${status}`,
  type: 'project-column',
  layout: 'grid',
  element: columnElement,
  accepts: ['project-card'],
})

const stop = runtime.onAction(action => {
  if (action.type === 'move' || action.type === 'transfer') {
    projectStore.applyMove(action)
  }
})
```

```html
<div data-card-affordances>
  <!-- Application controls such as edit, delete, and connection handles -->
</div>
```

```ts
import { provideRuntime, useObject } from 'gugu-interaction-runtime/vue'
```

## Mounting and hit testing

Save the registration generation. Update the element when its ref changes and the Surface when the item moves. Remove only the current instance's generation on unmount. Hit testing uses registered nodes; use `runtime.setHitResolver()` for custom rules. Declare clipping and scroll boundaries on the Surface or viewport and allow overflow on group roots.

```ts
const generation = runtime.objects.register({
  id: `project:${project.id}`,
  type: 'project-card',
  surfaceId: `column:${project.status}`,
  element: null,
  abilities: ['move', 'sort'],
  visual: 'kanban',
  visualMode: 'detach',
})

runtime.objects.setElement(`project:${project.id}`, element)
runtime.objects.setSurface(`project:${project.id}`, `column:${project.status}`)
// Unregister only the generation owned by this component instance.
if (runtime.objects.get(`project:${project.id}`)?.generation === generation) {
  runtime.objects.unregister(`project:${project.id}`)
}
```

```html
<div ref="cardElement" class="my-card" :data-card="cardId" @pointerdown="...">
```

```ts
runtime.surfaces.register({
  id: `column:${status}`,
  type: 'list',
  layout: 'grid',
  element: null,
  accepts: ['project-card'],  // An empty array admits all types.
})
runtime.surfaces.setElement(`column:${status}`, columnElement)
```

```html
<div ref="columnElement" class="my-column">
```

```css
[data-layout-surface] { overflow: hidden; }
[data-layout-group] { overflow: visible; }
.group-content.is-collapsing { overflow: hidden; }
```

```html
<div class="my-card" :data-card="cardId">
```

```ts
function setCardElement(id: string, element: HTMLElement | null): void {
  runtime.objects.setElement(id, element)
}
```

```ts
const stop = runtime.onAction(action => {
  if (action.type === 'move' || action.type === 'transfer') {
    projectStore.applyMove(action)
  }
})
```

## File targets and multi-selection

Scope IDs to distinguish file views. Register an Object-backed Target for a draggable folder and a separate Target for breadcrumbs. Query a rectangle for marquee selection and synchronize selected state before dragging. Apply each `move-group` as a batch with application permission checks and rollback. Customize or disable the proxy stack per type.

```text
files:file:123
project-files:19:file:123
```

```ts
useObject({
  id: props.id,
  type: 'file-item',
  surface: browserSurfaceId,
  abilities: ['move'],
  selected: computed(() => selection.has(props.id)),
})
```

```ts
const ids = runtime.getObjectsInRect(surfaceId, {
  left, top, right, bottom,
})
```

```ts
runtime.registerObjectType('file-item', {
  defaultVisualMode: 'detach',
  // Omitting groupVisual also uses the default group visual.
  groupVisual: 'default',
})
```

```ts
runtime.registerObjectType('custom-card', {
  defaultVisualMode: 'detach',
  visual: cardVisual,
  groupVisual: customGroupVisual,
})
```

```ts
groupVisual: 'none'
```

```ts
runtime.registerObjectType('file-item', {
  defaultVisualMode: 'detach',
  groupDrag: {
    maxModifiers: 2,
    foldDuration: 300,
    modifierFadeDuration: 180,
    spread: [
      { x: 50, y: -20, rotate: 20, scale: 1 },
      { x: 90, y: -38, rotate: 34, scale: 1 },
    ],
    tight: [
      { x: 7, y: 6, rotate: 4, scale: 0.97 },
      { x: 13, y: 12, rotate: 8, scale: 0.94 },
    ],
  },
})
```

## Canvas and connections

Use `layout: 'free'` for a canvas. Supply camera scale and origin on the Surface and opt into camera behavior on the Object type. Resolve free landing in viewport coordinates. Register real list targets after the DOM patch. Runtime reads live port geometry; persist connection Actions and draw edges in the application.

```ts
import { runtime } from 'gugu-interaction-runtime'
import { createVueRuntimeAdapter } from 'gugu-interaction-runtime'

const dom = createVueRuntimeAdapter(runtime)

// Register semantic Objects, Surfaces, and Targets in the application.
const generation = runtime.objects.register({
  id: `project:${project.id}`,
  type: 'project-card',
  surfaceId: `column:${project.status}`,
  element: null,
  abilities: ['move', 'sort'],
})
runtime.surfaces.register({ id: `column:${project.status}`, type: 'project-column', layout: 'grid', element: null, accepts: ['project-card'] })

// The adapter synchronizes DOM refs and handles null values.
const bindCard = (element: HTMLElement | null) => dom.bindObject(`project:${project.id}`, element)
const bindColumn = (element: HTMLElement | null) => dom.bindSurface(`column:${project.status}`, element)
// On unmount, unregister Objects and Surfaces by generation. The adapter clears Target DOM bindings.
dom.dispose()
```

```ts
runtime.objects.register({
  id: 'mind:note-1',
  type: 'mind-canvas-object',
  surfaceId: 'mind:canvas',
  element,
  abilities: ['move'],
})
```

```ts
runtime.registerObjectType('canvas-card', {
  defaultVisualMode: 'detach',
  releaseMode: 'physical',
  resolveFreeLandingRect: ({ destination }) => destination as {
    left: number; top: number; width: number; height: number
  },
})

runtime.surfaces.register({
  id: 'canvas:main',
  type: 'canvas',
  layout: 'free',
  camera: {
    scale: () => camera.scale,
    origin: () => ({ left: camera.x, top: camera.y }),
  },
  element: canvasElement,
  accepts: ['canvas-card'],
})
```

```ts
runtime.surfaces.register({
  id: 'canvas:drawer',
  type: 'grid',
  layout: 'grid',
  element: drawerElement,
  accepts: ['canvas-card'],
})
```

## Grab alignment and motion

Center alignment is the default. Use `align: 'pointer'` to retain the click offset and apply pixel offsets with `offsetX` and `offsetY`. Configure global layout and landing motion, then override follow and release for a specific type. Canvas velocity shaping applies to free landing only.

```ts
runtime.registerObjectType('project-card', {
  defaultVisualMode: 'detach',
  grabAlign: { offsetY: 8 },
})
```

```ts
runtime.configureMotion({
  flip:    { duration: 220, easing: 'cubic-bezier(.22,1,.36,1)' },
  resize:  { duration: 220, easing: 'cubic-bezier(.22,1,.36,1)' },
  landing: { duration: 220, easing: 'cubic-bezier(.22,1,.36,1)' },
  group:   { duration: 220, easing: 'cubic-bezier(.22,1,.36,1)' },
})
```

```ts
runtime.registerObjectType('canvas-card', {
  defaultVisualMode: 'detach',
  motion: {
    profile: {
      freeLanding: {
        duration: 550,
        easing: 'cubic-bezier(.22,1,.36,1)',
        coastSeconds: 0.12,
        maxCoast: 260,
        minVelocity: 30,
        release: { velocityScale: 1, maxVelocity: 2500 },
      },
    },
  },
})
```

```ts
runtime.configureMotion({
  controller: {
    follow: { stiffness: 360, damping: 32 },
    rotation: { tilt: 5, sway: 0.25, smoothing: 0.2 },
    release: {
      velocityScale: 1,
      minVelocity: 30,
      maxVelocity: 5000,
      dampingRatio: 0.78,
    },
  },
})
```

## Collection Presence

Mark the collection and give each entry a stable key. Capture before the application mutation, then play after the DOM patch. Let Runtime coordinate position and height while application code supplies structure and styles.

```ts
runtime.configureVisual({ layoutPresence: true })
```

```html
<div data-layout-collection="recent">
  <div data-layout-role="card" data-layout-key="project-224">
    ...
  </div>
</div>
```

```ts
const snapshot = captureCollectionPresence(root, '[data-layout-role="card"]')
// Play after updating application data and patching the DOM.
playCollectionPresence(snapshot, {
  duration: 250,
  easing: 'cubic-bezier(.22,1,.36,1)',
})
```

## Proxy layout and styles

Use a compact proxy for wide cards. A page-level proxy leaves the source styling context, so supply styles explicitly where needed. CSS variables can share colors and shadows across types. Use a custom adapter for specialized visuals.

```ts
// Runtime supplies the default visual adapter.
runtime.registerObjectType('kanban', {
  defaultVisualMode: 'detach',
})
```

```ts
runtime.registerObjectType('file-item', {
  defaultVisualMode: 'detach',
  proxyLayout: {
    compact: {
      // Apply to list cards. Grid cards keep their original size.
      selector: '[data-view="list"]',
      width: 'min(320px, calc(100vw - 48px))',
      left: '50%',
      transform: 'translateX(-50%)',
      duration: 200,
      easing: 'cubic-bezier(.22,1,.36,1)',
    },
  },
})
```

```ts
runtime.registerObjectType('kanban', {
  defaultVisualMode: 'detach',
  motion: {
    enabled: true,
    profile: {
      landing: { duration: 320, easing: 'cubic-bezier(.22,1,.36,1)' },
      flip: { duration: 250, easing: 'cubic-bezier(.22,1,.36,1)' },
    },
  },
})
```

```ts
runtime.registerObjectType('file-item', {
  defaultVisualMode: 'detach',
  motion: {
    profile: {
      target: {
        motion: {
          position: { stiffness: 90, damping: 19 },
          scale: { stiffness: 90, damping: 19 },
        },
        landing: { duration: 300, easing: 'ease-out' },
        dismiss: { duration: 300, easing: 'ease-in', scale: 0.72 },
      },
    },
  },
})
```

```ts
const visual: VisualAdapter = {
  resolveSource: () => cardEl,
  createProxy: context => createProjectProxy(context),
  updateProxy: (proxy, context) => updateProjectProxy(proxy, context),
  land: (proxy, target, context) => landProjectProxy(proxy, target, context),
  reveal: (proxy, target, context) => revealProjectTarget(proxy, target, context),
  dispose: proxy => disposeProjectProxy(proxy),
  applyState: (element, state) => {
    element.classList.toggle('is-hovered', state.hovered)
    element.classList.toggle('is-dragging', state.grabbed)
    element.dataset.phase = state.phase
  },
}
```

```css
.project-card {
  border-radius: 12px;
  background: var(--project-card-bg, #fff);
  box-shadow: 0 2px 8px rgb(80 90 110 / 7%);
  transition: box-shadow 180ms ease, background-color 180ms ease;
}

.project-card.is-hovered {
  background: var(--project-card-hover-bg, #fff);
  box-shadow: 0 8px 20px rgb(80 90 110 / 18%);
}

.project-card.is-grabbed,
.project-card[data-phase='dragging'] {
  box-shadow: 0 14px 30px rgb(40 50 70 / 24%);
}

.project-card[data-phase='landing'] {
  transition: box-shadow 180ms ease;
}

.project-card[data-phase='revealing'] {
  box-shadow: 0 2px 8px rgb(80 90 110 / 7%);
}

.project-card-proxy {
  pointer-events: none;
}
```

```css
.file-card {
  --project-card-bg: #f8fbff;
  --project-card-hover-bg: #fff;
}

.canvas-card {
  --project-card-bg: #fffdf5;
  --project-card-hover-bg: #fffaf0;
}
```

```ts
runtime.registerVisualAdapter('project-card', {
  captureVisualState(element) {
    return {
      ...runtime.captureDefaultVisualState(element),
      boxShadow: '0 10px 24px rgb(80 90 110 / 20%)',
    }
  },
})
```

## Landing handoff and Vue transitions

Runtime resolves the current target, captures visual state, aligns the proxy and reveals the real node. Cross-list rendering may replace the DOM node. Keep expansion and playback state in application data. Suspend Vue geometry transitions while the container is controlled and unsubscribe on unmount.

```html
<TransitionGroup :css="!controlled">
```

```ts
const controlled = runtime.isControlled(`column:${columnId}`)
const stopOwnership = runtime.onOwnershipChange(() => {
  // Refresh the reactive controlled value.
})
```

## Nested groups and measurement cache

Mark each group root with `data-layout-group` and resizing containers with `data-layout-surface`. Subtract the direct parent's movement from child FLIP. Resize and sibling movement share a transaction. Registry changes invalidate cached measurements; invalidate explicitly after external changes such as viewport resizing, fonts or async content. Use the group-toggle entry point to coordinate DOM patching, group height and sibling FLIP.

```ts
runtime.invalidateLayoutCache()
```

```html
<section data-layout-group>
  <h3>2026</h3>
  <section data-layout-group>
    <h4>July</h4>
    <div :data-card="cardId">...</div>
  </section>
</section>
```

```html
<section data-layout-surface>
  <section data-layout-group>...</section>
</section>
```

```ts
await runGroupToggle({
  root,
  content: monthContent,
  opening,
  mutate: () => toggleGroup(monthKey),
  waitForLayout: nextTick,
  isCurrent: () => token === currentToken,
})
```

## Sessions and failed saves

Runtime receives input and emits Actions. Persist changes and recover failed writes in the application. Bind current DOM by stable ID and guard teardown against stale component instances.

```ts
runtime.configureMotion({ flip, resize, landing, group })
runtime.start({ type: 'move', objectId: card.id, input: { kind: 'pointerdown', event } })
runtime.onAction(async action => {
  await projectStore.applyAction(action)
})
```

## Integration checklist

- Check drop semantics for each layout. Sorting needs an insertion index, free landing needs viewport coordinates, and a semantic Target needs a payload the application understands.
- Bind the scroll viewport and layout element to their respective DOM nodes. Keep application FLIP and height transitions off elements controlled by Runtime.
- Verify cancellation, regrab during landing, and data recovery after a failed save. After a cross-list patch, register the new node before reveal.

## Historical implementation examples

These snippets illustrate the historical driver handoff, manual Teleport and low-level FLIP. Application integrations use the registries and public layout transactions.

```ts
import { landDragProxy } from '{path-to}/visual/Visual'

const targetRect = targetEl.getBoundingClientRect()
const targetStyle = getComputedStyle(targetEl)

// Hide the target during handoff while retaining its captured styles.
targetEl.style.visibility = 'hidden'

await landDragProxy(proxyEl, targetRect, {
  duration: 220,
  easing: 'cubic-bezier(.22,1,.36,1)',
  targetShadow: targetStyle.boxShadow,
  targetRadius: targetStyle.borderRadius,
  targetBackground: targetStyle.backgroundColor,
  targetOpacity: targetStyle.opacity,
})

// Restore the real target before disposing of the proxy.
targetEl.style.visibility = ''
destroyDragProxy(proxyEl)
```

```html
<Teleport to="body" :disabled="!isDetached(cardId)">
  <div class="my-card" :data-card="cardId" @pointerdown="onPointerDown(cardId, $event)">
    ...
  </div>
</Teleport>
```

```ts
function isDetached(cardId: string) {
  return runtime.isControlled(cardId)
}

const stopOwnership = runtime.onOwnershipChange(cardId => {
  // Refresh rendering state that depends on isDetached(cardId).
})
```

```ts
import { captureLayoutFlip, playLayoutFlip } from '{path-to}/dom/GroupLayout'

const cards = Array.from(document.querySelectorAll<HTMLElement>('[data-card]'))
const before = captureLayoutFlip(sourceElement, cards)

projectStore.applyMove(action)

requestAnimationFrame(() => {
  playLayoutFlip(before)
})
```
