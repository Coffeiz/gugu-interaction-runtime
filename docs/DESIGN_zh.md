# Runtime 设计

中文 · [English](./DESIGN.md)

当前接口见 [API 参考](./API_zh.md)，接入步骤见 [Core 接入指南](./INTEGRATION_zh.md)。

## 概览

应用注册 Object 和 Surface、订阅 Action，并按需提供样式或适配器。Runtime 负责输入、命中、跟手、落地、揭示、取消和清理。

```text
Vue / React
  ├─ Object 注册 ─┐
  ├─ Surface 注册 ├─> Runtime ─> Session / Hit / Move / Motion / Layout
  └─ Action 订阅 ┘                         │
                                           └─> 业务 Store/API
```

## 背景

Gugu-web 的拖拽、组折叠和抽屉联动暴露了三个问题：多个动画同时写几何属性，Runtime 接管后 Vue 过渡仍在运行，以及目标 DOM 尚未就绪就恢复控制权。

## 设计目标

将交互执行与应用渲染、数据保存分开。布局变化前后捕获几何；Relative FLIP 扣除父组位移，自由画布的相邻对象无需列表 FLIP。命中节点与动画节点不同时，用 `layoutElement` 指定动画节点，用 `measureLayout` 提供自然尺寸。

```
业务层（Project / File / Calendar / Mind）
  决定发生什么，保存什么
        ↓
Vue（Components / Store / Interaction Hooks）
  创建真实 DOM，展示业务状态
        ↓
Interaction Runtime
  负责交互过程、临时视觉对象和动画
```

```html
<div data-layout-surface data-surface-type="kanban-column">...</div>
```

### 裁剪边界与临时视觉层

Surface 裁剪真实内容，展开的组根保持 `overflow: visible`，折叠中的内容包装层可暂时裁剪。代理和落地视觉层挂在 `document.documentElement` 下，揭示本体时一并清理。

### 视觉适配器与状态交接

业务负责颜色、阴影、圆角和内容布局。Runtime 维护代理与本体共享的视觉状态，并在交接时读取目标快照，包括当时的 hover 样式。紧凑代理使用 `proxyLayout.compact`，内容仍由业务 Grid/Flex 布局。下方是职责示意，当前签名和样板见[视觉策略](./VISUAL_STRATEGIES_zh.md)。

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

## 核心原则

### 1. 对象级控制权与 channel 所有权

channel 协调 Runtime 内部的属性写入。对象和 Surface 所有权让框架在接管期间暂停竞争的过渡，例如 `:css="!controlled"`。业务仍可更新内容和 DOM。

```ts
type ControlMode = 'vue' | 'runtime'
```

### 2. 按布局影响范围接管

Session 按影响范围获取源与目标 Surface、兄弟节点和祖先组的控制权。结束时只释放本次取得的 Lease。

```ts
interface Session {
  objects: Set<ObjectId>
  surfaces: Set<SurfaceId>
  takeObject(id: ObjectId): void
  takeSurface(id: SurfaceId): void
}
```

### 3. 在 handoff 阶段交还 Vue 控制权

等目标 DOM 就绪，对齐代理与本体，清理临时样式后再恢复 Vue 过渡。无效落点可取消而不发出移动 Action；regrab 从当前视觉位置开启新 Session。业务保存失败由 Store/API 恢复。被中断的 Session 跳过正常完成阶段。下方是阶段示意，公开状态以 API 为准。

```
idle
  ↓ pointerdown
prepare        # 注册参与者、申请 Owner、读取初始几何——还没决定要不要真的动
  ↓ 判定为一次真实拖动（而不是误触/单击）
active         # proxy/本体跟手、hit test、兄弟对象让位
  ↓ pointerup
release        # 确定空间结果，生成业务 Action（还没提交）
  ↓
landing        # 飞向目标位置
  ↓
saving         # 提交 Action 到 Store/API——可能异步、可能失败
  ↓
handoff        # 等 Vue 生成最终 DOM，完成视觉交接
  ↓
done → disposed
```

```ts
type SessionState =
  | 'idle' | 'prepare' | 'active' | 'release'
  | 'landing' | 'saving' | 'handoff'
  | 'done' | 'cancelled' | 'disposed'
```

### 4. 对象声明与 Session 生命周期

对象声明身份、Surface、DOM 和能力。Runtime 按交互类型选择行为，协调主对象与其他参与者。

```ts
interface ObjectItem {
  id: string
  type: string          // 'project-card' / 'file-item' / 'mind-note' ...
  surfaceId: string      // 当前所在的 Surface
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

### 5. 视觉交接检查项

1. 接管 Object 后暂停其 Vue 过渡；接管 Surface 后暂停 TransitionGroup 和业务 FLIP。
2. 允许业务数据和 DOM 更新。
3. 清理临时几何与可见性样式后再交还控制权。
4. 旧 Session 的清理不得影响新 Session 持有的资源。
5. 交接帧避免重复播放 enter 或 move。

### 6. Runtime 如何编排行为

Runtime 协调输入、视觉适配、命中和布局。上下文按 Session 注入；布局测量在实例内复用，注册表或外部布局变化时可失效重测。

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

### 7. 分层边界

Core 管理语义注册、所有权和 Action。DOM 层处理命中、测量和视觉播放。框架适配层同步 ref 与 DOM 更新时机。业务负责 Store、权限、保存和回滚。

```text
interaction/
├── core/   # 框架无关：Runtime、Session、Store、Owner、Behavior、Action
├── dom/    # 浏览器相关：Input、Measure、Hit、Visual、Motion、Layout
└── adapters/ # Vue/React DOM 生命周期适配器，不承载业务语义
```

## 非目标

Runtime 不替代框架渲染或状态管理。业务可逐项迁移交互；后续交互类型按需复用 Session 与所有权机制。

## 文档分工

- [实施计划归档](./archive/plans/README_zh.md)记录设计演进。
- [Core 接入指南](./INTEGRATION_zh.md)说明注册、模板和 Action 处理。
- [视觉策略](./VISUAL_STRATEGIES_zh.md)说明代理与适配器定制。
