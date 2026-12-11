# Visual strategies

[中文](./VISUAL_STRATEGIES_zh.md) · English

This guide covers strategy selection and handoff. See the [Core API reference](./API.md) for public types.

## Choose a strategy

The default `detach` strategy uses a page-level proxy. The application still renders the real Object.

```ts
import { runtime } from 'gugu-interaction-runtime'

runtime.registerObjectType('project-card', {
  defaultVisualMode: 'detach',
})
```

Use the default adapter for standard cards. Customize only the visual hooks you need, and treat the internal DOM of both `clone` and `detach` as private.

## Lifecycle

```text
idle → pressed → dragging → landing → revealing → idle
```

| Phase | Runtime responsibility |
| --- | --- |
| `dragging` | Move the proxy and coordinate affected layout. |
| `landing` | Resolve the real target or a `LandingRect`, handle visibility, and animate to the destination. |
| `revealing` | After the application commits, align and reveal the real node, remove the proxy, and return control to the framework. |
| `cancel` / `interrupt` | Clean up temporary resources from the current visual state and return to the real node. |

The proxy is attached to `document.documentElement` to avoid clipping by Surfaces, application shells, and groups. Card color, shadows, corners, content layout, and state classes remain application styles.

## Cross-Surface moves

Moving between `v-for` lists with `detach` can replace the original DOM node. Store expansion, playback, or similar state in application data and restore it on the new node. Runtime resolves the landing element from the current Object registration.

## Custom adapters

Extend the public default adapter to preserve the standard snapshot and lifecycle behavior. This example overrides the captured corner radius and reuses the supplied rectangle when available.

```ts
import { DefaultVisualAdapter, runtime } from 'gugu-interaction-runtime'

class CardVisualAdapter extends DefaultVisualAdapter {
  override captureVisualState(element: HTMLElement, rect?: DOMRect) {
    const snapshot = super.captureVisualState(element, rect)
    return { ...snapshot, borderRadius: '12px' }
  }
}

runtime.registerObjectType('custom-card', {
  defaultVisualMode: 'detach',
  visual: new CardVisualAdapter(runtime),
})
```

A `VisualAdapter` can resolve source and destination elements, capture a snapshot, apply visual state, and customize proxy creation, updates, landing, reveal, and disposal. Retain Runtime ownership of pointer input, Sessions, Actions, and cleanup. Avoid a second proxy or concurrent writes to animated transforms, heights, and transitions. See the [API reference](./API.md).

## Integration checklist

- Register a stable Object ID, its current Surface ID, and the `move` ability.
- Bind the real DOM through the Object registry or framework adapter.
- Apply and persist Actions in the application, including handling failed writes.
- After a cross-Surface move, register the newly mounted target before reveal.
- Let Runtime own pointer handling, proxy creation, and disposal throughout the interaction.
- Read interaction results from `runtime.onAction()`. Cancellation or interruption cleans up visuals without writing back to the Store.
