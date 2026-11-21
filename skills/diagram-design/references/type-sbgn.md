# SBGN

**最适合：** 以物种/过程二分图呈现生物过程——类胡萝卜素裂解、信号级联、代谢图谱——其中每个反应是过程节点，每个分子是物种节点，每条弧都有角色（消耗、生成、可逆、调控）。当读者必须看清*消耗了什么、生成了什么、发生在哪个区室*时使用。

**不适用此类型：**

- 运行时系统的方框与箭头 → **架构图**（`type-architecture.md`）。架构图没有物种/过程二分，也没有角色类型化的弧。
- 带分支的决策逻辑 → **流程图**（`type-flowchart.md`）。
- 无反应的包含关系 → **嵌套图**（`type-nested.md`）。嵌套图展示作用域，不承载过程节点或消耗/生成。
- 数量跨阶段拆分 → **桑基图**（`type-sankey.md`）。桑基图守恒宽度，不守恒化学计量。

仅限手工编写：模型以文本形式出现在提示词中。此类型不导入 SBML 或 SBGN-ML。

## 布局约定

- **二分。** 每个反应是**过程**字形（32×32 方块）。每个分子是**大分子**（圆角矩形）。绝不直接连接两个物种；绝不直接连接两个过程。
- **区室优先。** 在绘制箭头和节点之前，先画出包围区室（胞质、叶绿体、细胞核）作为区域矩形。标准预算中一个区室。在顶边用纸片遮罩标注。
- **主流程从左到右：** 底物、过程、产物。汇入共享产物使用专用垂直主干；不要将两个生成堆叠在同一 y 上。
- **正交连接线**，`r=8` 拐角（SKILL.md §6）。消耗和生成使用实心箭头标记。可逆对为双头。调控使用空心圆标记。
- **1 个珊瑚色焦点：** 图所要展示的物种或过程，总共最多两个强调元素。在工作示例中即 β-胡萝卜素及其裂解过程 v1；所有弧保持墨色。
- **统一风格，SBGN 形状。** 单色墨/柔和色，一个强调色。保留 SBGN 的形状语义（方形过程、圆角大分子、空集源/汇、圆头调控），而非用颜色编码角色。

### 字形（PD 子集）

| 种类 | 形状 | `data-kind` |
|---|---|---|
| 大分子 | 圆角矩形，`rx=16`，144×64（或 160×64） | `macromolecule` |
| 过程 | 方块 32×32，`rx=2` | `process` |
| 区室 | 区域矩形，`rx=8`，纸片遮罩标签 | `compartment` |
| 源 / 汇 | 空集：圆 r=12 加一条对角线 | `source-sink` |
| 消耗 | 实心箭头，物种 → 过程 | `consumption` |
| 生成 | 实心箭头，过程 → 物种 | `production` |
| 可逆 | 双头，物种 ↔ 过程 | `reversible` |
| 调控 | 空心圆头，物种 → 过程 | `modulation` |

```svg
<!-- Macromolecule -->
<g data-kind="macromolecule" data-entity-id="bcar" data-compartment="cyt">
  <rect data-role="bounds" x="80" y="80" width="144" height="64" rx="16" fill="#f5f5f5"/>
  <rect x="80" y="80" width="144" height="64" rx="16"
        fill="rgba(191,69,32,0.08)" stroke="#bf4520" stroke-width="1"/>
  <text x="152" y="108" …>B-carotene</text>
</g>

<!-- Process -->
<g data-kind="process" data-process-id="v1" data-compartment="cyt">
  <rect data-role="bounds" x="280" y="96" width="32" height="32" rx="2"
        fill="#f5f5f5" stroke="#2d3142" stroke-width="1"/>
</g>

<!-- Consumption / production -->
<path data-kind="consumption" data-from="bcar" data-to="v1"
      d="M 224,112 H 280" fill="none" stroke="#4f5d75" stroke-width="1.2"
      marker-end="url(#arrow)"/>
<path data-kind="production" data-from="v1" data-to="b10"
      d="M 312,112 H 480" fill="none" stroke="#4f5d75" stroke-width="1.2"
      marker-end="url(#arrow)"/>
```

文件中恰好有一个 `<svg data-diagram="sbgn">`。过程方块为 32×32，以保持在几何检查器 60×40 节点下限之下；大分子是连接线规则所附着的节点。源/汇圆为装饰尺寸，同样低于该下限。

**机器可读契约。** 物种、过程和区室携带稳定 ID。每条弧声明 `data-kind`、`data-from` 和 `data-to`。`scripts/verify-sbgn.py` 会对以下情况报错：重复 ID、未解析端点、弧的绘制路径未从其 `data-from` 字形边缘开始或未在其 `data-to` 字形边缘结束、弧含多个 `M` 子路径、弧接触任何其他字形或在其两端之外与自身字形相交、弧被 `display`、`visibility`、`opacity`、`stroke-opacity`、`stroke` 或 `stroke-width` 隐藏、字形部件绘制在其边界矩形之外、弧的 `data-kind` 缺失或未知、弧违反二分规则、大分子绘制在其区室之外、字形或弧被 `transform` 或定位 CSS 移动、图超出 Bruno 上限。仅用 `x`、`y`、`width` 和 `height` 放置字形，仅用路径数据在地图坐标中绘制弧。地图中其他每个 `<path>`、`<line>`、`<polyline>`、`<polygon>` 或 `<use>` 都必须是已声明的弧；图例样本放入 `<g data-role="legend">`，仅使用 `<line>`、`<rect>`、`<circle>` 和 `<text>`，并与每个字形保持距离。弧之间绝不交叉、接触、堆叠或相互终止，以绘制描边（含曲线和拐角）测量；两条弧只能共享字形边缘上的一个端口。优先绕行，布局强制单次交叉时，用 [type-architecture.md](type-architecture.md#crossing-arrows--bridge--hop) 中的跳线桥接。随附地图中有一处：v3 的产物路线跳过 v4 的路线。

## 预算

≤7 个大分子、≤6 个过程、≤1 个区室、≤2 个源/汇字形、≤16 条弧、2 个强调元素。此上限仅对 SBGN 替代 SKILL.md §7 的 9 节点和 12 箭头行（见 [layout-budget.md](layout-budget.md#complexity-budget-per-diagram)）；其他通用行仍然适用。该上限即 Bruno_JExpBot2016 示例：七个类胡萝卜素物种、六个裂解反应、一个胞质。更多物种 → 拆分地图（先展示池概览，再展示一个裂解家族）。

## 反模式

- 无过程节点的物种–物种箭头——那是流程图，且隐藏了反应。
- 用数据库或架构方框作为大分子。
- 仅用颜色区分消耗和调控——标记必须不同，因为灰度下仍需区分。
- 在此技能中导入 SBML 或 SBGN-ML——从提示词编写；提取器是后续独立界面。
- 将区室扁平化为图注（`all of this is cytosol`）——区室是一个字形。

## 示例

- `assets/example-sbgn.html` — Bruno 类胡萝卜素裂解，极简浅色
- `assets/example-sbgn-dark.html` — 相同 ID、拓扑和坐标，深色
- `assets/example-sbgn-full.html` — 同一地图的完整编辑处理