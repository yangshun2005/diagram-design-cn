# 架构图

**最适用于：** 系统概览、数据流图、集成关系图、基础设施拓扑。

## 布局约定
- 按层级或信任边界对组件分组（前端 → 后端 → 数据；公有 → 私有）。
- 主流程从左到右或从上到下。选定一个方向并保持一致。
- 先画箭头再画方框，让 z 序把连接线置于组件之下。
- 1–2 个珊瑚色焦点节点：主集成点、主数据存储或关键决策节点。
- 虚线边界矩形标记区域（VPC、安全组、信任区）；标签放在边界线上方的纸色遮罩上。

## 连接线样式

**所有非水平/垂直连接必须使用圆角直角（正交）连接线**——斜向 `<line>` 连接不同轴节点属于硬性失败（见 SKILL.md §6 强制连接线规则）。带 `r=8` 的两折肘形路径：

```svg
<!-- right+down: from (x1,y1) to (x2,y2), mid = (x1+x2)/2 -->
<path d="M x1,y1 H mid-8 Q mid,y1 mid,y1+8 V y2-8 Q mid,y2 mid+8,y2 H x2"
      fill="none" stroke="…" stroke-width="1.2" marker-end="url(#arrow)"/>
```

右+上方向时翻转垂直符号。仅当端点共享相同 x 或 y 时才使用普通 `<line>`。箭头标签放在垂直段上，水平居中于 `mid`，垂直位于两个拐角之间。

**垂直连接线的端口选择。** 当目标明显位于源的上方或下方时，从目标的顶部或底部边缘进入。使用单折 L 形路径：从源朝向目标所在列的侧边离开，水平走线，转一次弯，再垂直进入目标：

```svg
<!-- destination above source: leave the source's right edge at (x_right, y_port), enter the destination's bottom edge at x2 -->
<path d="M x_right,y_port H x2-8 Q x2,y_port x2,y_port-8 V y_dst"
      fill="none" stroke="…" stroke-width="1.2" marker-end="url(#arrow)"/>
```

每段线都垂直于其起始边缘离开方框。绝不要在顶部或底部边缘起始水平段：它会沿边框走线，被节点填充遮挡，箭头看起来像是从拐角处长出来的。当两条此类连接线从同一侧边离开时，分散它们的端口（primitives-core.md 规则 4），并让每个端口距拐角至少 8px，以免落在圆角上。

目标的左/右端口保留给主要水平走线的连接。在主要垂直路径上从侧面进入节点，看起来像箭头刺穿节点表面，而非从上方或下方到达。

**虚线路径——相同的走线规则。** 可选、返回、异步和被动流使用 `stroke-dasharray="4,3"` 和更细的线宽（`stroke-width="1"`）。应用与实线路径**相同的正交走线、端口选择和桥接/跨线规则**——虚线样式只传达语义权重，不改变走线语法。当虚线路径与实线路径必须交叉时，让虚线路径桥接（按定义它是较不重要的连接）。

**区域标签边距。** 区域眉标底部与第一个被包含节点顶部之间留 ≥16px。区域矩形的高度要足以容纳这个头部间隙（区域 `y` = node_top − 32；标签遮罩 `y` = zone_y + 4）。

## 交叉箭头——桥接/跨线

当两条正交箭头必须交叉时，在**较不重要**的箭头交叉点处加一个小弧（跨线/桥接）。较重要的箭头不间断绘制。

```svg
<!-- Horizontal hop over a vertical crossing at x=cx, on a line at y -->
<path d="M x1,y H cx-8 a 8,8 0 0,1 16,0 H x2"
      fill="none" stroke="…" stroke-width="1.2" marker-end="url(#arrow)"/>
```

`a 8,8 0 0,1 16,0` 是 SVG 弧：rx=ry=8，large-arc=0，sweep=1（视觉上向上弯曲），向右推进 16px——在交叉点上方形成 8px 半径的半圆凸起。对于垂直跨过水平线的跨线，在垂直路径上使用 `a 8,8 0 0,0 0,16`。

决定桥接哪条箭头：桥接语义上较不重要的一条（被动、次要、回写），或线宽较细的一条（虚线、弱化）。绝不要两条都桥接。

## 区域分组

用区域矩形将服务于同一层级或信任边界的 2 个以上节点分组——在箭头和节点**之前**绘制（z 序：背景 → 区域 → 箭头 → 节点）：

```svg
<rect x="{x}" y="{y}" width="{w}" height="{h}" rx="8"
      fill="{ink @ 0.02}" stroke="{ink @ 0.10}" stroke-width="0.8"/>
<rect x="{label_x}" y="{y+4}" width="{label_w}" height="12" rx="2" fill="{paper}"/>
<text x="{label_cx}" y="{y+13}" fill="{soft}" font-size="7"
      font-family="{eyebrow}" text-anchor="middle" letter-spacing="0.14em">LAYER</text>
```

规则：
- 在第一个被包含节点上方留 12–16px——眉标标签位于此边距中。
- 区域填充：`ink @ 0.02`（2% 墨色淡染）。任何更强的填充都会与节点填充竞争。
- **区域标签：`soft`，绝不用带透明度的 ink。** 区域眉标是边界标签，而 `soft` 是 [`style-guide.md`](style-guide.md) 中的边界标签角色。像 `ink @ 0.40` 这样的透明度在每个 `paper` 上合成效果不同；在浅暖色纸上约为 2.2:1，7px 下无法阅读。该角色在任何皮肤下都有自身的对比度契约。
- 每张图最多 3 个**平铺**区域。再多就像泳道图了（改用那种类型）。下文**包含关系**下的嵌套管理范围和流量范围不计入此上限——它们嵌套，因此上限是同一层级的同级流量范围。
- 深色模式：角色随皮肤反转，无需手动替换。从 [`style-guide.md`](style-guide.md) 的深色列取 `ink`、`soft` 和 `paper`；透明度保持不变。

## 包含关系

当**网络层级本身承载含义**时使用本节——读者必须看到什么位于哪个范围之内，而扁平化的区域标签（`VNET · SNET-APP`）会歪曲这种层级。连接线仍属架构图；包含关系的几何来自嵌套（一致的缩进、每层眉标、填充向内递进）。这是架构图的一个变体，不是新类型，也不是特定厂商的语法。

两种范围类型，绝不可互换：

| 类型 | 是什么 | 形状 | `data-scope-kind` |
|---|---|---|---|
| **管理** | 计费、权限、生命周期。不承载流量。 | 水平**带**——带 24px 头部的全宽包含矩形 | `admin` |
| **流量** | 数据包未经显式规则不会跨越的边界。 | **框**——现有的区域矩形（`rx=8`） | `traffic` |

厂商中立的元数据（无厂商前缀）：

- 根 `<svg>` 上的 `data-grammar="architecture-containment"`——没有它的文件是普通架构图，此契约不适用。
- 每个范围的边界矩形（`data-role="bounds"`）上的 `data-scope-id` + `data-scope-kind`。边界始终是 `<rect>`，范围和节点皆然。
- 每个嵌套范围和每个节点上的 `data-parent`，命名最内层包围的 `data-scope-id`。只有最外层范围（无其他范围包围）可以省略。
- 节点：`data-node-id`，`data-kind` 为 `compute`（流量范围内的负载）、`endpoint`（流量范围内的私有端点）或 `managed`（属于管理范围的 PaaS）。
- `endpoint` 携带 `data-target`，命名它到达的 `managed` 节点。
- 对等连接路径携带 `data-peering`、`data-from` 和 `data-to`，命名它连接的两个流量范围。

**PaaS 放置（规范性）。** 托管服务绝不在流量范围内。它位于拥有它的管理带中。子网中存放的是它的私有端点。把数据库画在子网内会让读者以为它受该子网安全规则保护，而事实并非如此。`scripts/verify-architecture-containment.py` 会对边界落在任何 `traffic` 范围内的 `managed` 节点报错，也会对不在其中的 `endpoint` 报错。

**同级轴。** 同一层级的同级流量范围共享一个轴。直接位于管理带下时，由父级的宽高比决定：宽大于高（或正方形）→ 共享一个 `y` 的行；高大于宽 → 共享一个 `x` 的列。嵌套子级取垂直轴：位于行中的流量范围内的同级形成列，它们自己的子级又形成行。不要在同一层级混用轴。

**预算**（收紧架构图平铺 3 区域的上限；见 `layout-budget.md`）：≤2 个管理带，≤4 个流量范围，≤8 个节点，2 个强调元素。超出时按订阅拆分。

**就地绘制范围。** 包含关系从每个边界矩形自身的 `x`、`y`、`width` 和 `height` 读取。不要用 `transform` 属性、动态内联样式（`transform`、`translate`、`x`、`y`、`position`、`margin` 等）、嵌套 `<svg>`、`<style>` 规则或动画来定位范围或节点，无论作用于元素本身还是其周围任何分组。检查器会对上述每一项报错。它不评估外部样式表或脚本，因此包含关系几何不要放在这两者中。

`scripts/verify-architecture-containment.py` 检查唯一 ID、解析最内层父级、几何包含、`<rect>` 边界、管理带与流量框的形状（`stroke-dasharray` 按渲染结果解析，因此 `none` 或全零虚线计为实线）、PaaS 放置、端点目标、同级轴、声明的对等连接，以及上述移动几何规则。没有 `data-grammar="architecture-containment"` 的文件会被跳过。

## 反模式
- 每个方框都用珊瑚色（"这个也重要"）——层级崩塌。
- 当一个方向从上下文显而易见时使用双向箭头。
- 图例漂浮在图表区域内。
- 把两个包含层级扁平化为一个区域眉标（`VNET · SNET-APP`）——层级本身就是主张。
- 把托管 PaaS 方框画在子网或 VPC 内——只有它的私有端点属于那里。
- 仅靠颜色区分管理带和流量框——形状必须不同，因为灰度下仍须能区分。

## 示例
- `assets/example-architecture.html` — 极简浅色
- `assets/example-architecture-dark.html` — 极简深色
- `assets/example-architecture-full.html` — 完整编辑版
- `assets/example-architecture-containment.html` — 嵌套管理/流量范围，浅色
- `assets/example-architecture-containment-dark.html` — 嵌套管理/流量范围，深色
- `assets/example-architecture-containment-full.html` — 嵌套管理/流量范围，完整编辑版