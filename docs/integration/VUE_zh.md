# Vue 接入指南

中文 · [English](./VUE.md)

Vue composable 将 DOM ref 和组件生命周期同步到 Runtime。Core 契约见 [API 参考](../API_zh.md)。

## 前置配置

所有 Vue composable 都需要从父组件或应用级 provider 获取 Runtime 实例。推荐在应用入口
注入，这样根组件及其所有子组件都可以直接使用 `useObject`、`useSurface`、`useTarget`
和 `useRuntimeAction`：

```ts
// main.ts
import { createApp } from 'vue'
import { runtime } from 'gugu-interaction-runtime'
import { runtimeInjectionKey } from 'gugu-interaction-runtime/vue'
import App from './App.vue'

createApp(App).provide(runtimeInjectionKey, runtime).mount('#app')
```

如果只需要在一棵子树中使用，也可以在父组件中调用 `provideRuntime(runtime)`，再由子组件
调用 composable：

```vue
<!-- Parent.vue -->
<script setup lang="ts">
import { runtime } from 'gugu-interaction-runtime'
import { provideRuntime } from 'gugu-interaction-runtime/vue'

provideRuntime(runtime)
</script>
```

`provide()` 对当前组件自身不可见，只对子组件可见。因此不能在同一个组件里先调用
`provideRuntime(runtime)`，再调用 `useObject()`、`useSurface()`、`useTarget()` 或
`useRuntimeAction()`；否则会抛出 `Vue Runtime provider is missing`。多 Runtime 实例
场景应显式注入对应实例，不要依赖模块单例回退。

## 注册资源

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

`surface` 继续支持 getter，以便业务状态改变时自动更新 Object 的归属。

### Surface

```ts
const { elementRef } = useSurface({
  id: `column:${status}`,
  type: 'project-column',
  accepts: ['project-card'],
  layout: 'grid',
})
```

当命中区域和实际需要做布局 FLIP 的元素不是同一个节点时，可以额外声明：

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

`elementRef` 仍是命中区域；`layoutElement` 是 Runtime 捕获和播放 Surface
FLIP 的元素；`measureLayout` 返回内容变化后的自然高度。抽屉、固定高度 viewport
等场景应使用这两个声明，不能再由业务在拖拽回调里重复驱动高度动画。Runtime 会在
布局事务中读取自然尺寸、执行 resize，并在事务结束后保留目标高度、清理其余临时样式。

浮动 Surface 可以使用 Vue 适配层的自动发现能力：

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

根节点下标注 `data-layout-role="viewport"` 的节点会作为布局节点，
`data-drawer-scroll="projects"` 会作为真实滚动视口。显式传入的
`layoutElement`、`viewport`、`measureLayout` 优先于自动发现；复杂 DOM 拓扑不应依赖
适配层猜测。`floating` 只属于 Vue 接入层，不改变 Core 的 grid/free 或 landing 语义。
提供 `open` 后，浮动 Surface 的自然高度、限高和开合动画也由 Runtime 统一管理；业务组件
不应再维护 `panelHeights`、`measurePanel`、`ResizeObserver` 或直接调用高度过渡函数。

### Target

新增与 `useSurface` 同形状的 `useTarget`，用于面包屑、文件夹等没有独立 Object
身份的语义落点：

```ts
const { elementRef } = useTarget({
  id: `breadcrumb:${folder.id}`,
  surfaceId: `file:surface:${folder.id}`,
  accepts: ['file-item', 'folder-item'],
  priority: 1,
})
```

`useTarget` 保留注册身份和 generation。`surfaceId`、`accepts`、`priority`、`resolve` 通过 `update()` 增量更新，DOM ref 通过 `setElement()` 同步。卸载时只清理本实例的 generation，拖拽中避免重新注册。

### Action 与 Transition

```ts
useRuntimeAction(action => {
  store.applyMove(action)
})

const { controlled } = useRuntimeTransition(`column:${status}`)
```

Action 订阅由适配层自动在组件卸载时解除。Transition composable 只负责把 ownership
状态映射成 Vue 可消费的响应式值，不重新实现动画。

### 布局事务与错误处理

分组开合使用 `runtime.runGroupToggle()`，浮动 Surface 的尺寸变化由
`useSurface({ floating })` 通过 observer 自动登记到同一布局事务。业务侧只提供状态
mutation 和 `nextTick` 等待 Vue 完成 patch，不直接调用 `transitionGroupHeight`、
`captureLayoutFlip`、`playLayoutFlip`，也不直接写 Surface 的 `style.height`。

Runtime 在提交阶段执行延后的布局计划。错误交给业务边界记录或展示；已经写入的数据由 Store/API 恢复。避免在 `catch` 中重播高度或 FLIP 动画。

迁移检查：

- `useSurface({ floating })` 是浮动 Surface 的唯一高度观察入口；
- `runGroupToggle()` 是分组布局的唯一业务调用入口；
- `data-layout-open` 只描述业务当前状态，CSS 可用于静态折叠态，不承担动画编排；
- 列表自身的增删/重命名 FLIP 可以保留，但不能同时驱动 Surface resize；
- 事务失败不得修改测试预期、删除用例或增加 skip。

### Node / Connection

画布卡片可以直接在 `useObject` 中声明端口，端口位置不需要业务保存屏幕坐标：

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

Runtime 提供 `getNodePorts()`、`hitNodePort()`、`beginNodeConnection()`、
`updateNodeConnection()`、`finishNodeConnection()` 和 `cancelNodeConnection()`；它们每次
从当前 DOMRect 计算端点，覆盖卡片移动、尺寸变化和相机变换后的几何变化。创建、取消、删除
通过 `connection-create`、`connection-cancel`、`connection-delete` Action 输出，Vue 侧只需
用 `useRuntimeAction()` 接收并持久化；SVG 线条仍由业务 RelationLayer 绘制。

已有关系可在初始化或数据同步时调用 `registerNodeConnection()`，关系删除时调用
`unregisterNodeConnection()`，避免只依赖当前连接会话做重复校验。

Node 仍只在 `useObject({ node })` 注册时声明。无向关系删除时使用
`useObject().disconnectFrom(targetObjectId)`（或 Core 的
`deleteNodeConnectionsBetween()`），不需要业务维护 Runtime 端点映射。

## 组件生命周期

每个使用 `useObject` 或 `useSurface` 的资源必须属于自己的 Vue 组件实例。对于父组件
模板中直接渲染的裸 `v-for` 节点，应先拆成 `FileListRow`、`FolderListRow` 等组件，
再在行组件中使用 composable。

适配层必须保证：

1. setup 阶段登记静态身份，DOM 挂载后同步 element；
2. 响应式配置变化只更新对应字段，不重复注册；
3. 每次注册保留 generation；
4. 卸载时只注销属于当前 generation 的资源；
5. Vue 旧节点的异步卸载回调不能清理同 ID 的新节点；
6. `elementRef` 为 `null` 时安全解绑，不触发错误 fallback。

## 列表组件拆分

列表视图不能在父组件的裸 `v-for` 中为每一项调用 composable。迁移时应先提取：

- `FileListRow.vue`
- `FolderListRow.vue`
- `BreadcrumbItem.vue`（如果面包屑需要独立 Target 生命周期）

这些组件只负责保留现有模板、样式和 DOM 结构，并把 Runtime 资源声明放到自己的
`setup()` 中。本次适配层工作不改变卡片视觉、拖拽手感和业务操作。

## 正式导入

```ts
import { provideRuntime, useObject, useSurface, useTarget } from 'gugu-interaction-runtime/vue'
```

Core 主入口仍保留低层 `createVueRuntimeAdapter()` 兼容入口，用于布局事务和旧接入迁移；
新 Vue 业务组件优先使用本入口的 composable，不直接依赖 `src/` 路径。
