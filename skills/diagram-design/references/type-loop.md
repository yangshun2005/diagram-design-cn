# 循环图

**最适用于：** 强化循环、飞轮、反馈回路和运营闭环——即最后一步回到第一步、共享中心累积状态的结构。当读者需要同时看到两种运动时使用循环图：工作沿环顺时针推进，每一轮又将持久状态写回同一个公共中心。

当路径有终点、分叉指向某个结果，或从不真正回到第一步时，改用**流程图**。当中心不累积共享状态时，改用**循环**。虚线写回辐条是这里的决定性信号：去掉它们，图形就只是一个环形流程。

此类型是**参数化**的。§1 的输入决定站点数量、角度、边交点、连接器路径和 viewBox 边界。相同输入应产生相同几何。

---

## 1. 输入——参数契约

```yaml
title: "The self-improving loop"
subtitle: "Every pass improves the shared operating record"

hub:                                  # exactly one
  name: "Shared memory"
  sublabel: "one record, every loop"

stations:                             # 5..8, clockwise from top
  - { name: "Capture",  sublabel: "signals in",       spoke_label: "SIGNALS" }
  - { name: "Research", sublabel: "evidence pulled" }
  - { name: "Decide",   sublabel: "human approves",   focal: true }
  - { name: "Act",      sublabel: "work ships",        spoke_label: "OUTCOMES" }
  - { name: "Measure",  sublabel: "outcomes logged" }
  - { name: "Learn",    sublabel: "playbook updated" }

station_w: 160
station_h: 64
hub_w: 200
hub_h: 104
radius: 240
margin: 64
dark: false
```

**预算（硬性）：** **5–8 个站点加恰好一个中心。** 超过 8 个站点时，将主题拆分为概览循环图和一个或多个细节图。恰好一个中心——有两个中心的循环就是两张图。最多一个站点可设 `focal: true`；当没有编辑门槛需要强调时，允许为零。

站点顺序是语义性的。`stations[0]` 是顶部站点，后续条目顺时针排列。最后一个站点始终连接回站点 0；如果该返回不成立，请改用流程图。

---

## 2. 布局数学——确定性几何

使用 SVG 坐标，正 y 向下。设中心为 `C = (cx, cy)`，站点数为 `N`，站点环半径为 `R`，站点半尺寸为 `a = station_w/2`、`b = station_h/2`，中心半尺寸为 `A = hub_w/2`、`B = hub_h/2`。

### 2.1 站点中心

对于零索引站点 `k`：

```text
theta_k = -90deg + k * (360deg / N)
u_k     = (cos(theta_k), sin(theta_k))
P_k     = C + R * u_k

station_center_x(k) = cx + R * cos(theta_k)
station_center_y(k) = cy + R * sin(theta_k)
station_x(k)        = station_center_x(k) - station_w/2
station_y(k)        = station_center_y(k) - station_h/2
```

因此站点 0 位于顶部，`k` 增大时顺时针移动。计算理想几何后，将站点矩形舍入到最近的 4px 网格点；舍入成对站点时保持对称。环圆交点保留三位小数，确保每条弧都在同一圆上。

### 2.2 实线环流端点

环连接器从站点 `k` 到站点 `j = (k + 1) mod N`，作为站点圆上的 SVG 圆弧。每段使用相同的中心 `C`、半径 `R` 和顺时针扫描。站点框打断圆；连接器从圆离开源框的顺时针出口开始，到进入目标框的逆时针入口之前结束，使标记尖端落在目标描边上。

求站点 `k` 四条边上的圆/矩形交点。对于垂直边 `x = x_e`：

```text
y = cy +/- sqrt(R^2 - (x_e - cx)^2)
```

仅保留 `y` 位于该边范围内的候选点。对于水平边 `y = y_e`：

```text
x = cx +/- sqrt(R^2 - (y_e - cy)^2)
```

仅保留 `x` 位于该边范围内的候选点。两个幸存点按围绕 `C` 的归一化极角分类：

```text
q_entry(k) = circle/box intersection immediately before theta_k clockwise
q_exit(k)  = circle/box intersection immediately after  theta_k clockwise
```

发出目标端点前补偿标记尖端。使用规范标记（`refX=7`，多边形尖端在 `x=8`）和环描边宽度 `1.2`，`marker_overhang = 1.2`：

```text
phi_entry = atan2(q_entry(j).y - cy, q_entry(j).x - cx)
phi_end   = phi_entry - marker_overhang / R
q_end     = C + R * (cos(phi_end), sin(phi_end))

M q_exit(k).x q_exit(k).y
A R R 0 0 1 q_end.x q_end.y
```

大弧标志为 `0`，因为相邻站点间隙小于 180 度；在 SVG 坐标中顺时针运动时扫描标志始终为 `1`。箭头悬垂完成最后 1.2px 到 `q_entry(j)`，落在框边上而不穿过其描边。从站点 `N-1` 到站点 0 的闭合连接器使用相同公式。

循环图的环形圆弧是 SKILL.md §6 规则 1 的已记录类型特定例外，与 Medallion 的晋升弧遵循相同先例。循环图绝不在环中混入三次、直线或圆角正交段：六个可见间隙必须读作一个连续圆的片段。

### 2.3 虚线写回辐条端点

每条辐条从站点边缘向内指向中心。使用相同的射线/框交点公式，现在作用于径向向量 `u_k`：

```text
box_distance(v, half_w, half_h) = min(half_w / abs(v.x), half_h / abs(v.y))
                                        # ignore a term whose denominator is zero

d_station = box_distance(u_k, a, b)
d_hub     = box_distance(u_k, A, B)
marker_gap = 6                         # 4..8px; 6px canonical

spoke_start(k) = P_k - d_station * u_k
hub_edge(k)    = C   + d_hub     * u_k
spoke_end(k)   = C   + (d_hub + marker_gap) * u_k
```

因为箭头从站点指向 `C`，加上 `marker_gap` 使端点刚好在中心边界外。较浅的箭头在中心描边前停止，而不是与之碰撞。径向辐条是通用禁止斜直线连接器的类型特定例外；它们必须保持为真实半径，不得相互交叉，且只能接触其源站点和中心。

当站点子标签已命名写回时，标签可选。使用时遵循 `arrow-label` 角色，位于辐条一侧，并获得不透明 `paper` 遮罩，与描边保持可见的 6–10px 间隙。标注精选子集，而不是强行将六个标签塞入中心光晕。

### 2.4 ViewBox 尺寸

viewBox 必须包含完整站点矩形、外环曲线、箭头，以及至少 `margin` 的呼吸空间：

```text
left   <= cx - R - station_w/2 - margin
right  >= cx + R + station_w/2 + margin
top    <= cy - R - station_h/2 - margin
bottom >= cy + R + station_h/2 + margin

viewBox_w = right - left
viewBox_h = bottom - top
```

检查这些限制时，包含完整圆极值 `cx +/- R`、`cy +/- R` 以及站点边界和标记间隙。绝不要缩小画布直到站点描边、标记或环弧被裁剪。对于六站点规范示例，`viewBox="0 0 1040 680"`、`C=(520,340)`、`R=240`、站点尺寸 `160×64`、中心尺寸 `200×104` 留有充裕的外部间隙。

---

## 3. 视觉语法

| 元素 | 处理 |
|---|---|
| 站点 | 标准节点：`paper` 填充、`ink` 描边、`radius-md`；名称用 `node-name`，子标签用 `sublabel` |
| 中心 | 唯一的深色元素：`ink` 填充、`paper` 文字；略大于站点 |
| 焦点站点 | 最多一个：`accent-tint` 填充、`accent` 描边；站点名称可用 `accent` |
| 环流 | 站点圆上的圆形 `A R R 0 0 1` 弧，实线 `muted` 描边，目标处默认箭头；仅顺时针 |
| 写回辐条 | 降低强调的虚线 `soft` 描边，`stroke-dasharray="5,4"`，带 `soft` 箭头 |
| 辐条标签 | `arrow-label` 角色、`soft`、大写、paper 遮罩、与连接器保持 6–10px 间隙 |

按此顺序绘制：paper 或可选点网格 → 环箭头 → 虚线辐条 → 辐条标签遮罩和标签 → 站点框 → 中心 → 文字。节点遮罩微观连接器过冲，而每个预期端点仍落在边上。

中心不是第七个流程步骤。它是累积状态：记忆、标准、证据、策略或共享运营记录。其文案保持为一个名称加一个短子标签。

---

## 4. 连接器规则（强制）

SKILL.md §6 完全适用，除了两个循环图特定连接器原语：环形圆弧（§2.2）和直线径向辐条（§2.3）。与 Medallion 的晋升弧一样，这些为此图类型替代 §6 规则 1：

- 环箭头是同半径圆弧、实线、顺时针。每条路径使用 `A R R 0 0 1`；目标标记落在站点边上，没有连接器结束于中心点。
- 辐条为虚线且指向内。实线辐条会破坏运营流与写回之间的视觉区分。
- 标签使用不透明遮罩并保持可见的 6–10px 连接器间隙。绝不要将文字放在描边上。
- 任何环连接器或辐条不得与另一连接器重叠。环路径保持在中心外；辐条占据不同的径向路线。
- 当两条辐条必须离开同一站点边缘时，按 §6 公式扇出附着点，至少间隔 12px。正常循环图每个站点一条辐条；仅当语义无法合并时使用第二条。
- 如果环路线会穿过中心，增大 `R` 或拆分图表。不要将流穿过共享状态或替换为正交路线。

---

## 5. 深色变体——令牌交换

应用风格指南反转规则；不要发明第二套调色板。

| 角色 | 浅色 | 深色 |
|---|---|---|
| 画布和站点填充 | `paper` | 深色 `paper` |
| 主文字和站点描边 | `ink` | 反转 `ink` |
| 中心填充 / 中心文字 | `ink` / `paper` | 反转 `ink` / 深色 `paper` |
| 环流 | `muted` | 深色 `muted` |
| 写回辐条和标签 | `soft` | 深色 `soft` |
| 焦点填充 / 描边 | `accent-tint` / `accent` | 深色 `accent-tint` / 更亮的深色 `accent` |
| 规则线和点网格 | `rule` | 相同不透明度的反转 `rule` |

深色模式下语义关系不变：一个 `ink` 填充的中心、一个可选 `accent` 站点、中性实线环箭头、较浅的虚线写回。

---

## 6. 可复现性检查清单

1. 站点数为 5–8，中心数恰好为一。
2. 站点 0 位于 `-90deg`；其余按 `360/N` 等步顺时针。
3. 每条实线环箭头用 `A R R 0 0 1` 连接相邻站点，使用相同 `R`；最后一条返回第一条。
4. 每个环标记落在站点边上，而非其中心。
5. 每条虚线辐条从站点内边缘开始，在中心描边前 `marker_gap` 处停止。
6. 环连接器保持在中心外；辐条不交叉或重叠。
7. 最多一个站点使用 `accent-tint` + `accent`；仅中心使用深色 `ink` 填充。
8. 辐条标签（如有）使用 `arrow-label`、不透明遮罩和 6–10px 间隙。
9. viewBox 包含站点框、描边、曲线、标记和边距，无裁剪。

---

## 7. 反模式

| 反模式 | 为何失败 / 修正 |
|---|---|
| 两个中心 | 两个累积状态创建两个系统。画两张图。 |
| 实线辐条 | 它们看起来像主流程，扼杀虚线返回信号。使用虚线 `soft` 写回。 |
| 无理由的不均匀角度站点 | 环不再读作一个运营节奏。使用等 `360/N` 间距，除非有记录的阶段分组需要刻意间隙。 |
| 混合弧 + 正交环段 | 环变成圆角矩形。每段必须是同半径圆弧，使环读作一个连续圆。 |
| 连接器穿过中心 | 流与状态混淆。将环路由在外或增大半径。 |
| 多个站点使用强调色 | 编辑门槛消失。最多保留一个焦点站点。 |
| 超过 8 个站点 | 标签和辐条挤满中心。拆分为概览 + 细节。 |
| 从不真正返回的循环 | 那是排成圆形的流程图。使用流程图并显示真实终点。 |

---

## 8. 示例

- `assets/example-loop.html` — 最小浅色：六站点自我改进运营循环。
- `assets/example-loop-dark.html` — 深色令牌反转下的相同几何。
- `assets/example-loop-full.html` — 编辑页面，含旗舰循环、三张摘要卡片和版权页。