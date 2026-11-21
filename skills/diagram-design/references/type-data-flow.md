# 数据流

**最适合：** 可视化数据如何*跨组织角色*在流水线中流动——谁发起、谁处理、谁发布、谁消费。典型用例是多角色数据平台（管理员 → 工程师 → 科学家 → 消费者），包含 4–6 个处理步骤。当读者需要理解**每个阶段谁做什么**，而不仅是技术组件时使用。

跨职能业务流程（HR 审批、支持工单）优先使用标准 **泳道图**。当主题是带类型化载荷（原始文件、表、报告）和角色范围访问边界的数据流水线时，使用**数据流**。

此类型是**参数化的**——§1 的输入 Schema 通过 §2 的公式驱动每个坐标。同一输入两次生成必须产出视觉完全一致的 SVG。

---

## 1. 输入——参数契约

```yaml
lanes:                              # 1..4 条水平泳道（从上到下）
  - { name: ["DATA", "ADMINS"],     key: "ADM" }
  - { name: ["DATA", "ENGINEERS"],  key: "ENG" }
  - { name: ["DATA", "SCIENTISTS"], key: "SCI" }
  - { name: ["DATA", "CONSUMERS"],  key: "CON" }

steps:                              # 1..6 列（从左到右）
  - { number: "01", label: "COLLECT" }
  - { number: "02", label: "STORE" }
  - { number: "03", label: "TRANSFORM" }
  - { number: "04", label: "ANALYZE",  focal: true }   # 焦点步骤头部标签——强调色填充
  - { number: "05", label: "PUBLISH" }

nodes:                              # 显式的逐单元格条目；空单元格不渲染任何内容
  - { lane: "ADM", step: 0, title: "Project Setup",   sub: "create · assign roles",     tool: "Platform console" }
  - { lane: "ADM", step: 1, title: "Access Control",  sub: "bucket policies · LDAP",    tool: "MinIO · LDAP console",
      color: "#b85450" }            # 染成锈红色以标记治理/身份关注点
  - { lane: "ENG", step: 0, title: "Source Ingest",   sub: "ext. sources → raw",        tool: "NiFi · API · SFTP",
      chips: {in: "WB", out: "DB"} }                    # Web 载荷入，数据集出
  - { lane: "ENG", step: 1, title: "Raw Store",       sub: "raw landing zones",         tool: "MinIO raw",
      chips: {in: "DB", out: "DB"} }                    # 原始数据在着陆区内保持原始
  - { lane: "ENG", step: 2, title: "Clean & Stage",   sub: "raw → staging → anon",      tool: "NiFi · Trino",
      chips: {in: "DB", out: "TB"} }                    # 原始数据集 → 可分析表
  - { lane: "SCI", step: 3, title: "Explore & Model", sub: "anon data → insights",      tool: "JupyterHub · Trino",
      chips: {in: "TB", out: "FL"}, focal: true }       # 焦点——表入，文件/报告出
  - { lane: "SCI", step: 4, title: "Publish Findings", sub: "models → dashboards",      tool: "Superset · Reports",
      chips: {in: "FL", out: "FL"} }                    # 报告入，报告出（透传至发布）
  - { lane: "CON", step: 4, title: "Query Insights",   sub: "aggregated views",         tool: "Trino (read-only)",
      chips: {in: "TB", out: "TB"} }                    # 消费者读表，交出表

arrows:                             # 显式边；样式绑定拓扑（见 §3）
  - { from: {lane: "ADM", step: 0}, to: {lane: "ADM", step: 1}, style: "muted" }
  - { from: {lane: "ADM", step: 0}, to: {lane: "ENG", step: 0}, style: "trigger" }   # 虚线治理
  - { from: {lane: "ADM", step: 1}, to: {lane: "ENG", step: 1}, style: "trigger" }
  - { from: {lane: "ENG", step: 0}, to: {lane: "ENG", step: 1}, style: "muted" }
  - { from: {lane: "ENG", step: 1}, to: {lane: "ENG", step: 2}, style: "muted" }
  - { from: {lane: "ENG", step: 2}, to: {lane: "SCI", step: 3}, style: "accent",     # 焦点跨角色
      label: "anon data" }
  - { from: {lane: "SCI", step: 3}, to: {lane: "SCI", step: 4}, style: "muted" }
  - { from: {lane: "SCI", step: 4}, to: {lane: "CON", step: 4}, style: "link" }     # 青色：已发布

dark: false
```

**保留字段语义：**
- `lanes[k].key`——3 字母角色标签文本（如 `ADM`、`ENG`、`SCI`、`CON`）。用于该泳道内每个节点。
- `lanes[k].name`——两行泳道标签；两行均使用大写 `eyebrow` 角色。
- `steps[j].focal: true`——恰好**一个**步骤可声明此项。头部标签以强调色渲染。
- `nodes[i].focal: true`——恰好**一个**节点可声明此项。以强调色边框渲染（§5）。
- `nodes[i].chips`——节点的数据类型标签。接受两种形式：
  - **对象形式（首选）：** `{in: "<CODE>", out: "<CODE>"}`——显式输入/输出语义。任一侧可选。
  - **数组形式：** `["<INPUT_CODE>", "<OUTPUT_CODE>"]`——第一项为输入，第二项为输出。
  - 代码来自 §8（`WB`、`DB`、`TB`、`FL`、`LS`）。位置**固定**：输入标签在节点底部**左侧**，输出标签在底部**右侧**。
- `nodes[i].color`——可选的**逐节点颜色覆盖**。接受任何有效的 `"#hex"` 字符串；推荐使用 §4 调色板以保证跨图一致性，但非必需。每个节点可独立于其他节点携带自己的颜色。

---

## 2. 布局公式——确定性几何

```
label_col_w      = 140
step_slot_w      = 112
right_pad        = 28
n_steps          = len(steps)
n_lanes          = len(lanes)

# 画布
viewBox_w        = label_col_w + n_steps * step_slot_w + right_pad   # 5 步 → 728
header_h         = 36
lane_h           = 80
has_color_row    = any(node.color or step.color or lane.color in inputs)
legend_h         = 100 if has_color_row else 80                      # 有颜色时为 4 行
viewBox_h        = header_h + n_lanes * lane_h + legend_h            # 4 泳道，无颜色 → 436；有颜色 → 456

# 头部条带（顶部）
header_y         = 0                                                  # 结束于 header_h = 36
step_chip_y      = 6                                                  # 16px 标签在 y=6..22
step_label_y     = 29                                                 # 标签下方文本行

# 泳道位置
lane_y_top(k)    = header_h + k * lane_h                              # 36, 116, 196, 276
lane_y_mid(k)    = lane_y_top(k) + lane_h/2                           # 76, 156, 236, 316
lane_label_x     = label_col_w / 2                                    # 70

# 步骤 / 节点中心 x
step_cx(j)       = label_col_w + j * step_slot_w + step_slot_w/2      # 196, 308, 420, 532, 644

# 节点
node_w           = 100
node_h           = 64
node_x(j)        = step_cx(j) - node_w/2                              # 146, 258, 370, 482, 594
node_y(k)        = lane_y_top(k) + 8                                  # 44, 124, 204, 284

# 图例条带（底部）
legend_y_top     = header_h + n_lanes * lane_h                        # 356
legend_row_y     = [legend_y_top + 16, legend_y_top + 37, legend_y_top + 59]
                                                                      # 372, 393, 415
```

### 2.1 背景结构

- 纸张填充覆盖整个 viewBox。
- 点阵：22×22 网格，`circle r=0.8`，`fill ink @ 0.10`。
- 交替泳道着色：奇数索引泳道（0、2、…）获得 `ink @ 0.018` 填充。
- 泳道分隔线：在每个 `lane_y_top(k)` 和 `legend_y_top` 处的水平细线，stroke `ink @ 0.12` 宽度 0.8。
- 标签列右边框：在 `x = label_col_w` 处的垂直细线，从 `y = header_h` 到 `y = legend_y_top`。

### 2.2 步骤头部标签

对每个步骤 `j`：

```
chip_x(j)        = step_cx(j) - 16        # 16×16 标签
chip_y           = 6
chip_w           = 32
chip_h           = 16
chip_rx          = 8                       # 药丸形
number_anchor    = (step_cx(j), 14)
label_anchor     = (step_cx(j), 29)
```

默认填充：`ink @ 0.12`，数字文本 ink，标签文本 muted。
焦点填充：`accent @ 0.20`，数字 + 标签文本 accent。
逐步骤 `color` 覆盖（§4）：将填充替换为 `rgba(C, 0.20)`，文本填充替换为 `C`。

### 2.3 泳道标签

两行 `eyebrow` 角色标签，两行均大写，填充 muted：
- 第 1 行在 `(lane_label_x, lane_y_mid(k) - 4)`
- 第 2 行在 `(lane_label_x, lane_y_mid(k) + 8)`

逐泳道 `color` 覆盖（§4）：将标签填充替换为 `C`，泳道着色替换为 `rgba(C, 0.04)`（而非默认 `ink @ 0.018`）。

### 2.4 节点内容布局（100×64 矩形内）

```
role_chip          rect 18×10 at (node_x+4, node_y+4),  rx=3
role_chip_text     centered at (node_x+13, node_y+9), eyebrow 角色, font-size=6, weight=600
title              centered at (step_cx(j), node_y+23), node-name 角色, font-size=9
sub                centered at (step_cx(j), node_y+35), sublabel 角色, font-size=6.5, muted
tool               centered at (step_cx(j), node_y+47), sublabel 角色, font-size=6.5, soft
data chip IN       rect 16×8 at (node_x+4,   node_y+54), rx=3      # 进入节点的载荷类型
data chip OUT      rect 16×8 at (node_x+80,  node_y+54), rx=3      # 离开节点的载荷类型
```

空单元格（无节点条目）**不渲染任何内容**。无占位矩形、无角色标签、无文本——单元格不可见。

---

## 3. 箭头规则（强制）

四种样式，绑定拓扑。连接线在所有节点矩形**之前**绘制（z 序规则）。

| `style` | Stroke | Width | Dash | Marker | 何时必需 |
|---|---|---|---|---|---|
| `muted` | `muted` | 1.0 | — | `arr-muted` | 步骤之间或泳道内的标准数据交接。 |
| `trigger` | `muted` | 1.0 | `4,3` | `arr-muted` | 治理触发——管理员操作启用下游工作。无标签。 |
| `accent` | `accent` | 1.2 | — | `arr-accent` | 焦点跨角色交接。**每图恰好一个**，带标签。 |
| `link` | `link` | 1.0 | — | `arr-link` | 已发布 / 外部消费的输出。 |

**Defs 块**（必需，三个 marker）：

```svg
<defs>
  <pattern id="dots" width="22" height="22" patternUnits="userSpaceOnUse">
    <circle cx="11" cy="11" r="0.8" fill="{ink @ 0.10}"/>
  </pattern>
  <marker id="arr-muted"  markerWidth="6" markerHeight="6" refX="5" refY="3" orient="auto"><path d="M0,0 L6,3 L0,6 Z" fill="{muted}"/></marker>
  <marker id="arr-accent" markerWidth="6" markerHeight="6" refX="5" refY="3" orient="auto"><path d="M0,0 L6,3 L0,6 Z" fill="{accent}"/></marker>
  <marker id="arr-link"   markerWidth="6" markerHeight="6" refX="5" refY="3" orient="auto"><path d="M0,0 L6,3 L0,6 Z" fill="{link}"/></marker>
</defs>
```

### 3.1 路由规则（不可协商）

- **单弯路由：** 先水平，后垂直。从节点**右边缘**出；从**左**（同泳道水平）或**上/下**（跨泳道垂直）入。
- **禁止斜线。** 弯角使用 8px Q 贝塞尔。
- **同步骤跨泳道（垂直）**：直接在 `(step_cx(j), lane_y_top(k_to)−12)` 与 `(step_cx(j), lane_y_top(k_to))` 之间连线。用于同步骤下管理员 → 工程师触发。
- **跨泳道跨步骤（焦点）**：向右出，水平延伸越过源节点右边缘至目标步骤前的走廊 x，然后垂直下落。
- **标签：** 仅 `accent` 箭头带标签。使用纸张填充矩形遮罩（不透明）置于文本后 6px。其他箭头无标签。
- **Z 序：** 所有箭头在任何节点矩形之前输出（矩形填充遮住节点内的线端）。

---

## 4. 组件颜色覆盖

任何节点、泳道或步骤可声明可选 `color: "#hex"`。与高层 §3.4 和 dp-integration §4 一致，使规则在各类型间读法相同。

### 4.1 逐节点 `color`

应用于：

| 元素 | 浅色 | 深色 |
|---|---|---|
| 容器填充（`rect`） | `rgba(C, 0.06)` | `rgba(C_light, 0.10)` |
| 容器描边 | `rgba(C, 0.35)`（stroke-width 1） | `rgba(C_light, 0.45)` |
| 角色标签填充 | `rgba(C, 0.18)` | `rgba(C_light, 0.22)` |
| 角色标签文本 | `C` | `C_light` |
| 标题文本 | `C` | `C_light` |
| 副标签 | **不变**（muted） | **不变**（muted） |
| 工具标签 | **不变**（soft） | **不变**（soft） |
| 数据类型标签 | **不变** | **不变** |
| 触及此节点的箭头 | **不变**——拓扑驱动 | **不变** |

`C_light` = 同一 hex 提亮约 15% 以适配深色模式对比度（如 `#b85450` → `#d97a78`）。

### 4.2 逐步骤 `color`

将步骤头部标签填充替换为 `rgba(C, 0.20)`，标签数字 + 文本填充替换为 `C`。图例中对应步骤条目使用相同颜色。

### 4.3 逐泳道 `color`

将泳道条纹着色替换为 `rgba(C, 0.04)`（仅对默认获得着色的奇数索引泳道——或若显式选择则扩展至所有泳道），泳道标签文本填充替换为 `C`。谨慎使用；泳道着色容易过度应用。

### 4.4 规则

- **绝不在焦点节点 / 焦点步骤上使用。** 强调色已承载该信号。焦点元素上的 `color` 被忽略。
- **绝不在箭头上使用。** 箭头由拓扑驱动。若需彩色边，从 §3 选择不同 `style`，而非颜色覆盖。
- **每图自定义着色元素上限 3 个**（节点 + 泳道 + 步骤合计），焦点对（焦点节点 + 焦点步骤头部）除外。超过 3 个视觉信号开始碎片化——若需更多，拆分图表或重新思考每种颜色是否承载不同含义。
- **