# DP 集成

**最适用于：** 数据平台的集成拓扑——哪些源系统接入、哪些消费端接出、各自使用什么协议。以中心辐射布局包裹在显式的 **数据平台** 层中；无时间/阶段轴。

当问题是*"这个平台暴露了哪些接口，通过什么线路？"*而非*"数据如何分阶段流动？"*时使用。

此类型是**参数化**的——与 `type-high-level.md` 一样，每个坐标都从一个小型输入 Schema 推导。相同输入两次生成必须产出视觉完全一致的 SVG。

---

## 1. 输入——参数契约

```yaml
sources:                            # 左列，0..6 个节点
  - { name: "Databases",  type: "db",        subtitle: "SQL · MariaDB",
      connects_to: [{to: "NiFi", label: "JDBC"},
                    {to: "Trino", label: "FEDERATE", style: "federated"}] }
  - { name: "SFTP drops", type: "sftp",      subtitle: "scheduled pulls",
      connects_to: [{to: "NiFi", label: "SFTP"}] }
  - { name: "Email",      type: "mail",      subtitle: "IMAP attachments",
      connects_to: [{to: "NiFi", label: "IMAP"}] }
  - { name: "IBM legacy", type: "mainframe", subtitle: "file export",
      connects_to: [{to: "NiFi", label: "FILE"}] }

platform:
  name: "DATA PLATFORM"             # 区域标签（纸色遮罩顶部边框）
  rows:                             # 从上到下排序；每项为 bar 或 row
    - { kind: bar, name: "Trino",   icon: trino,   subtitle: "federated query · push-down",
        role: "SQL", focal: true }
    - { kind: row, nodes: [
        { name: "Apache NiFi",  icon: nifi,    role: "INGEST",   subtitle: "flow-based ETL" },
        { name: "MinIO",        icon: minio,   role: "STORE",    subtitle: "S3 object store · medallion", focal: true },
        { name: "JupyterLab",   icon: jupyter, role: "NOTEBOOK", subtitle: "Python · R · pandas" }
      ]}
    - { kind: bar, name: "Apache Airflow", icon: airflow,
        subtitle: "scheduler · DAG triggers · backfill", role: "DAG" }

consumers:                          # 右列，0..6 个节点
  - { name: "Desktop apps",   type: "monitor", subtitle: "SPSS · SAS · Stata",
      connects_from: [{from: "Trino", label: "ODBC"}] }
  - { name: "BI & reports",   type: "chart",   subtitle: "Tableau · Power BI",
      connects_from: [{from: "Trino", label: "JDBC"}] }
  - { name: "Public website", type: "globe",   subtitle: "NatStat portal",
      connects_from: [{from: "Trino", label: "HTTPS"}] }
  - { name: "API gateway",    type: "api",     subtitle: "3rd-party / OAuth2",
      connects_from: [{from: "Trino", label: "REST"}] }

footer:                             # 0..N 个横切栏，堆叠在区域下方（全画布宽度）
  - { name: "Active Directory", icon: key,        subtitle: "LDAP · SSO · group RBAC",
      color: "#b85450" }            # 染红以标记安全关注点
  # 额外 footer 节点（Observability、Backup 等）堆叠在此项下方

internal_connections:               # 显式的平台组件边
  - { from: "NiFi",        to: "MinIO",      style: "primary",   label: "WRITE" }
  - { from: "MinIO",       to: "JupyterLab", style: "secondary", label: "READ"  }
  - { from: "MinIO",       to: "Trino",      style: "secondary" }
  - { from: "JupyterLab",  to: "Trino",      style: "secondary", dashed: true }
  - { from: "Airflow",     to: ["Apache NiFi", "MinIO", "JupyterLab"], style: "trigger" }

focal_accent: accent                # 所有焦点组件共用一个颜色；默认为 `accent` 角色，
                                    # 或用显式 "#hex" 覆盖
dark: false
```

**`platform.rows` 的保留 `kind` 值：**
- `bar` — 全区域宽度条带。默认高度 44 px（焦点条为 56 px）。必填字段：`name`、`icon`。可选：`subtitle`、`role`、`color`、`focal`。
- `row` — N 个节点在区域宽度内均匀分布。必填字段：`nodes` 列表。每个节点有 `name`、`icon`，可选 `role`、`subtitle`、`color`、`focal`。

**源/消费端 `type` 值** → 图标映射（扩展 `references/primitive-icons.md`）：
- `db` → 圆柱体，`sftp` → 带箭头文件夹，`mail` → 信封，`mainframe` → 带通风口服务器
- `monitor` → 桌面屏幕，`chart` → 柱状图，`globe` → 地球，`api` → 花括号
- `key` → 钥匙 + 环（身份 / IDP）
- `primitive-icons.md` 中任何显式图标名也可接受。

**逐组件 `color: "#hex"`** 在任何节点、条或 footer 条目上均可选。见 §4。

---

## 2. 布局公式——确定性几何

```
# 画布
viewBox_w        = 1200
n_sources        = len(sources)
n_consumers      = len(consumers)
n_footer         = len(footer)

# 侧列（源在左，消费端在右）
col_top          = 92
col_node_h       = 64
col_gap          = 24                    # 步长 = col_node_h + col_gap = 88
col_h_min        = 336                   # 默认容纳 4 个源（4 * 88 - 24）
col_h            = max(col_h_min, max(n_sources, n_consumers) * 88 - 24)
left_x           = 40
left_w           = 160
right_x          = 1000
right_w          = 160
col_node_y(k)    = col_top + k * 88
col_node_cy(k)   = col_node_y(k) + col_node_h/2     # 默认 124, 212, 300, 388

# 平台区域
zone_x           = 260
zone_w           = 696
zone_y           = 72
zone_h           = col_h                            # 区域始终与列高一致
zone_cx          = zone_x + zone_w/2                # 608
zone_pad_x       = 16                               # 条的内侧左右内边距
zone_label_y     = zone_y + 3                       # 纸色遮罩标签横跨顶部边框

# Footer 条（区域下方——每个横切关注点是一条全宽条）
footer_top       = zone_y + zone_h + 52             # 区域下方 52-px 间距
footer_bar_h     = 56
footer_bar_x     = 40                               # 与源列左边缘对齐
footer_bar_w     = viewBox_w - 80                   # = 1120——从源列左到消费端列右
footer_gap       = 8
footer_y(k)      = footer_top + k * (footer_bar_h + footer_gap)
footer_bottom    = footer_top + n_footer * (footer_bar_h + footer_gap) - footer_gap

viewBox_h        = max(600, footer_bottom + 84)     # 84 预留给图例

# 区域内 platform.rows 分配
bar_h_focal      = 56
bar_h_default    = 44
row_h            = 72
row_gap          = 16
```

### 2.1 行放置（游标算法）

从上到下分配每个 `platform.rows` 条目。单个 `row`（或 N>1 时的第一个 row）锚定到侧列第 2 行，使其连接线保持水平：

```
primary_row_idx  = platform.rows 中第一个 kind=row 的索引
primary_row_top  = col_node_y(1) - (row_h - col_node_h)/2     # 默认 176
                                                              # 4-px 微调使 cy 与侧列第 2 行对齐

# 放置 primary 上方的行
y = primary_row_top
for entry in platform.rows[:primary_row_idx] reversed:
    y -= row_gap
    entry.h     = bar_h_focal if (entry.kind == bar and entry.focal) else bar_h_default
    y          -= entry.h
    entry.y_top = y                                            # Trino 条落在 y=104

# 放置 primary 行
platform.rows[primary_row_idx].y_top = primary_row_top         # NiFi/MinIO/Jupyter 在 y=176
platform.rows[primary_row_idx].h     = row_h

# 放置 primary 下方的行
y = primary_row_top + row_h
for entry in platform.rows[primary_row_idx+1:]:
    y          += row_gap
    entry.y_top = y
    entry.h     = bar_h_focal if (entry.kind == bar and entry.focal) else bar_h_default
    y          += entry.h

# 约束：y <= zone_y + zone_h
```

这为标准形状（顶条 / 3 节点行 / 底条）产出规范布局：Trino 在 `y=104 h=56`，primary 行在 `y=176 h=72`，Airflow 在 `y=324 h=44`。Airflow 底部锚点在 y=368（距区域底部 y=408 有 40-px 空隙）。**注意**：规范布局中 primary 行底部（y=248）与 Airflow 顶部（y=324）之间有 76-px 间隙。该间隙是有意的——Airflow 视觉上与源/消费端第 4 行（cy=388）处于同一 y 带，因此读作底部侧列行的同级。

### 2.2 `row` 条目内的节点放置

```
N            = len(row.nodes)
node_w       = (zone_w - 2*zone_pad_x - (N-1) * 16) / N
node_x(j)    = zone_x + zone_pad_x + j * (node_w + 16)
node_cx(j)   = node_x(j) + node_w/2
```

规范 3 节点行：`node_w = (696 - 32 - 32) / 3 = 210.67`。随附示例使用固定 `node_w=160` 与自定义 x 位置（`288, 480, 672`），使每个节点的 `cx` 对齐到列以便连接：368、560、752。**两种布局均有效**；上述公式是新图的默认值。任何偏差需在渲染的 SVG 中以注释记录。

### 2.3 条（全区域宽度）放置

```
bar_x      = zone_x + zone_pad_x         # 276
bar_w      = zone_w - 2*zone_pad_x       # 664
bar_cx     = zone_cx                     # 608
```

条横跨全区域宽度减去每侧 16-px 内边距。标记 `focal: true` 的条使用 `bar_h_focal=56` 与强调样式（填充 `rgba(focal_accent, 0.08)`，描边 `focal_accent`）。非焦点条使用 `bar_h_default=44` 与柔和样式（填充 `ink @ 0.05`，描边 `ink @ 0.32`）。

### 2.4 源 / 消费端放置（侧列）

```
source_y(k)       = col_top + k * 88            # 92, 180, 268, 356, …
source_cy(k)      = source_y(k) + col_node_h/2  # 124, 212, 300, 388, …
consumer_y(k)     = source_y(k)                 # 镜像
consumer_cy(k)    = source_cy(k)
```

所有侧列节点使用固定 `w=160 h=64`。相同填充/描边模式：填充 `muted @ 0.06`，描边 `soft`，描边宽度 1。

---

## 3. 连接线规则（强制）

五种样式，绑定拓扑。不要让用户覆盖接触焦点、源自条或 Trino → 消费端边的样式——这些由规则固定。

| `style` | 描边 | 宽度 | 虚线 | 标记 | 何时必需 |
|---|---|---|---|---|---|
| `primary` | `focal_accent`（默认 `accent`） | 1.4 | — | `arrow-focal` | 每个端点为 `focal: true` 组件的边。以及每条 Trino → 消费端边（服务流规则）。 |
| `secondary` | `muted` | 1.2 | — | `arrow` | 内部平台组件边及不接触焦点的源 → 平台边的默认值。 |
| `federated` | `link` | 1.0 | `4,3` | `arrow-link` | 联邦查询（如源 DB → Trino）。 |
| `trigger` | `muted` | 1.0 | `4,3` | `arrow` | 每条源自 `kind: bar` 组件的边（Airflow 下落）。无标签。 |
| `auth` | `accent` | 1.2 | `5,4` | `arrow-accent` | 每条从 footer 节点向上到区域底边的边。**绝不指向具体组件。** |

**Defs 块**（必需，恰好六个标记）：

```svg
<defs>
  <marker id="arrow"        markerWidth="8" markerHeight="6" refX="7" refY="3"   orient="auto"><polygon points="0 0, 8 3, 0 6" fill="{muted}"/></marker>
  <marker id="arrow-accent" markerWidth="8" markerHeight="6" refX="7" refY="3"   orient="auto"><polygon points="0 0, 8 3, 0 6" fill="{accent}"/></marker>
  <marker id="arrow-focal"  markerWidth="8" markerHeight="6" refX="7" refY="3"   orient="auto"><polygon points="0 0, 8 3, 0 6" fill="{focal_accent}"/></marker>
  <marker id="arrow-link"   markerWidth="8" markerHeight="6" refX="7" refY="3"   orient="auto"><polygon points="0 0, 8 3, 0 6" fill="{link}"/></marker>
  <marker id="arrow-sm"     markerWidth="6" markerHeight="5" refX="5" refY="2.5" orient="auto"><polygon points="0 0, 6 2.5, 0 5" fill="{muted}"/></marker>
  <marker id="arrow-dim"    markerWidth="8" markerHeight="6" refX="7" refY="3"   orient="auto"><polygon points="0 0, 8 3, 0 6" fill="{ink @ 0.45}"/></marker>
</defs>
```

### 3.1 出口 / 入口侧（不可协商）

| 边类型 | 源出口侧 | 目标入口侧 |
|---|---|---|
| 源 → 平台组件 | 源的**右侧** | 目标的**左侧** |
| 平台 → 平台（同行） | **右侧** | **左侧** |
| 条 → 行节点（垂直下落） | 条在 `node_cx(target)` 处的**底部** | 目标的**顶部** |
| 平台 → 消费端 | 源平台组件的**右侧** | 消费端的**左侧** |
| Footer → 区域 | footer 的**顶部**（在 `footer_auth_x(k)` 处） | 区域底边 `y = zone_y + zone_h` |
| Footer → 组件（任何具体组件） | **禁止** |

### 3.2 路由

- 正交折线，最多两个弯；每个拐角用 Q-bezier `r=8`。
- **扇出错位：** 当一个节点向同侧 N 个目标扇出时，按索引将出口 y 错位 ±4 px 以免箭头重叠（如 Trino → 4 个消费端出口在 y=124, 132, 140, 148）。垂直段在区域边缘与消费端列之间的走廊中运行，同样 y 错位。
- **Z 序：** 所有连接线在任何 rect **之前**绘制（使节点填充遮罩线端）。
- **标记：** 每个 `<line>` / `<path>` 恰好一个 `marker-end`。绝不用 `marker-start`。
- **标签：** 每条 `primary`、`secondary`、`federated`、`auth` 边获得协议标签（`arrow-label` 角色，8 px，纸色填充 rect 遮罩，描边上方留 6–10 px 空隙）。`trigger` 边无标签。

### 3.3 Footer → 区域主干

N=1 个 footer 时：单条垂直线在 `