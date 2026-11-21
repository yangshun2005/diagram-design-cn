# 流程

**最适用于：** 涉及多个参与方/部门、需要读者看清*谁*做*什么*、每一步*进出什么数据*、用*哪些工具*的顺序业务流程——而不只是步骤顺序。涵盖职责审计、数据质量关卡评审、跨部门交接图、端到端工作流文档。

当数据类型和工具不重要时，优先用泳道图（更简单）。当每一步的输入/输出载荷和负责团队必须一眼可辨时，优先用流程图。当主张是跨阶段的前台与后台对比——一条可见性分界线，而非顺序交接——时，优先用**服务蓝图**（`type-service-blueprint.md`）。

本类型是**参数化**的——§1 的输入 Schema 通过 §2 的公式驱动每一个坐标。同一输入两次生成必须产出视觉完全一致的 SVG。规则形态与 `type-data-flow.md` 一致，因此颜色覆盖、IN/OUT 芯片语义、可复现性检查清单在各类型间读法相同。

---

## 1. 输入——参数契约

```yaml
lanes:                              # 1..6 条水平泳道（从上到下）
  - { name: ["RD&E"],                 key: "RDE" }
  - { name: ["IT"],                   key: "IT"  }
  - { name: ["FIELD", "SERVICES"],    key: "FLD" }
  - { name: ["SURVEY", "SERVICES"],   key: "SVY" }
  - { name: ["HOUSEHOLD", "UNIT"],    key: "HHU" }
  - { name: ["COMMS &", "MARKETING"], key: "CMM" }

steps:                              # 1..12 个垂直步骤列（从左到右）
  - { number: "1",  label: "Design"   }
  - { number: "2",  label: "Build"    }
  - { number: "3",  label: "Test", focal: true }       # 焦点步骤表头芯片——强调色填充
  - { number: "4",  label: "Train"    }
  # ... 最多 12 个

nodes:                              # 逐单元格显式条目；空单元格不渲染任何内容
  - { lane: "RDE", step: 0,  title: "Survey design",      sub: "questionnaire · sampling", tool: "Excel · CSPro",
      chips: {in: null,  out: "FL"} }              # 第一步没有输入芯片
  - { lane: "IT",  step: 1,  title: "Build app",          sub: "form + validation",        tool: "CSPro · scripts",
      chips: {in: "FL", out: "TB"}, color: "#5a7d9a" }    # 石板蓝——数据质量关注点
  - { lane: "RDE", step: 2,  title: "Pilot test",         sub: "field debug",              tool: "tablet · script",
      chips: {in: "TB", out: "TB"}, focal: true }   # 焦点节点——强调色边框
  - { lane: "FLD", step: 3,  title: "Train enumerators",  sub: "protocols · safety",       tool: "manual",
      chips: {in: "TB", out: "LS"}, color: "#b85450" }    # 铁锈红——治理 / 培训
  # ... 等等

arrows:                             # 显式边；样式绑定拓扑（见 §3）
  - { from: {lane: "RDE", step: 0}, to: {lane: "IT",  step: 1}, style: "normal" }
  - { from: {lane: "IT",  step: 1}, to: {lane: "RDE", step: 2}, style: "focal-in" }     # 强调色——进入焦点
  - { from: {lane: "RDE", step: 2}, to: {lane: "FLD", step: 3}, style: "focal-out" }    # 强调色——离开焦点
  - { from: {lane: "RDE", step: 2}, to: {lane: "IT",  step: 1}, style: "trigger" }      # 虚线触发器
  # ... 等等

dark: false
```

**保留字段语义：**
- `lanes[k].key`——3 字母角色徽标文本，显示在该泳道每个节点内。
- `lanes[k].name`——1 或 2 行泳道标签；大写等宽字体。
- `steps[j].focal: true`——恰好**一个**步骤可声明此项。表头芯片以强调色渲染。
- `nodes[i].focal: true`——恰好**一个**节点可声明此项。以强调色边框渲染（§5）。
- `nodes[i].chips`——`{in: "<CODE>", out: "<CODE>"}` 对象（任一侧为 `null` 则省略）。代码见 §8。第一步的节点**跳过**输入芯片，最后一步的节点**跳过**输出芯片（无上游/下游）。
- `nodes[i].color`——可选的**逐节点颜色覆盖**。任意合法 `"#hex"` 字符串；推荐使用 §4 调色板以保持跨图一致。

---

## 2. 布局公式——确定性几何

```
label_col_w      = 140
step_slot_w      = 112                                # 100-px 节点 + 12-px 走廊
right_pad        = 28
n_steps          = len(steps)
n_lanes          = len(lanes)

# 画布
viewBox_w        = label_col_w + n_steps * step_slot_w + right_pad   # 11 步 → 1400
header_h         = 36
lane_h           = 80
has_color_row    = any(node.color or step.color or lane.color in inputs)
legend_h         = 100 if has_color_row else 80       # 有颜色时 4 行
viewBox_h        = header_h + n_lanes * lane_h + legend_h            # 6 泳道无颜色 → 596；有 → 616

# 表头条带（顶部）
chip_y           = 8
chip_w           = 16                                  # 若 step.number 为 2 位数则为 20
chip_h           = 16
chip_rx          = 8                                   # 胶囊形

# 泳道位置
lane_y_top(k)    = header_h + k * lane_h               # 36, 116, 196, 276, 356, 436
lane_y_mid(k)    = lane_y_top(k) + lane_h/2            # 76, 156, 236, 316, 396, 476
lane_label_x     = label_col_w / 2                     # 70

# 步骤 / 节点中心
step_cx(j)       = label_col_w + 8 + j * step_slot_w + node_w/2      # 198, 310, 422, ...
                                                                      # （内容区内 8-px 间距）

# 节点
node_w           = 100
node_h           = 64
node_x(j)        = step_cx(j) - node_w/2
node_y(k)        = lane_y_top(k) + (lane_h - node_h)/2     # 泳道内上下各 8-px 边距

# 图例条带（底部）
legend_y_top     = header_h + n_lanes * lane_h
legend_row_y     = [legend_y_top + 16, legend_y_top + 37,
                    legend_y_top + 58, legend_y_top + 79]
```

### 2.1 背景结构

- 纸张填充覆盖整个 viewBox。
- 点阵：22×22 网格，`circle r=0.8`，`fill ink @ 0.10`。不透明度 0.55。
- 交替泳道着色：奇数索引泳道（0、2、…）从 `x=140` 到 `viewBox_w` 填充 `ink @ 0.018`。
- 泳道分隔线：在每个 `lane_y_top(k)` 和 `legend_y_top` 处画水平细线；描边 `ink @ 0.12` 宽 0.8。
- 标签列右边框：在 `x = label_col_w` 处画垂直细线，描边 `ink @ 0.20` 宽 1，从 `y = header_h` 到 `y = legend_y_top`。

### 2.2 步骤表头芯片 + 标签

对每个步骤 `j`：

```
chip_w(j)        = 20 if len(step.number) >= 2 else 16
chip_x(j)        = step_cx(j) - chip_w(j)/2
number_anchor    = (step_cx(j), chip_y + 11)
label_anchor     = (step_cx(j), 32)              # 芯片下方 8-px 间距
```

**芯片**（每列顶部的编号胶囊）：
- 默认填充：`ink @ 0.12`，数字文本为 ink。
- 焦点填充：`accent @ 0.20`，数字文本为 accent（§5）。
- 逐步骤 `color` 覆盖（§4）：填充替换为 `rgba(C, 0.20)`，数字填充替换为 `C`。

**标签**（芯片下方的大写等宽文本）：
- 渲染 `steps[j].label`（转大写），锚定于 `label_anchor`。
- 字体：`eyebrow` 角色的等宽字体族，6 px，字重 500，`letter-spacing="0.12em"`，`text-anchor="middle"`。
- 默认填充：`muted`。
- 焦点填充：`accent`。
- 逐步骤 `color` 覆盖：填充 = `C`（与芯片数字颜色一致）。
- 标签保持简短（≤ 9 字符）。过长标签会截断；需要更多空间时请缩写。

### 2.3 泳道标签

一行或两行等宽标签，全大写，letter-spacing 0.08em，font-size 8，填充 muted。居中于 `(lane_label_x, lane_y_mid(k))`：
- 单行：锚定于 `(lane_label_x, lane_y_mid(k) + 4)`
- 两行：行位于 `(lane_label_x, lane_y_mid(k) - 4)` 和 `(lane_label_x, lane_y_mid(k) + 4)`

逐泳道 `color` 覆盖（§4）：标签填充替换为 `C`，泳道条纹着色替换为 `rgba(C, 0.04)`。

### 2.4 节点内容布局（100×64 矩形内）

```
role_chip          rect 14×10 at (node_x+4, node_y+4),  rx=2
role_chip_text     centered at (node_x+11, node_y+12), font-size=6, weight=600
                                                                # 文本 = lanes[k].key（3 字母泳道代码）
title              centered at (step_cx(j), node_y+26),  font-size=9 sans semibold
in→out             centered at (step_cx(j), node_y+40),  font-size=6.5 mono muted
tool               centered at (step_cx(j), node_y+52),  font-size=6.5 mono soft
data chip IN       rect 16×8 at (node_x+4,   node_y+54), rx=2      # 进入的载荷
data chip OUT      rect 16×8 at (node_x+80,  node_y+54), rx=2      # 离开的载荷
```

**角色芯片文本规则：** 每个节点内的徽标渲染 `lanes[k].key`，其中 `k` 是节点的泳道索引——**不是**步骤编号（步骤编号已存在于顶部列表头芯片中，§2.2）。将泳道键作为节点徽标，使每个节点拥有自包含的"谁"标识，在单个节点被摘出上下文时仍可辨识。与 `type-data-flow.md` §2.4 规则一致。

空单元格（无节点条目）**不渲染任何内容**。无占位矩形、无角色芯片、无标签。

**芯片与工具文本碰撞规则：** 芯片位于 `node_y + 54..62`；工具文本基线在 `node_y + 52`。若节点标题为两行（罕见），将 node_h 增至 72，或省略该节点的芯片。默认行为：碰撞时省略芯片。

---

## 3. 连接线规则（强制）

三种样式，绑定拓扑。连接线绘制在**所有节点矩形之前**（z 序规则）。

| `style` | 描边 | 宽度 | 虚线 | 标记 | 何时必需 |
|---|---|---|---|---|---|
| `normal` | `muted` | 1.0 | — | `arrow` | 步骤或参与方之间的标准数据交接。无标签。 |
| `focal-in` / `focal-out` | `accent` | 1.2 | — | `arrow-accent` | 端点为焦点节点的每条边（`focal-in`）或起点为焦点节点的每条边（`focal-out`）。 |
| `trigger` | `muted` | 1.0 | `4,3` | `arrow-sm` | 编排触发器（调度器 → 工具，手动覆盖 → 上游步骤）。无标签。 |

**Defs 块**（必需，三个标记）：

```svg
<defs>
  <pattern id="dots" width="22" height="22" patternUnits="userSpaceOnUse">
    <circle cx="11" cy="11" r="0.8" fill="{ink @ 0.10}"/>
  </pattern>
  <marker id="arrow"        markerWidth="8" markerHeight="6" refX="7" refY="3"   orient="auto"><polygon points="0 0, 8 3, 0 6" fill="{muted}"/></marker>
  <marker id="arrow-accent" markerWidth="8" markerHeight="6" refX="7" refY="3"   orient="auto"><polygon points="0 0, 8 3, 0 6" fill="{accent}"/></marker>
  <marker id="arrow-sm"     markerWidth="6" markerHeight="5" refX="5" refY="2.5" orient="auto"><polygon points="0 0, 6 2.5, 0 5" fill="{muted}"/></marker>
</defs>
```

输出前，按 [`style-guide.md`](style-guide.md) 中的活动皮肤解析 `{ink @ 0.10}`、`{muted}` 和 `{accent}`。

### 3.1 路由规则（不可协商）

**单弯直角：** 从右侧出 → 走廊 → 从顶部进（↓ 目标在下方）或从底部进（↑ 目标在上方）。

- 源侧：在 `(node_x + 100, lane_y_mid(src_lane))` 处出——节点右边缘、垂直中心。
- 目标侧：向下时在 `(step_cx(dst_step), node_y(dst_lane))` 处进，向上时在 `(step_cx(dst_step), node_y(dst_lane) + 64)` 处进。
- 拐角半径：弯折处 8-px Q 贝塞尔。
- 同泳道边（罕见——同泳道、相邻步骤）：从源右侧到目标左侧的水平 `<line>`。
- **禁止斜线。****禁止左侧进入。****禁止从节点顶部/底部出。**

```svg
<!-- 向下（目标泳道 > 源泳道） -->
<path d="M {rx},{src_cy} H {dst_cx - 8} Q {dst_cx},{src_cy} {dst_cx},{src_cy + 8} V {dst_top}"
      fill="none" stroke="…" stroke-width="…" marker-end="…"/>

<!-- 向上（目标泳道 < 源泳道） -->
<path d="M {rx},{src_cy} H {dst_cx - 8} Q {dst_cx},{src_cy} {dst_cx},{src_cy - 8} V {dst_bottom}"
      fill="none" stroke="…" stroke-width="…" marker-end="…"/>

<!-- 同泳道（相邻步骤） -->
<line x1="{src_right}" y1="{lane_cy}" x2="{dst_left}" y2="{lane_cy}"
      stroke="…" stroke-width="…" marker-end="…"/>
```

- **Z 序：** 所有 `<path>` 和 `<line>` 连接线在任何节点 `<rect>` **之前**输出。
- **标记：** 每条路径恰好一个 `marker-end`。绝不用 `marker-start`。
- **标签：** 所有流程箭头默认无标签。步骤编号 + 参与方泳道承载语义；每个箭头都加标签是噪音。仅当箭头表示非步骤概念（重测循环、升级）时才加标签——此时在 6.5-px 等宽文本后使用纸张遮罩矩形。

### 3.2 交叉

避免。走廊 x 位置（目标节点前 8 px）是唯一路由列——若两条箭头会在此交叉，**交换步骤分配**或**拆成两张图**，而非引入绕行弯折。交叉会掩盖底层控制流。

---

## 4. 组件颜色覆盖

任何节点、泳道或步骤接受可选 `color: "#hex"`。与 `type-data-flow.md` §4 和 `type-high-level.md` §3.4 一致，使规则在各类型间读法相同。

### 4.1 逐节点 `color`

应用于：

| 元素 | 浅色 | 深色 |
|---|---|---|
| 容器填充（`rect`） | `rgba(C, 0.06)` | `rgba(C_light, 0.10)`