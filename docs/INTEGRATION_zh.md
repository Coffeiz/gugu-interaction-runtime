# Core 接入指南

中文 · [English](./INTEGRATION.md)

字段与签名见 [API](./API_zh.md) · [Vue](./integration/VUE_zh.md) · [视觉策略](./VISUAL_STRATEGIES_zh.md)

## 快速接入

先注册对象类型、Object 和 Surface，再订阅 Action。`cardElement`、`columnElement` 来自业务 DOM，`projectStore` 由业务提供。组件卸载时取消订阅。Vue 项目可直接使用 composable。

```ts
import { runtime } from 'gugu-interaction-runtime'
// 只注册一次对象类型的视觉/行为策略，不注册某一张具体卡片。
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
  <!-- 编辑、删除、连接点等业务交互 -->
</div>
```

```ts
import { provideRuntime, useObject } from 'gugu-interaction-runtime/vue'
```

## 挂载与命中

注册返回 generation。DOM ref 变化时更新 element，跨列时更新 Surface，卸载时只注销当前实例的 generation。命中以注册节点为准；自定义命中规则可用 `runtime.setHitResolver()`。Surface 裁剪与滚动视口由业务声明，布局组根保持可见溢出。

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
// 卸载时仅注销仍属于本次组件实例的注册，避免旧实例清理新实例。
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
  accepts: ['project-card'],  // 空数组表示不限制类型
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

## 文件目标与多选

用带业务 scope 的 ID 区分文件场景。可拖文件夹可随 Object 注册 Target；面包屑单独注册。框选用矩形查询，拖动前同步 selected 状态。业务按 `move-group` 批量保存并处理权限与回滚。叠牌样式可按类型覆盖或关闭。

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
  // 未配置 groupVisual 也等价于 'default'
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

## 画布与连接

自由画布用 `layout: 'free'`。Surface 提供相机比例和原点，对象类型选择启用的相机行为。自由落点解析为视口坐标的矩形；列表目标则在 DOM 更新后绑定真实节点。端口几何由 Runtime 读取；连接 Action 由业务持久化，连线由业务渲染。

```ts
import { runtime } from 'gugu-interaction-runtime'
import { createVueRuntimeAdapter } from 'gugu-interaction-runtime'

const dom = createVueRuntimeAdapter(runtime)

// 业务仍直接注册语义对象、Surface 和 Target。
const generation = runtime.objects.register({
  id: `project:${project.id}`,
  type: 'project-card',
  surfaceId: `column:${project.status}`,
  element: null,
  abilities: ['move', 'sort'],
})
runtime.surfaces.register({ id: `column:${project.status}`, type: 'project-column', layout: 'grid', element: null, accepts: ['project-card'] })

// Vue ref 只负责同步 DOM；null 回调会被适配器安全处理。
const bindCard = (element: HTMLElement | null) => dom.bindObject(`project:${project.id}`, element)
const bindColumn = (element: HTMLElement | null) => dom.bindSurface(`column:${project.status}`, element)
// 组件卸载时：业务按 generation 注销自己的 Object/Surface，适配器清理 Target DOM 绑定。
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

## 抓取对齐与运动

默认居中；`align: 'pointer'` 保留点击偏移，`offsetX` / `offsetY` 叠加像素位移。全局 profile 控制布局和落地，对象类型可覆盖跟手与自由释放；画布速度配置只用于 free landing。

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

## 卡片进入与离场

给 Collection 和每个条目设置稳定标记。先捕获布局，再改业务数据，等 DOM patch 后播放。由 Runtime 管理位移和高度，业务只提供结构和样式。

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
// 业务完成数据更新和 DOM patch 后调用
playCollectionPresence(snapshot, {
  duration: 250,
  easing: 'cubic-bezier(.22,1,.36,1)',
})
```

## 代理布局与样式

宽卡片可用紧凑代理。页面级代理离开原容器后，应显式提供依赖的样式；用 CSS 变量复用颜色、圆角和阴影。特殊对象再自定义适配器。

```ts
// DefaultVisualAdapter 已内置，用户不需要自己创建
runtime.registerObjectType('kanban', {
  defaultVisualMode: 'detach',
})
```

```ts
runtime.registerObjectType('file-item', {
  defaultVisualMode: 'detach',
  proxyLayout: {
    compact: {
      // 只对列表形态启用；网格卡片仍保持原尺寸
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

## 落地交接与 Vue 过渡

Runtime 查找当前目标、捕获视觉状态、对齐代理并揭示真实节点。跨列表渲染可能替换 DOM；用业务数据保存展开、播放等状态。接管期间关闭同一容器的 Vue 几何过渡，并在卸载时解除订阅。

```html
<TransitionGroup :css="!controlled">
```

```ts
const controlled = runtime.isControlled(`column:${columnId}`)
const stopOwnership = runtime.onOwnershipChange(() => {
  // 更新 controlled 计算值。
})
```

## 嵌套组与测量缓存

用 `data-layout-group` 标记各层组根，用 `data-layout-surface` 标记随内容变高的容器。子节点只播放扣除父组位移后的差值；容器高度和兄弟位移在同一事务中协调。注册表变化会清缓存，窗口、字体或异步内容变化时可显式失效。用组切换入口协调 DOM patch、组高度和兄弟 FLIP。

```ts
runtime.invalidateLayoutCache()
```

```html
<section data-layout-group>
  <h3>2026</h3>
  <section data-layout-group>
    <h4>7 月</h4>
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

## Session 与保存失败

Runtime 接收输入并输出 Action。业务保存数据并处理失败恢复；用稳定 ID 绑定当前 DOM，避免旧组件清掉新注册。

```ts
runtime.configureMotion({ flip, resize, landing, group })
runtime.start({ type: 'move', objectId: card.id, input: { kind: 'pointerdown', event } })
runtime.onAction(async action => {
  await projectStore.applyAction(action)
})
```

## 接入检查

- 列表和画布分别核对落点语义。排序需要正确的索引，自由落点需要视口坐标，文件夹等语义目标需要可识别的业务数据。
- 检查滚动视口和布局节点是否分别绑定正确。避免同时用业务 FLIP 或高度动画驱动 Runtime 接管的元素。
- 验证取消、落地中重新抓取，以及保存失败后业务数据的一致性。跨列表更新后确认新节点已注册，再完成揭示。

## 历史实现样板

以下片段记录旧驱动交接、手动 Teleport 和底层 FLIP。当前业务接入使用注册表和公开布局事务。

```ts
import { landDragProxy } from '{path-to}/visual/Visual'

const targetRect = targetEl.getBoundingClientRect()
const targetStyle = getComputedStyle(targetEl)

// 目标本体在交接期间可以暂时隐藏，但快照必须保持不变。
targetEl.style.visibility = 'hidden'

await landDragProxy(proxyEl, targetRect, {
  duration: 220,
  easing: 'cubic-bezier(.22,1,.36,1)',
  targetShadow: targetStyle.boxShadow,
  targetRadius: targetStyle.borderRadius,
  targetBackground: targetStyle.backgroundColor,
  targetOpacity: targetStyle.opacity,
})

// 交接完成后再恢复本体，并销毁 proxy。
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
  // 触发框架层刷新 isDetached(cardId) 对应的渲染状态。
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
