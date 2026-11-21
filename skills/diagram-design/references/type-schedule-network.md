# 进度网络图

**最适用于：** 判断哪条前置链决定完工，以及松弛量在哪里。
当提供任务工期和完成-开始依赖时，使用节点活动图（activity-on-node）方框。
日期和日历重叠用 [甘特图](type-gantt.md)，无日期的包/服务依赖和循环用
[依赖图](type-dependency.md)。进度网络图的方框网格承载计算出的时间，而非扇入。

## 输入与计算

初始契约是一个连通的 DAG，包含 2–8 个任务、最多 12 条有向链接和五个前置层级。
工期为正小数，最多九位整数和六位小数；显式指定一个 1–8 个小写字母的单位。
不支持日历、资源约束、截止日期、滞后/提前、概率性 PERT 估算或零工期里程碑。
遇到这些应拒绝，而非猜测。
任务名称最多 18 个 ASCII 字母/数字/空格/连字符；视图过密时拆分，而非静默缩写证据。

时间从零开始。对每个任务：

- `ES = max(前驱的 EF)`，起始任务为 0；`EF = ES + duration`。
- 项目完工为终端 EF 的最大值。
- `LF = min(后继的 LS)`，末端任务为项目完工；`LS = LF − duration`。
- 总浮动 `TF = LS − ES`。所有且仅有零浮动任务为关键任务。
- 一条边为关键边，当且仅当两端均为关键任务且
  `EF(源) = ES(目标)`。关键任务之间的捷径不一定是关键边。保留所有并列的关键分支，而非仅一条路径。

`scripts/verify-schedule-network.py` 用精确十进制算术重新计算这些值。它校验所给图的一致性，
而非工期是否可信、依赖是否完整或真实项目是否可行。

## 布局语法

使用可访问的 SVG，`viewBox="0 0 1200 H"`，H 在 368 到 1248 之间，采用示例所示的共享静态页面外壳。
同一前置层级的任务共享 x；层级为最长前驱链，从左到右递增。
层级间距至少为方框宽度加 40px。允许多个起点/终点。

任务组和前置组必须是根 SVG 的直接子元素。每个任务有一个纸质矩形，位于其组内首位：
宽度 192–240px（视图中一致），高度 176px，`rx="4"`。文本使用显式 house ink 和
`Geist Mono, monospace`。重复的带标签进度网格为：

| 字段 | 文本 | 相对任务原点的位置 | 字号 |
|---|---|---|---|
| name | `A: Scope` | 16,24 | 12 |
| duration | `DUR 2 days` | 16,48 | 12 |
| es / ef | `ES 0` / `EF 2` | 16,76 / width÷2+8,76 | 12 |
| ls / lf | `LS 0` / `LF 2` | 16,104 / width÷2+8,104 | 12 |
| tf | `TF 0` | 16,132 | 12 |
| status | `CRITICAL` 或 `FLOAT` | 16,156 | 12 |

不要向绑定的文本节点添加子元素。值必须适配有界单元格；
不得为容纳声明而缩小或取整。关键方框使用 2px ink 边框；其他为 1px ink。
关键箭头使用 2px ink，其他为 1px muted。这样可标识整个关键集，而无需为每个任务花费强调色。
保留正常的强调色预算用于页面层级；颜色不是唯一编码。

链接连接到源的右边缘和目标的左边缘，距角至少 16px。
扇出端口至少间隔 12px。使用显式绝对 M/H/V/L 路径，
垂直 8px 圆角拐弯用 Q，并避开任务内部。轴在目标前 12px 结束。
其开放箭头点为 `(tipX−8,tipY−6)`、`(tipX,tipY)`、`(tipX−8,tipY+6)`；尖端落在目标边框上。
进度网络图检查器在本地校验此几何，包括垂直出发/到达、端口间距以及无边框重叠、交叉或堆叠轴。
通用几何门禁仍因其其他布局检查而必需；其基于标记的箭头扫描器不认领这些开放箭头组。

## 机器可读与打印绑定

```svg
<svg viewBox="0 0 1200 720" role="img" aria-labelledby="schedule-title schedule-desc"
     data-diagram-type="schedule-network" data-time-unit="days"
     data-project-duration="9" data-schedule-origin="0">
  <!-- Resolving title/desc and full-paper backdrop precede the marks. -->
  <g data-task-id="A" data-task-name="Scope" data-duration="2"
     data-critical="true" data-rank="0" data-diagram-role="task">
    <!-- One paper rectangle, then eight individually bound text nodes. -->
    <text data-schedule-field="es" x="64" y="316" fill="#2d3142"
          font-size="12" font-family="Geist Mono, monospace">ES 0</text>
  </g>
</svg>
```

该片段仅说明绑定，并非完整有效页面。上述八个字段每个任务各需一次，
`data-schedule-field` 等于字段名。ID 为唯一的 1–6 个字母/数字/连字符的大写标识符，
以字母开头。每条链接是一个 `g`，带 `data-schedule-link="finish-to-start"`、
`data-from`、`data-to`、重新计算的 `data-critical="true|false"` 和
`data-diagram-role="precedence"`，恰好包含轴和开放箭头。

需要三个可见的根级文本绑定：

- `data-schedule-summary="finish"`：`PROJECT FINISH 9 days`。
- `data-schedule-summary="assumptions"`：
  `ILLUSTRATIVE SCHEDULE · days · ORIGIN 0 · FINISH-TO-START · ZERO LAG`。
- `data-schedule-summary="scale"`：
  `Task widths and spacing are not proportional to time.`

完工摘要位于 48,48，16px 等宽字体；假设位于 48,660，比例说明位于 48,688，12px 等宽字体。
三者均保持起点锚定、使用显式 house ink、避开所有任务方框并位于视口内。
其他未绑定的 SVG 文本将被拒绝。项目完工允许十位整数，以容纳各任务工期之和。

替换所给单位和重新计算的完工值。任务宽度和间距从不编码经过时间；没有时间轴。
任务的 TF 是总浮动，不是自由浮动。示例工期为示意，不是实测项目计划。

## 校验边界

运行 `python3 scripts/verify-schedule-network.py --all` 和
`python3 scripts/test-verify-schedule-network.py`。通用皮肤、可访问性、
渲染和几何门禁仍然适用。新检查器仅认领进度网络图文件；同类视觉类型保留各自检查。

任务边框描边必须保持可见，包括其有效描边不透明度。进度网络图子集没有独立 `<line>` 标记；
每条前置链接仅使用两条显式类型化的箭头路径。不得用额外线条覆盖摘要或任务。

有界静态子集拒绝重复属性、SVG CSS/class/内联样式覆盖、变换、隐藏/淡化内容、裁剪、遮罩、动画、嵌套 SVG
和带命名空间前缀的标签
以及不支持的调度元数据。使用现有示例页面外壳；这有意不是通用浏览器 CSS 求值器。
圆角轴独立检查，然后其正交控制外壳由未更改的共享可见性检查器使用。
显示文本、项目完工、关键状态和命名箭头端点必须与重新计算值匹配。
这些绑定 SVG 字段之外的任意 HTML 散文以及输入估算的真实性不在认证范围内。

## 反模式

- 将通用依赖图称为关键路径，却没有工期/浮动单元格。
- 隐藏值正确而可见标签错误。
- 将关键任务之间的每条边都视为关键边，或隐藏并列路径。
- 在没有实际日历规则的情况下从经过工期推导日历日期。
- 伪时间轴、成比例的任务方框宽度或超出预算的数据。
- 混淆总浮动与自由浮动，或将正工期任务与里程碑混淆。

## 示例

- `assets/example-schedule-network.html` — 极简浅色；完工 9 天，C 浮动 1。
- `assets/example-schedule-network-dark.html` — 同一任务图，深色纸张。
- `assets/example-schedule-network-full.html` — 同一图，附阅读说明。