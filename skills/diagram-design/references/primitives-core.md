# 核心 SVG 图元

由 SKILL.md §6 分发。SKILL.md 将六条连接线规则各保留为一行，以及箭头角色和一行节点框摘要。本文件保存标记和每条规则的完整形式。复制的模板已包含背景矩形、注释掉的点纸图案和全部三个箭头标记，因此当你需要精确标记或某条规则的边界情况时，加载本文件。

类型专用图元（生命线、激活条、区域）位于 SKILL.md §3 链接的相关类型参考中。

此处及每个类型参考中的代码片段按角色而非按值命名颜色和字体：颜色用 `{ink}`、`{muted}`、`{paper}`、`{accent}`、`{link}`、`{soft}`，带不透明度的角色用 `{ink @ 0.10}`，字体族用 `{title}`、`{node-name}`、`{sublabel}`、`{eyebrow}`、`{arrow-label}`、`{callout}`。输出前需在 [`style-guide.md`](style-guide.md) 中按当前皮肤解析每个角色：`{ink @ 0.10}` 变为 `ink` 颜色的 `rgba(r,g,b,0.10)`，`{sublabel}` 变为该角色的完整字体族栈。大写名称（`X`、`FILL`、`STROKE`）是你计算的几何值和逐节点值。

## 背景

**默认：干净纸张，无点图案。** 单个 `<rect>` 填充 `paper`。不要把图表包裹在次级容器背景中——图表直接置于页面上。

```svg
<rect width="100%" height="100%" fill="{paper}"/>
```

**可选：点纸变体。** 当长篇编辑型图表受益于纹理地面时（文章、专用页面上的主视觉图表），通过添加 `dots` 图案和第二个矩形来选择启用：

```svg
<defs>
  <pattern id="dots" width="22" height="22" patternUnits="userSpaceOnUse">
    <circle cx="1" cy="1" r="0.9" fill="{ink @ 0.10}"/>
  </pattern>
</defs>
<rect width="100%" height="100%" fill="{paper}"/>
<rect width="100%" height="100%" fill="url(#dots)" opacity="0.6"/>
```

当图表位于产品页面、幻灯片或卡片内时，不要使用点图案——纹理会与周围界面元素叠加，读起来像噪点。

## 箭头标记（始终定义全部三个）

```svg
<marker id="arrow" markerWidth="8" markerHeight="6" refX="7" refY="3" orient="auto">
  <polygon points="0 0, 8 3, 0 6" fill="{muted}"/>
</marker>
<marker id="arrow-accent" markerWidth="8" markerHeight="6" refX="7" refY="3" orient="auto">
  <polygon points="0 0, 8 3, 0 6" fill="{accent}"/>
</marker>
<marker id="arrow-link" markerWidth="8" markerHeight="6" refX="7" refY="3" orient="auto">
  <polygon points="0 0, 8 3, 0 6" fill="{link}"/>
</marker>
```

| 箭头 | 描边 | 何时使用 |
|---|---|---|
| 默认 | `muted` | 内部、通用 |
| 强调 | `accent` | 主要 / 高亮 / 标题 |
| 链接蓝 | `link` | HTTP/API 调用、外部系统 |
| 虚线 | `stroke-dasharray="5,4"` + 任意颜色 | 可选、被动、返回、异步 |

**先绘制箭头再绘制框**，使 z 顺序将线条置于节点之后。

几何源门控排除仅定义容器（`defs`、`symbol`、`marker`、`pattern`、`clipPath`、`mask`）内的形状，因为这些形状不在其本地坐标处绘制。它不解析 `<use>` 实例；请用渲染 lint 和视觉审查检查引用的图形。惰性 HTML 注释和带引号标签属性内的 `>` 不改变定义归属。门控读取单引号和双引号的 SVG 属性。

## 强制连接线规则

这六条规则**不可协商**。生成任何图表前运行输出前检查清单（SKILL.md §9）验证。

1. **圆角直角（正交）连接线是强制性的。** 在共享 x 或 y 轴的节点之间，绝不使用对角 `<line>` 或倾斜直线路径。每个弯折必须是 `r=8` 的四分之一弧（紧凑布局最低 `r=6`）。肘部路径公式见 `references/type-architecture.md`。仅对端点共享相同 x 或 y 坐标的连接保留普通直线 `<line>`。对角连接线自动失败。连接线离开和进入每个框时垂直于所接触的边，端口位于该边直线部分且距角至少 8px。从顶边或底边开始的水平段，或从侧边开始的垂直段，会沿边框在节点填充后方运行，读起来像从角落出来的箭头。从已安装的技能目录运行 `python3 scripts/verify_geometry.py <file>` 可报告对角连接线、贴边段和角落端口。

2. **标签到连接线边距：始终 6–10px 间隙。** 标签绝不能*压在*箭头上——连接线必须保持可见。将标签居中置于线上方（垂直段则置于旁边），标签遮罩矩形底部与连接线描边之间**至少 6px 间隙**。不透明遮罩矩形防止箭头透出，但遮罩边缘与线之间的*可见*间隙保留读者追踪连接的能力。如果标签大到 6px 显得局促，推到 8–10px。绝不让遮罩矩形接触或重叠描边。

3. **连接线不得重叠。** 两条连接线绝不能共享同一描边路径、平行叠放，或在任何段上互相绘制。当两条正交箭头必须在单点交叉时，应用**桥接 / 跳线**图元（见 `references/type-architecture.md` § 交叉箭头）。当两条箭头自然想要重叠时，将路由偏移 ≥12px，使每条线可独立追踪。如果你发现自己在堆叠连接线，重新设计布局——这意味着两个节点太近，或图表超出预算（拆分为概览 + 详情）。

4. **共享边 → 展开连接点。** 当两条或更多连接线进入或离开框的*同一条边*时，每条必须在该边上拥有各自不同的连接点——**两条连接线不得在框上共享单一点**。沿边均匀分布连接点，相邻点之间 **≥12px**（极小框最低 8px）。路由规则：
   - 对于长度为 L 的边上的 N 条连接线，连接点 `k`（1..N）位于距该边前导角偏移 `L * k / (N + 1)` 处。
   - 当连接线扇出到不同侧的目的地时，从各自连接点正交路由每条——不在框附近合并描边。
   - 当两条平行连接线同向运行时，沿其全长保持 ≥12px 间距，而不仅在连接点处。每条箭头必须端到端可独立追踪。

   任何连接线不得隐藏另一条。如果你一眼无法区分两条箭头，布局已失败。

5. **连接线不得从非其源或目的地的框后方穿过——除非该框在直接正交路径上几何上不可避免。** 默认绕行中间框。唯一合法例外是横切节点（例如页脚服务、水平层条）物理上位于连接线源和目的地之间唯一直线路径上时。在该例外中：
   - 描边必须为**虚线**（例如 `stroke-dasharray="4,3"`），表示“穿越，非交互”——告诉读者中间框不是端点。
   - 标签位于连接线的**可见端**（通常靠近源），以免落在中间框后方。
   - 任何标记（箭头）不得落在中间框的边缘——标记仅在真实目的地解析。

   有疑问时，绕行。该例外仅存在于绕行几何上不可能的情况，不是避免布局工作的捷径。

6. **标签遮罩不得与在其后绘制的节点重叠。** 在支持的组和元素 `translate()` 偏移后，在共享画布而非独立面板局部坐标中比较其边界。规则 2 使标签远离自己的连接线；这条使标签远离框。由于节点在标签之后绘制，部分落入节点内的遮罩会被节点填充覆盖，文本渲染为坐在节点边框上的碎片。将标签放在连接线穿过开放画布的段上——对于离开节点右边边缘的连接线，这意味着在遮罩开始前清空节点的 `x + width`。完全*位于*节点内的遮罩是徽章芯片，没问题；与区域容器重叠的遮罩也没问题，因为区域先绘制。从已安装的技能目录运行 `python3 scripts/verify_geometry.py <file>` 验证。

## 节点框——完整模式

```svg
<!-- 1. Opaque paper mask — prevents arrows bleeding through transparent fills -->
<rect x="X" y="Y" width="W" height="H" rx="6" fill="{paper}"/>
<!-- 2. Styled box -->
<rect x="X" y="Y" width="W" height="H" rx="6" fill="FILL" stroke="STROKE" stroke-width="1"/>
<!-- 3. Rectangular type tag (rx=2, NOT a pill) -->
<rect x="X+8" y="Y+6" width="28" height="12" rx="2" fill="transparent" stroke="STROKE@0.40" stroke-width="0.8"/>
<text x="X+22" y="Y+15" fill="STROKE@0.8" font-size="7" font-family="{eyebrow}"
      text-anchor="middle" letter-spacing="0.08em">API</text>
<!-- 4. Node name (node-name role, sans: human-readable) -->
<text x="CX" y="CY+2" fill="{ink}" font-size="12" font-weight="600"
      font-family="{node-name}" text-anchor="middle">Node Name</text>
<!-- 5. Technical sublabel (sublabel role, mono) -->
<text x="CX" y="CY+18" fill="{muted}" font-size="9"
      font-family="{sublabel}" text-anchor="middle">tech:port</text>
```

## 箭头标签——始终遮罩，始终留边距

每个箭头标签都需要其后的不透明矩形。没有它就会透出线条。**且标签必须与连接线之间保持可见间隙——绝不在其上方。**

```svg
<!-- Mask sits 14px above the arrow (8px text height + 6px gap). Stroke is at ARROW_Y. -->
<rect x="MID_X-18" y="ARROW_Y-20" width="36" height="12" rx="2" fill="{paper}"/>
<text x="MID_X" y="ARROW_Y-11" fill="{soft}" font-size="8"
      font-family="{arrow-label}" text-anchor="middle" letter-spacing="0.06em">WRITE</text>
```

规则：

- ≤14 个字符，全大写，居中于段中点。
- 遮罩矩形底部与箭头描边之间**强制 6–10px 间隙**。连接线必须保持可见——隐藏自己箭头的标签是硬失败。
- 绝不使用 `writing-mode` 垂直。
- 对于垂直段，将标签放在旁边（不在线上），保持相同的 6–10px 水平间隙。

**字体替换。** 不要估算逐字符宽度——使用 `style-guide.md` 的预算（每字符 0.60em 无衬线 / 0.62em 等宽）。一次生产运行将等宽标签设为约 0.47em/字符，裁剪了两次；校准预算同时适配默认皮肤的等宽字体（Geist Mono）和常见替换等宽字体（Menlo、Courier New、Monaco，均约 0.60em）。通过 `rsvg`/`inkscape` 预览无法获取注入的 Google Fonts，因此从技能目录运行 `python3 scripts/verify_geometry.py <file>` 验证——它检查遮罩与后绘制节点的关系，而非文本适配。`scripts/self_check.py` 检查文本与其所在可见框的关系，但不检查箭头标签遮罩，因此在遮罩上守住预算是你的责任。

## 图例——底部水平条

**绝不将图例放在图表区域内。** 在所有节点之后作为水平条放置，带细线分隔符：

```svg
<line x1="30" y1="LEGEND_Y-8" x2="VIEWBOX_W-30" y2="LEGEND_Y-8"
      stroke="{ink @ 0.10}" stroke-width="0.8"/>
<text x="30" y="LEGEND_Y+8" fill="{muted}" font-size="8" font-family="{eyebrow}"
      letter-spacing="0.14em">LEGEND</text>
<!-- Items — horizontal row, ~160px apart -->
```

将 SVG `viewBox` 高度扩展约 60px。

## 无障碍 SVG 契约

SKILL.md §12 将这六点各列一行；这是完整形式。

每个图表默认都是无障碍图形：

1. 其 `<svg>` 携带 `role="img"` 和 `aria-labelledby`，指向图表的 `<title>` 和 `<desc>`。
2. `<title>` 是 `<svg>` 的第一个子元素，在 `<defs>` 之前。辅助技术可能忽略放在后面的标题。
3. ID 按图表和变体加前缀：`<slug>-title` / `<slug>-desc`，其中 slug 与文件匹配（`loop`、`loop-dark`、`loop-full`）。裸 `title` / `desc` ID 被禁止——否则两个内联图表会共享一个 ID，第二个可能被以第一个的名称播报。每个命名 ID 还必须在整个文档中唯一，包括非 SVG 元素；打包的 `scripts/self_check.py` 拒绝这些冲突。
4. `<title>` 是主题的短名称——大致相当于页面 `<h1>`，约 60 字符或更少。
5. `<desc>` 是一句话，用读者无需图像即可理解的方式说明图表展示什么。描述内容，而非几何：“组织图显示指挥中心将工作路由到专家代理和升级负责人”，而非“顶部一个框，下面五个框”。逐形状叙述比没有有用描述更糟。
6. 仅装饰性 SVG，例如 `assets/icons.html` 中的样本字形，改为携带 `aria-hidden="true"`。