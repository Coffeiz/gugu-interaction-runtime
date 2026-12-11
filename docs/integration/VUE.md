# Vue integration

[中文](./VUE_zh.md) · English

Vue composables bind Runtime resources to component refs and lifecycle. See the [API reference](../API.md) for Core contracts.

## Provide a Runtime

Provide a Runtime at the application level to make it available to the root component and its descendants.

```ts
// main.ts
import { createApp } from 'vue'
import { runtime } from 'gugu-interaction-runtime'
import { runtimeInjectionKey } from 'gugu-interaction-runtime/vue'
import App from './App.vue'

createApp(App).provide(runtimeInjectionKey, runtime).mount('#app')
```

To scope the Runtime to one subtree, provide it from a parent component.

```vue
<!-- Parent.vue -->
<script setup lang="ts">
import { runtime } from 'gugu-interaction-runtime'
import { provideRuntime } from 'gugu-interaction-runtime/vue'

provideRuntime(runtime)
</script>
```

A component's `provide()` is visible to its descendants. Calling a Runtime composable in the same component needs an instance already provided higher up; otherwise it throws `Vue Runtime provider is missing`. For multiple Runtime instances, explicitly provide the intended instance.

## Register resources

### Object

```ts
const { elementRef } = useObject({
  id: `project:${project.id}`,
  type: 'project-card',
  surface: () => `column:${project.status}`,
  abilities: ['move', 'sort'],
  visualMode: 'detach',
})
```

```vue
<div ref="elementRef" class="project-card" />
```

Pass a getter as `surface` to update the Object's Surface when application state changes.

### Surface

Set `layout` explicitly.

```ts
const { elementRef } = useSurface({
  id: `column:${status}`,
  type: 'project-column',
  accepts: ['project-card'],
  layout: 'grid',
})
```

When the hit boundary and the layout animation need different elements, provide the layout element and a natural-height measurement.

```ts
const { elementRef } = useSurface({
  id: 'mind:drawer',
  type: 'mind-drawer',
  accepts: ['project-card'],
  layout: 'grid',
  layoutElement: () => viewportRef.value,
  measureLayout: () => ({ height: contentRef.value?.scrollHeight ?? 0 }),
})
```

`elementRef` is the hit boundary, `layoutElement` receives FLIP and resize, and `measureLayout` returns natural height. Runtime retains the target height after the transaction and removes other temporary styles. Let Runtime drive height changes in drawers and fixed viewports.

For floating Surfaces, the Vue adapter can discover these elements.

```ts
const { elementRef } = useSurface({
  id: 'mind:drawer',
  type: 'mind-drawer',
  accepts: ['mind-project-object'],
  layout: 'grid',
  floating: {
    open: () => expanded.value,
    scrollKey: () => panel.value,
    maxHeight: () => window.innerHeight * 0.55,
  },
})
```

Mark the layout node with `data-layout-role="viewport"` and the scroll viewport with `data-drawer-scroll="projects"`. Explicit `layoutElement`, `viewport`, and `measureLayout` take precedence. `floating` is a Vue adapter option and preserves Core grid/free and landing semantics. With `open` configured, Runtime manages natural height, maximum height, and expand/collapse animation. Keep height observers and transitions under the adapter's control.

### Target

Use `useTarget` for semantic destinations such as breadcrumbs and folders without their own Object registration.

```ts
const { elementRef } = useTarget({
  id: `breadcrumb:${folder.id}`,
  surfaceId: `file:surface:${folder.id}`,
  accepts: ['file-item', 'folder-item'],
  priority: 1,
})
```

`useTarget` preserves the registration ID and generation. It patches `surfaceId`, `accepts`, `priority`, and `resolve` through `update()` and binds refs with `setElement()`. Unmount removes only the instance's generation. Keep the registration in place while dragging.

### Actions and transitions

```ts
useRuntimeAction(action => {
  store.applyMove(action)
})

const { controlled } = useRuntimeTransition(`column:${status}`)
```

The adapter unsubscribes Action listeners on unmount. `controlled` exposes ownership as reactive Vue state for coordinating transitions.

### Layout transactions and error handling

Use `runtime.runGroupToggle()` to toggle groups. The observer behind `useSurface({ floating })` registers resize with the same layout transaction. Supply the state mutation and use `nextTick` to await Vue's DOM patch. Let Runtime own height, FLIP capture, and playback.

Runtime runs deferred layout work when the transaction commits. Log or display errors at the application boundary and recover already-written data through the Store or API. Avoid restarting height or FLIP animations in a catch handler.

Migration checklist:

- Use `useSurface({ floating })` for floating Surface height observation.
- Route group toggles through `runGroupToggle()`.
- Use `data-layout-open` to describe state. CSS can represent the static collapsed state.
- List insertion, removal, and rename FLIP can coexist when it leaves Surface resize to Runtime.
- Preserve regression coverage and expected results when a transaction fails.

### Nodes and connections

Declare canvas ports on the Object.

```ts
const card = useObject({
  id: `canvas:card:${id}`,
  type: 'canvas-card',
  surface: 'canvas:main',
  abilities: ['move', 'link'],
  node: {
    ports: [
      { id: 'left', side: 'left', position: 0.5 },
      { id: 'right', side: 'right', position: 0.5 },
    ],
  },
})
```

Use `getNodePorts()`, `hitNodePort()`, `beginNodeConnection()`, `updateNodeConnection()`, `finishNodeConnection()`, and `cancelNodeConnection()` for the connection lifecycle. Runtime derives endpoint geometry from current DOM bounds, including moves, resizes, and camera transforms. Handle `connection-create`, `connection-cancel`, and `connection-delete` through `useRuntimeAction()`. Persist edges and render SVG lines in the application.

Register existing edges with `registerNodeConnection()` on initialization or synchronization and remove registrations with `unregisterNodeConnection()` to keep duplicate detection accurate across Sessions.

Declare ports through `useObject({ node })`. Delete undirected relationships with the Object handle's `disconnectFrom(targetObjectId)` or Core's `deleteNodeConnectionsBetween()`.

## Component lifecycle

Give each Object or Surface its own Vue component instance. Extract a row component for registrations inside a list.

1. Register stable identity during setup and bind the DOM after mount.
2. Patch reactive fields in place.
3. Track the generation returned by each registration.
4. Unregister resources owned by the current generation on unmount.
5. Guard against delayed callbacks from older nodes with the same ID.
6. Safely unbind when `elementRef` becomes `null`.

## List components

Extract components for resources rendered by a parent `v-for`.

- `FileListRow.vue`
- `FolderListRow.vue`
- `BreadcrumbItem.vue` when a breadcrumb needs an independent Target lifecycle

Keep the existing structure and styles. Declare the Runtime resources in each component's `setup()`.

## Package imports

```ts
import { provideRuntime, useObject, useSurface, useTarget } from 'gugu-interaction-runtime/vue'
```

Use these composables in new Vue components. Core still exports `createVueRuntimeAdapter()` for low-level layout transactions and older integrations.
