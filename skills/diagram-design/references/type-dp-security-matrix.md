# DP 安全矩阵

**最适用于：** 记录数据平台中按角色 / 按组件的访问权限——一张网格，每行是一个平台组件（Keycloak、MinIO 桶、Trino catalog、JupyterHub、NiFi……），每列是一个角色 / AD 组（数据管理员、数据工程师、数据科学家、数据消费者……）。每个交叉单元格填入权限值（Admin / Full / R/W / Read / SELECT / Login / No access），并用与权限级别对应的视觉分类呈现。可将一个单元格标记为焦点，以突出关键访问规则（例如"数据消费者只能对聚合 catalog 执行 `SELECT`——唯一的消费者访问权限"）。

当利益相关方需要审计平台上*谁能做什么*时使用。若问题在于*谁能与什么通信*（拓扑/协议）而非*谁能写/读什么*（权限），请优先使用 **DP 集成**。

此类型是**参数化**的——§1 的输入 Schema 通过 §2 的公式驱动每个坐标。规则形态与 `type-medallion.md` / `type-process.md` / `type-data-flow.md` 一致，因此焦点规则、颜色覆盖、深色模式和可复现性检查清单在各类型间读法相同。

---

## 1. 输入——参数契约

```yaml
title:    "Platform Access Matrix"
subtitle: "Four canonical groups × platform components"

roles:                                  # 2..6 columns, ordered left → right
  - { name: "Data Administrators", code: "DL-DataAdmins"      }
  - { name: "Data Engineers",      code: "DL-DataEngineers"   }
  - { name: "Data Scientists",     code: "DL-DataScientists"  }
  - { name: "Data Consumers",      code: "DL-DataConsumers"   }

components:                             # 2..14 rows, ordered top → bottom
  - { name: "Keycloak",                          hint: "SSO" }   # `hint` = right-aligned aside in label cell
  - { name: "MinIO · raw bucket" }
  - { name: "MinIO · anon · staging · agg" }
  - { name: "Trino · raw catalog" }
  - { name: "Trino · anon-staging" }
  - { name: "Trino · aggregated" }
  - { name: "JupyterHub" }
  - { name: "NiFi" }

cells:                                  # explicit (row, col) entries; omitted → defaults to "none"
  # value = displayed text (free-form)
  # level = visual category: full | rw | read | none  (closed vocabulary, drives styling)
  # focal: true (max 1)            — overrides level to focal styling
  # sub: "second-line text"        — used inside focal cell
  # color: "#hex"                  — optional per-cell color override (§4)
  - { row: 0, col: 0, value: "Admin", level: "full" }
  - { row: 0, col: 1, value: "Login", level: "read" }
  - { row: 0, col: 2, value: "Login", level: "read" }
  - { row: 0, col: 3, value: "Login", level: "read" }

  - { row: 1, col: 0, value: "Full",       level: "full" }
  - { row: 1, col: 1, value: "R/W",        level: "rw"   }
  - { row: 1, col: 2, value: "No access",  level: "none" }
  - { row: 1, col: 3, value: "No access",  level: "none" }

  # ... rows 2..4 follow the same pattern ...

  - { row: 5, col: 0, value: "Full",       level: "full" }
  - { row: 5, col: 1, value: "R/W",        level: "rw"   }
  - { row: 5, col: 2, value: "SELECT",     level: "read" }
  - { row: 5, col: 3, value: "SELECT only", sub: "sole consumer access", focal: true }

  # ... rows 6..7 ...

none_label: "No access"                 # default text rendered when a cell is omitted
dark: false
```

**保留字段语义：**
- `roles[j].name` — 主角色标签（`node-name` 角色，11px，墨色横幅上的白色文字）
- `roles[j].code` — 次级 AD 组标识符（`sublabel` 角色，白色文字，不透明度 0.85）
- `components[i].hint` — 标签单元格中可选的右对齐 `sublabel` 文本（例如 `"SSO"`、`"S3 API"`）
- `cells[k].level` — 封闭词汇 `full | rw | read | none`。按 §2.4 驱动填充/描边/文字颜色。
- `cells[k].value` — 自由格式显示文本。领域专用标签（`"R/W"`、`"SELECT"`、`"Login"`）无需发明新级别即可使用。
- `cells[k].focal: true` — 恰好**一个**单元格可声明此项。将 `level` 覆盖为焦点样式。
- `cells[k].sub` — 可选的第二行文本（与焦点配合使用）。以 `sublabel` 角色在 8px 下渲染于主值下方。
- `cells[k].color: "#hex"` — 可选的按单元格颜色覆盖（§4）。

---

## 2. 布局公式——确定性几何

```
# Constants
left_pad         = 12
right_pad        = 48
comp_col_w       = 208
comp_role_gap    = 12
role_col_w       = 148
role_col_gap     = 16
header_h         = 52
row_h            = 36
row_stride       = 40

# Counts
n_roles          = len(roles)        # 2..6
n_components     = len(components)   # 2..14

# Canvas
viewBox_w        = left_pad + comp_col_w + comp_role_gap
                   + n_roles * role_col_w + (n_roles - 1) * role_col_gap
                   + right_pad
                   # 4 roles → 12 + 208 + 12 + 592 + 48 + 48 = 920

header_y         = 72
row_y(k)         = 140 + k * row_stride                  # 140, 180, 220, ...
rows_bottom      = row_y(n_components - 1) + row_h       # 8 rows → 456
legend_y_top     = rows_bottom + 20                      # 476 for 8-row canonical
viewBox_h        = legend_y_top + 44                     # 520 for 8-row canonical

# Column positions
comp_col_x       = left_pad                                                       # 12
role_col_x(j)    = left_pad + comp_col_w + comp_role_gap
                   + j * (role_col_w + role_col_gap)
                                                                                  # 232, 396, 560, 724
role_col_cx(j)   = role_col_x(j) + role_col_w / 2                                 # 306, 470, 634, 798
```

### 2.1 背景

整个 viewBox 使用纯色纸张填充。无点阵图案。

### 2.2 表头行（`y = 72, h = 52`）

**组件列表头单元格：**
- 矩形：`(comp_col_x, header_y, comp_col_w, header_h)`，填充白色，描边 `ink @ 0.12` 0.8，`rx=6`
- 两行标签居中于 `(comp_col_x + comp_col_w/2, header_y+24)` 和 `(…, header_y+40)`：
  - 第 1 行：`"Component"` — `node-name` 角色，11px，墨色
  - 第 2 行：`"vs. AD group"` — `sublabel` 角色，柔和色

**角色横幅（每个角色一个）：**
- 矩形：`(role_col_x(j), header_y, role_col_w, header_h)`，填充 `ink`，`rx=6`
- 两行标签居中：
  - 第 1 行位于 `y=92`：`roles[j].name` — `node-name` 角色，11px，白色
  - 第 2 行位于 `y=108`：`roles[j].code` — `sublabel` 角色，白色，不透明度 0.85

### 2.3 数据行（`y = row_y(k), h = 36`）

**组件标签单元格：**
- 矩形：`(comp_col_x, row_y(k), comp_col_w, row_h)`，填充白色，描边 `ink @ 0.12` 0.8，`rx=4`
- 名称位于 `(comp_col_x + 12, row_y(k) + 22)`：`node-name` 角色，11px，墨色，左对齐
- 提示（如有）位于 `(comp_col_x + comp_col_w − 12, row_y(k) + 22)`：`sublabel` 角色，柔和色，右对齐

**值单元格（每个角色 × 组件一个）：**
- 矩形：`(role_col_x(j), row_y(k), role_col_w, row_h)`，`rx=4`，描边 `ink @ 0.12` 0.6
- 填充和文字颜色取决于 `level`（或焦点标志）——见 §2.4
- 值文本居中于 `(role_col_cx(j), row_y(k) + 22)`：`node-name` 角色，10px
- 焦点单元格使用略高的主文本位于 `y=18`，子行位于 `y=30`（`sublabel` 角色，8px）

### 2.4 单元格样式表

| `level` | 填充 | 描边 | 文字颜色 | 文字字重 |
|---|---|---|---|---|
| `full` | `ink @ 0.08` | `ink @ 0.12` | `ink` | 600 |
| `rw` | `#FFFFFF` | `ink @ 0.12` | `ink` | 400 |
| `read` | `muted @ 0.08` | `ink @ 0.12` | `muted` | 400 |
| `none` | `paper` | `ink @ 0.12` | `soft` | 400 |
| **focal** | `accent @ 0.07` | `accent` (1.4) | `accent` | 600 |

焦点单元格可携带第二行（`sub:`），以 `accent` 渲染，`sublabel` 角色，8px，不透明度 0.85。

### 2.5 图例（`y_top = legend_y_top, h ≈ 30`）

在 `legend_y_top` 处有细线分隔符。分隔符下方是一行样式色块及其标签——仅图中实际使用的样式出现在图例中。

- "LEGEND" 眉标位于 `(left_pad, legend_y_top + 20)`：`eyebrow` 角色，柔和色，字距 0.14em
- 每个样式：色块矩形（14×12 `rx=2`）后跟 `sublabel` 角色标签
- 各项 x 位置从左到右排列，步长约 120px；仅当 `n_roles ≥ 6` 时图例换行到第二视觉行（否则单行容纳）

---

## 3. 单元格，而非连接线

矩阵图**没有连接线**——单元格之间没有箭头，没有流线。图中的信息完全在单元格内容 + 单元格样式中。唯一"类似连接线"的元素是焦点单元格的强调色边框，它在视觉上"标注"特定交叉点。

单元格**不发出边**。不要添加指向单元格或单元格之间的箭头——它们属于其他图表类型。

---

## 4. 颜色覆盖

三个独立的覆盖轴——按单元格、按组件（行）、按角色（列）。全部可选，全部使用相同的 `color: "#hex"` 字段，全部取自相同的推荐调色板。与 `type-high-level.md` §3.4、`type-process.md` §4、`type-medallion.md` §4 一致。

### 4.1 按单元格 `color`

为特定交叉单元格着色。应用于：

| 元素 | 浅色 | 深色 |
|---|---|---|
| 单元格填充 | `rgba(C, 0.08)` | `rgba(C_light, 0.12)` |
| 单元格描边 | `rgba(C, 0.45)` 宽度 1.0 | `rgba(C_light, 0.55)` 宽度 1.0 |
| 值文本 | `C` | `C_light` |
| 子文本（如有） | `rgba(C, 0.85)` | `rgba(C_light, 0.95)` |

`C_light` = 同一十六进制色为深色模式对比度提亮约 15%。

### 4.2 按组件 `color`（`components[i].color`）

为该行的**标签单元格**（左列）着色。该行的数据单元格保持各自的 `level` 样式——行颜色标记*此组件是什么*，而非*其中有哪些权限*。

| 元素 | 浅色 | 深色 |
|---|---|---|
| 标签单元格填充 | `rgba(C, 0.06)` | `rgba(C_light, 0.10)` |
| 标签单元格描边 | `rgba(C, 0.45)` 宽度 0.8 | `rgba(C_light, 0.55)` 宽度 0.8 |
| 组件名称 | `C` | `C_light` |
| 提示文本 | 不变（柔和色） | 不变（柔和色） |

### 4.3 按角色 `color`（`roles[j].color`）

仅为**列横幅**（顶行）着色。下方单元格保持各自的 `level` 样式。用所选十六进制色替换默认深蓝横幅填充。

| 元素 | 浅色与深色（横幅在两种模式下相同） |
|---|---|
| 横幅填充 | `C` |
| 角色名称 + 代码文本 | 若 `C` 为深色（亮度 ≤ 0.5）则 `#FFFFFF`，否则 `ink` |

若选择中等亮度的十六进制色（例如黄色 `#c9a23a`），文本会自动翻转为墨色以保证对比度。可配对 `roles[j].text_color: "#hex"` 覆盖此自动选择。

### 4.4 规则

- **焦点单元格优先。** 焦点单元格忽略 `color` 覆盖——始终使用强调色。
- **按单元格 `color` 覆盖该单元格的 `level` 样式。**
- **按组件 / 按角色覆盖有作用域：** 组件 → 仅行标签；角色 → 仅横幅。它们**不会**扩散到矩阵主体。要标记特定交叉点，请使用按单元格。
- **上限：** 每张图自定义着色实体总数 ≤ 5（合并单元格 + 组件 + 角色）。超过 5 个，矩阵会读作彩色噪声——拆分为多张图或重新考虑哪种颜色承载哪种关注点。

### 4.5 推荐调色板（与其他参数化类型相同）

- `#b85450` 锈红——安全提权 / 紧急访问 / SoX 标记
- `#5a7d9a` 石板蓝——质量 / 监控 / 可观测性门禁
- `#7a8c47` 橄榄绿——已批准 / 治理通过 / 可发布
- `#c9a23a` 暖黄——工作区 / 沙箱 / 数据科学家区域
- `#8c6d3f` 暖棕——归档 / 冷 / 灾难恢复

---

## 5. 焦点规则

每张图恰好**一个**焦点单元格（或零个）。焦点单元格：
- 使用焦点样式（强调色填充 + 强调色描边 1.4 + 强调色粗体文本）
- 可携带两行内容：主 `value` 位于 `y = row_y(k) + 18`，`sub` 位于 `y = row_y(k) + 30`
- 标注该图的核心安全主张——*那一条*使此平台姿态区别于通用权限表的访问规则

若声明零个或 >1 个 `focal: true` 单元格，停止并询问用户。

---

## 6. 深色模式

| 令牌 | 浅色 | 深色 |
|---|---|---|
| 纸张 | `paper` | `ink` |
| 墨色 | `ink` | `paper` |
| 柔和色 | `muted` | `soft` |
| 软色（无访问文本） | `soft` | `muted` |
| 强调色 | `accent` | `accent` |
| 角色横幅填充 | `ink` | `ink` |
| 表头 / 行描边 | `ink @ 0.12` | `paper @ 0.18` |
| Full / Admin 填充 | `ink @ 0.08` | `paper @ 0.10` |
| R/W 填充 | `#FFFFFF` | `paper @ 0.06` |
| Read 填充 | `muted @ 0.08` | `soft @ 0.12` |
| 无访问填充 | `paper` | `paper @ 0.02` |
| 焦点填充 | `accent @ 0.07` | `accent @ 0.12` |
| 焦点描边 | `accent` | `accent` |
| 自定义组件颜色 | `C` | `C_light