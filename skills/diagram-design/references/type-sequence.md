# 时序图

**最适合：** 请求/响应流程、协议交互、多参与者随时间推移的交互、API 调用追踪、事件复盘、带分支的认证/令牌刷新路径。

## 布局约定
- 参与者以方框形式排列在顶部水平一行。
- **生命线**：从每个参与者向下延伸到底部的虚线垂直线。
- 消息：生命线之间的水平箭头；时间自上而下流动。
- **激活条**：生命线上的窄矩形（`w=8`，柔和填充，0.8 细线描边），跨越该参与者持有控制权的区间。嵌套调用时堆叠。
- 自消息：返回同一生命线的短 U 形循环；标签置于循环右侧。
- 返回消息：**虚线**描边 + **实心**标记（绝不用空心）。优先使用柔和色；配对多跳堆栈时可选匹配原始调用颜色。头条成功消息可用实心珊瑚色（见消息类型）。
- 珊瑚色用于主要成功响应或头条消息——一条，最多两条。参与者焦点描边不计入珊瑚色消息预算。
- 流程**分支**时（有效 vs 无效令牌、重试、可选步骤），绘制**组合片段**框——不要自创自由漂浮的 if/else 箭头簇。

## 消息类型

| 类型 | 描边 | 标记 | 使用场景 |
|---|---|---|---|
| 调用（同步） | 实心柔和色或链接蓝 | 实心 | 期望回复的请求 |
| 返回 | **虚线**柔和色（或匹配调用颜色） | 实心 | 对同步调用的回复——绝不用实线 |
| 异步 / 发后即忘 | 虚线柔和色 | **空心**箭头 | 信标、事件、单向通知 |
| 头条成功 | 实心强调色（≤1–2 条消息） | 强调色实心 | 仅用于主要正常路径响应 |

### 空心箭头（异步）

在 `<defs>` 中定义一次，仅用于发后即忘：

```svg
<marker id="arrow-open" markerWidth="8" markerHeight="6" refX="7" refY="3" orient="auto">
  <polyline points="0 0, 8 3, 0 6" fill="none" stroke="{muted}" stroke-width="1.2"/>
</marker>
```

深色模式：`muted` 随皮肤反转，因此描边无需更改。不要填充空心标记——空心头部即异步信号。返回消息即使为虚线也保持**实心**标记。

## 组合片段（`alt` / `opt` / `loop`）

使用矩形**框**，仅跨越参与分支的生命线。操作符标签使用 `eyebrow` 角色，大写，置于框左上角的小标签页中。时间仍在框内自上而下流动。

### 框基元（共享）

```svg
<!-- Frame: light ink wash + hairline. Label tab top-left. -->
<rect x="X" y="Y" width="W" height="H" rx="4"
      fill="{ink @ 0.02}" stroke="{ink @ 0.22}" stroke-width="1"/>
<!-- Operator tab -->
<rect x="X" y="Y" width="40" height="16" rx="2"
      fill="{paper}" stroke="{ink @ 0.22}" stroke-width="1"/>
<text x="X+20" y="Y+12" fill="{muted}" font-size="8"
      font-family="{eyebrow}" text-anchor="middle"
      letter-spacing="0.12em">ALT</text>
```

深色模式：角色随皮肤反转，因此仅框填充从 `ink @ 0.02` 变为 `ink @ 0.04`。描边保持 `ink @ 0.22`，标签页填充保持 `paper`，标签页文本保持 `muted`。

### 操作符

| 操作符 | 区域数 | 分隔线 | 守卫标签 |
|---|---|---|---|
| `opt` | 1 | 无 | 标签页下方 `[if condition]`（`arrow-label` 角色，8px） |
| `alt` | **最多 2** | 横跨框的虚线水平细线 | 区域 1 上 `[guard]`；区域 2 上 `[else]`（或第二个守卫） |
| `loop` | 1 | 无 | 标签页下方 `[for each item]` 或 `[retry ≤ 3]` |

### 守卫 + 分隔线基元

```svg
<!-- Guard: left-aligned inside the frame, mono -->
<text x="X+12" y="GUARD_Y" fill="{muted}" font-size="8"
      font-family="{arrow-label}" letter-spacing="0.04em">[token valid]</text>

<!-- alt region divider -->
<line x1="X+8" y1="DIV_Y" x2="X+W-8" y2="DIV_Y"
      stroke="{ink @ 0.20}" stroke-width="1" stroke-dasharray="4,3"/>
```

### 片段布局规则
- 框的左右内缩距最外层参与生命线中心 ≥12px（使激活条保持在框内）。
- 区域内相邻消息 y 层级之间 ≥24px（4px 网格）。
- 守卫位于标签页下方前约 20px 内；该区域第一条消息在守卫基线下方 ≥24px。
- 分隔线 y 对齐 4px 网格；与上下消息保持 ≥16px 间距。
- 嵌套片段：**最多 1 层**。优先使用两个独立图而非深度嵌套。
- 默认：每图**一个**片段。仅当两者均不超复杂度预算时才用第二个。
- 珊瑚色在整个图中仅用于**一条**头条成功消息（通常是第一个 `alt` 区域内的正常路径返回，或循环外的最终成功）。不要给两个 `alt` 分支都上珊瑚色。

### 范围之外（不要自创）
- `par`、`critical`、`break`、`ref` 及其他 UML 操作符——如需另开 PR。
- 参与者创建/销毁、found/lost 消息、持续时间计时条。

## 复杂度预算（时序图专用）
- 最大生命线数：5（与 [layout-budget.md](layout-budget.md#complexity-budget-per-diagram) 中 §7 预算表一致）。
- 最大消息数（箭头）：12。
- 最大组合片段数：1（硬性默认）；仅当每个都是单区域 `opt`/`loop` 时才用 2。
- 最大 `alt` 区域数：2。
- 最大片段嵌套深度：1。
- 最大珊瑚色元素数：2（片段图优先用 1）。

超出时拆分：概览（正常路径）+ 详情（失败 / 刷新路径）。

## 生命线基元
```svg
<line x1="CX" y1="TOP" x2="CX" y2="BOTTOM"
      stroke="{ink @ 0.20}" stroke-width="1" stroke-dasharray="3,3"/>
```

## 激活条基元
```svg
<rect x="CX-4" y="TOP" width="8" height="H"
      fill="{ink @ 0.06}" stroke="{muted}" stroke-width="0.8"/>
```

## 反模式
- 消息箭头指向*上方*（逆转时间——绝不允许）。
- 永不关闭的激活条。
- 标签压在另一条生命线上——缩短或移动 y 到空隙处。
- 用泳道式通道代替生命线（语法不同）。
- 将 `if/else` 画成两个自由漂浮的箭头簇且**无**片段框。
- `alt` 内嵌套 `alt`（拆成两个图）。
- 片段操作符标签使用 `node-name` 无衬线字体——必须用等宽（`eyebrow`）：`ALT` / `OPT` / `LOOP`。
- 两个 `alt` 分支都上珊瑚色。
- 框覆盖了参与者但片段内无消息。
- 异步发后即忘使用实心箭头（应使用空心标记）。
- 返回消息使用空心箭头（返回保持实心 + 虚线）。

## 示例
- `assets/example-sequence.html` — 极简浅色（冷缓存正常路径）
- `assets/example-sequence-dark.html` — 极简深色
- `assets/example-sequence-full.html` — 完整编辑版
- `assets/example-sequence-oauth.html` — 特殊：bearer 调用 + `alt` 刷新（浅色）
- `assets/example-sequence-oauth-dark.html` — 同上特殊，深色
- `assets/example-sequence-oauth-full.html` — 同上特殊，完整编辑版