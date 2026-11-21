# 步骤

**最适合：** 一段简短、有序的阶段序列，顺序本身就是核心主张，每个阶段都需要一个编号、一个紧凑的视觉提示、一个标题和一句简短说明。适用于方法、操作手册、入门路径、发布清单和“工作原理”说明。

当间距编码真实经过时间时优先用 **Timeline**，当路线有分支时用 **Flowchart**，当归属和交接重要时用 **Swimlane**，当每个阶段必须暴露执行者、工具或输入/输出载荷时用 **Process**。Steps 只有一条轨道，无分支、无时间刻度、无执行者泳道。

---

## 1. 输入

```yaml
steps:                         # 3..7, left to right
  - number: "01"
    title: "Frame"
    description: ["Define the decision", "and its success signal"]
    icon: file                 # optional; from primitive-icons.md
  - number: "02"
    title: "Research"
    description: ["Gather evidence from", "customers and operators"]
    icon: users
  - number: "03"
    title: "Synthesize"
    description: ["Turn observations into", "one testable direction"]
    icon: search
    focal: true
  - number: "04"
    title: "Decide"
    description: ["Commit the scope and", "name the trade-offs"]
    icon: database
  - number: "05"
    title: "Ship"
    description: ["Release, measure, and", "feed learning forward"]
    icon: container
dark: false
```

规则：

- `steps` 包含 3–7 个条目。少于三个就是列表；多于七个需要分组或改用第二张图。
- 恰好一个步骤为 `focal: true`。它是这张图要强调的决策、转变或风险。
- `number` 在少于 100 步时用两位数字（`01`、`02`……），让轨道扫描更均匀。
- `description` 为一到两行短句，在标准字号下每行不超过 26 个字符。改写文案，不要缩小字号。
- `icon` 可选，且必须来自 [`primitive-icons.md`](primitive-icons.md)。如果找不到一套协调的图标，就省略所有步骤的图标；绝不混用线性图标、emoji 和品牌标识。

---

## 2. 布局语法

标准 `doc-wide` 画布为 `1280×720`。所有结构坐标对齐 4px 网格。

```text
outer_x          = 80
rail_y           = 240
rail_h           = 48
n                = len(steps)
usable_w         = 1280 - 2 * outer_x
stage_w          = min(224, 4 * floor(usable_w / (4 * n)))
content_w        = n * stage_w
start_x          = (1280 - content_w) / 2
stage_x(i)       = start_x + i * stage_w
stage_cx(i)      = stage_x(i) + stage_w / 2
medallion_cy     = rail_y + rail_h / 2
medallion_r      = 36
number_y         = 164
number_rule_y    = 184..220
title_y          = 360
description_y    = 388, 408
legend_rule_y    = 600
legend_y         = 636
```

由此 3–5 步得到 224px 阶段宽，6 步为 184px，7 步为 160px。保持 `stage_w` 对齐 4px 网格，将整条轨道居中，并保证描述列之间至少 24px 间距。如果文案放不进更窄的六列或七列，就加宽画布或改写文案；不要缩小字号。

### 轨道

- 从 `stage_x(0)` 到 `stage_x(n-1) + stage_w` 绘制一条连续的水平轨道。
- 每个阶段占一个 `stage_w × 48` 段。交替使用 `ink @ 0.05` 和 `ink @ 0.09` 填充，让分段可见，同时不引入系列配色。
- 焦点段使用 `accent-tint`，上下各加 1px `accent` 边线。
- 轨道本身表达顺序。不要在相邻阶段之间加箭头；它们与布局重复。

### 编号与引导线

- 编号：`{eyebrow}` 角色，8px，字重 600，字距 `0.14em`，在 `stage_cx(i)` 居中。
- 引导线：1px 竖线，从 `y=184` 到 `y=220`，`rule-solid`；焦点引导线用 `accent`。
- 编号默认 `muted`，焦点步骤用 `accent`。

### 图标圆章

- 圆心 `(stage_cx(i), 264)`，半径 36。
- 先画不透明 `paper` 圆，避免轨道透出，再画 1px 描边。
- 默认描边和图标用 `ink`；焦点描边和图标用 `accent`，圆可用 `accent-tint`。
- 在 `(stage_cx(i)-12, 252)` 放置一个 24×24 原始图标。图标为装饰性（`aria-hidden="true"`）；可访问名称来自 SVG 的 title 和 description。

### 文案块

- 标题：`{node-name}` 角色，12px，字重 600，在 `y=360` 居中。
- 描述：`{sublabel}` 角色，9px，居中，最多两行，位于 `y=388` 和 `y=408`。
- 标题用 `ink`；描述用 `muted`。焦点标题可用 `accent`；描述仍用 `muted`。

---

## 3. 焦点与颜色规则

一个步骤为焦点。将其编号、引导线、轨道段、圆章描边/图标和标题视为一个视觉单元。其余步骤保持中性。

不要给每个步骤分配不同色相。常见的五色信息图处理会把序列变成读图例的任务，并与全局 1–2 强调色规则冲突。如果阶段确实编码类别而非顺序，请用图表或其他让颜色承载数据的类型。

---

## 4. 图例

仅当焦点状态需要解释时才使用底部条带。标准示例展示：

- 中性描边圆章 — `Stage`
- 强调色描边圆章 — `Focal stage`
- 斜体注释 — `Equal spacing shows order, not elapsed time.`

如果标题或副标题已指明焦点阶段且区别明显，删除图例。

---

## 5. 可复现性检查清单

1. 步骤数为 3–7，且恰好一个条目为焦点。
2. 步骤原点、段宽、圆章中心和文案锚点均来自 §2。
3. 轨道连续；无间隙、箭头或斜向连接线。
4. 每个圆章描边下方都有不透明 paper 遮罩。
5. 每个步骤要么有一个来自 `primitive-icons.md` 的图标，要么所有图标都省略。
6. 标题保持 12px，描述保持 9px；长文案改写，不缩小。
7. 焦点步骤是唯一带强调色的阶段。
8. SVG 使用可访问 SVG 契约，外层容器负责水平滚动。

---

## 6. `verify-steps.py` 的要求

检查器读取属性，因此每个标记都绑定到自己的阶段，并精确绘制其声明的内容。

- **绑定。** 每个阶段有一个轨道 `<rect data-role="rail">`、一个圆章 `<circle data-role="medallion">` 和一个编号 `<text data-role="number">`，三者共享同一唯一 `data-step`。轨道还按从左到右顺序携带 `data-index` 1..n。恰好一个轨道及其圆章携带 `data-focal="true"`。
- **几何。** 轨道共享 `y`、`width` 和 `height`，且首尾相接。圆章在其段上居中，共享同一半径；编号在 `x` 上居中并打印两位索引。每个标记都保持在 viewBox 内。
- **允许的属性。** 轨道只能携带 `x y width height fill fill-opacity`，圆章只能携带 `cx cy r fill stroke stroke-width`，编号只能携带 `x y fill font-size font-weight font-family text-anchor`，外加各自的 `data-*` 绑定。不得有 `style`、`class`、`id`、`transform`、`dx`/`dy`、`opacity` 或其他任何属性。编号只包含其文本。
- **分组。** 标记只能位于唯一根 `<svg>` 内的普通 `<g>` 组中，绝不能位于 `defs`、嵌套 `svg` 或任何其他元素内。标记上方的组只能携带 `aria-hidden fill stroke stroke-width stroke-linecap stroke-linejoin font-family font-size font-weight letter-spacing text-anchor`。任何元素上不得出现重复属性。
- **绘制与字体。** SVG 中第一个 `<rect>` 是 paper（浅色 `#f5f5f5`，深色 `#2d3142`）。轨道用非 paper 的 house ink 填充，alpha 大于零。圆章描边和编号使用 house ink，alpha 不低于 0.4。编号解析为 font-size 8 或更大、以 Geist、Geist Mono 或 Instrument Serif 开头的字体族，以及 `text-anchor="middle"`。描边宽度最多 4。
- **页面与 CSS。** 用呈现属性为标记设置样式。能触及 SVG 的样式表规则只能设置 `box-sizing`、`margin`、`padding` 和自定义属性；任何内容都不得移动或隐藏图表。CONTRIBUTING.md 完整列出了页面规则。

一个通过检查的最小三阶段图，第二个阶段为焦点：

```html
<svg viewBox="0 0 1280 720" xmlns="http://www.w3.org/2000/svg" role="img" aria-labelledby="steps-min-title steps-min-desc">
  <title id="steps-min-title">Plan, build, ship</title>
  <desc id="steps-min-desc">Three equal stages on one rail; build is the focal stage.</desc>
  <rect width="100%" height="100%" fill="#f5f5f5"/>
  <g aria-hidden="true">
    <rect x="304" y="240" width="224" height="48" fill="rgba(45,49,66,0.05)" data-role="rail" data-step="plan" data-index="1"/>
    <rect x="528" y="240" width="224" height="48" fill="rgba(191,69,32,0.08)" data-role="rail" data-step="build" data-index="2" data-focal="true"/>
    <rect x="752" y="240" width="224" height="48" fill="rgba(45,49,66,0.05)" data-role="rail" data-step="ship" data-index="3"/>
  </g>
  <g font-family="'Geist Mono', monospace" font-size="8" font-weight="600" letter-spacing="0.14em" text-anchor="middle">
    <text x="416" y="164" fill="#4f5d75" data-role="number" data-step="plan">01</text>
    <text x="640" y="164" fill="#bf4520" data-role="number" data-step="build">02</text>
    <text x="864" y="164" fill="#4f5d75" data-role="number" data-step="ship">03</text>
  </g>
  <g aria-hidden="true" fill="#f5f5f5" stroke-width="1">
    <circle cx="416" cy="264" r="36" stroke="#2d3142" data-role="medallion" data-step="plan"/>
    <circle cx="640" cy="264" r="36" stroke="none"/>
    <circle cx="640" cy="264" r="36" fill="rgba(191,69,32,0.08)" stroke="#bf4520" data-role="medallion" data-step="build" data-focal="true"/>
    <circle cx="864" cy="264" r="36" stroke="#2d3142" data-role="medallion" data-step="ship"/>
  </g>
</svg>
```

---

## 7. 反模式

- 彩虹色阶段条带，无类别含义。
- 将 Steps 用于带日期的事件、分支决策、执行者交接或反馈循环。
- 每个阶段下写段落；两行短句是上限。
- 每个阶段用不同图标风格、emoji 混用线性图标，或图标只是重复标题而不增加识别度。
- 每个相邻段之间加箭头。从左到右的轨道已经表示“下一个”。