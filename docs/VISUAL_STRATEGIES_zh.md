# 视觉策略参考

中文 · [English](./VISUAL_STRATEGIES.md)

这里说明 `detach` 和落地交接。公开类型见 [API 参考](./API_zh.md)。

## 策略选择

当前稳定接入默认使用 `detach`：抓取时由 Runtime 创建页面级 proxy，真实对象继续由
业务 DOM 渲染；移动、落地、揭示和取消完成后，Runtime 再把控制权交还给业务节点。

```ts
import { runtime } from 'gugu-interaction-runtime'

runtime.registerObjectType('project-card', {
  defaultVisualMode: 'detach',
})
```

业务不应依赖 clone/detach 的内部 DOM 结构，也不应自行创建第二个 proxy。特殊卡片只需
通过 `VisualAdapter` 覆盖需要定制的视觉生命周期，其余行为继续使用默认适配器。

## 生命周期

```text
idle → pressed → dragging → landing → revealing → idle
```

| 阶段 | Runtime 职责 |
| --- | --- |
| `dragging` | 移动代理并协调受影响的布局。 |
| `landing` | 解析目标节点或 `LandingRect`，处理可见性和落地运动。 |
| `revealing` | 业务提交后对齐并揭示真实节点，清理代理，再交还框架控制权。 |
| `cancel` / `interrupt` | 从当前视觉状态清理临时资源并回到真实节点。 |

代理直接挂到 `document.documentElement`，以避开 Surface、应用壳和分组的裁剪。业务
样式仍负责颜色、阴影、圆角、内容布局和状态 class；Runtime 只负责状态时序和资源清理。

## 跨容器限制

`detach` 跨 `v-for` 列表移动时，落地前后的真实对象通常不是同一个 DOM 节点。对象的
展开状态、视频播放状态或其他节点本地状态不能依赖旧引用，应在业务数据中保存，并在
新节点挂载后恢复。Runtime 会根据 ObjectStore 中当前注册的 element 重新解析目标。

## 适配器边界

继承公开的默认适配器，可保留标准快照和生命周期。下面只覆盖快照中的圆角，并在已有矩形时复用它。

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

适配器可以提供 source/target 解析、快照、proxy 创建与更新、landing、reveal 和 dispose。
它不拥有 Session，不提交 Action，也不能绕过 Runtime 直接修改同一节点的
`transform`、`height` 或 `transition`。

## 检查清单

- Object 注册包含稳定 `id`、正确 `surfaceId` 和 `move` 能力。
- 通过 ObjectStore 或 Vue/React 适配器绑定真实 DOM。
- 业务保存 Action 结果，处理失败和回滚。
- 跨 Surface 的目标节点在 Action 后重新挂载，并在 reveal 前完成注册。
- Runtime 管理 pointer 输入、代理创建和资源清理。
- 通过 `runtime.onAction()` 读取结果。取消或中断只清理视觉状态，业务 Store 由应用管理。
