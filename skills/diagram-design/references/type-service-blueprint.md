# 服务蓝图

**最适合：** 展示服务在几个阶段中实际如何运行——客户做了什么、能看到什么、哪些是隐藏的。**可见性分界线**是承重元素：客户行为和前台行为位于其上方，后台和支持位于其下方，共享同一套阶段网格。当读者需要看到某个失败其实是计费任务、队列或欺诈检查，而客户行看起来仍只是简单重试时，使用此类型。

**不适用此类型：**

- 跨阶段的情感，无后台 → **用户旅程**（`type-journey.md`）。旅程的承重元素是情感曲线。如果你无法说出前台/后台的划分，就不是在画蓝图。
- 跨具名负责人的交接流程 → **泳道图**（`type-swimlane.md`）。箭头是那里的主张。蓝图是一次普查：阶段顺序即序列，等待时间是单元格文本。
- 带数据载荷的顺序节点 → **流程图**（`type-process.md`）。
- 一个人的阶段、等待、重试 → 状态机上的**生命周期阶段图**（`semantic-patterns.md` § 9）。
- 按列的状态普查，无可见性线 → **看板**（`type-kanban.md`）。那里的列是*状态*，不是叙事阶段。
- 叙事主干 × 发布切片 → **故事地图**（`type-story-map.md`）。切割线是范围，不是可见性。
- 无阶段列的抽象带 → **层叠图**（`type-layers.md`）。

## 布局约定

- **方向：** 阶段为等宽列（按叙事顺序从左 → 右），层为带标签的行（从上 → 下）。此版本无连接箭头——那是泳道图的领域。
- **ViewBox：** 最小示例使用 `0 0 1280 720`。完整编辑版保持相同 SVG 并添加卡片。
- **左边距：** 层标签 96px。Geist Mono 8px，大写，水平，`text-anchor="end"` 位于 x=88。**绝不**使用 `writing-mode: vertical`。
- **阶段网格：** 4–6 列。示例为 5 × 208px，间距 16px（`col_x = 96 + i·224`）。每个表头在列原点的 rect 上携带 `data-stage`；该列每个单元格使用相同的 `x`。
- **层顺序，从上到下：**
  1. 物理证据（可选）— 48px
  2. 客户行为（必需）— 64px
  3. 交互线（细线）
  4. 前台行为——现场员工或可见产品（必需）— 64px
  5. **可见性分界线**（承重；比其他线更粗）
  6. 后台行为（必需）— 64px
  7. 内部交互线（细线）
  8. 支持流程（可选）— 48px
- **细线：** 含描边共 8px 带。交互线和内部交互线为 1px `rule`（`data-role="interaction"` / `data-role="internal-interaction"`）。可见性线为 2px `ink`，0.55 不透明度（`data-role="visibility"`），必须在纸色上达到 3:1——0.45 在浅色纸上不达标，因此不要更细。
- **单元格：** 每阶段每层一个行为。Geist 12px，一行，在列上居中。允许第二行弱化的等宽文本用于系统或等待（`dunning-job · 4h`）。空的必需单元格仅允许以显式 `—` 或 `Not applicable` 作为 `data-name` 和打印文本。
- **填充：** 客户和前台为纸色/白色，`ink` 描边。后台和支持采用浅 `ink` 色调，使线下带读作隐藏工作，而非另一前台行。
- **焦点单元格（≤1，可选）：** 图存在所要展示的失败、等待或交接——通常在可见性线上或其下。强调填充 `rgba(191,69,32,0.12)`（深色：`rgba(240,138,89,0.18)`），强调描边，`data-focal="true"`。
- **图例：** 细线规则后的水平条，三个键按此顺序——可见性线、后台层、焦点单元格。

### 机器可读数据契约

每个层组：`data-layer="evidence|customer|frontstage|backstage|support"`。

每个单元格：`data-stage="<stage-id>"` 匹配表头 `data-stage`，外加 `data-name` 表示打印的行为。

可见性线：`data-role="visibility"`。两条细线：`data-role="interaction"` 和 `data-role="internal-interaction"`。

可选焦点单元格：至多一个单元格上 `data-focal="true"`。

无 `transform`、几何 `style` 或移动标记的 `<style>` 规则。

`scripts/verify-service-blueprint.py` 读取这些，当绘图与声明不一致时使构建失败。

### 服务蓝图元素模式

```svg
<!-- Stage header at column origin x=96; cells in this column reuse that x -->
<rect x="96" y="24" width="208" height="48" fill="none" data-stage="sign-up"/>
<text x="200" y="60" fill="#2d3142" font-size="12" font-weight="600"
      font-family="'Geist', sans-serif" text-anchor="middle">Sign up</text>

<g data-layer="customer">
  <rect x="544" y="128" width="208" height="64" rx="4" fill="#ffffff" stroke="#2d3142"
        stroke-width="1" data-stage="hit-limit" data-name="Retry payment"/>
  <text x="648" y="164" fill="#2d3142" font-size="12" font-family="'Geist', sans-serif"
        text-anchor="middle">Retry payment</text>
</g>

<!-- Visibility line: 2px ink @ 0.55, between frontstage bottom and backstage top -->
<line x1="96" y1="268" x2="1200" y2="268" stroke="rgba(45,49,66,0.55)" stroke-width="2"
      data-role="visibility"/>

<g data-layer="backstage">
  <rect x="544" y="272" width="208" height="64" rx="4" fill="rgba(191,69,32,0.12)"
        stroke="#bf4520" stroke-width="1" data-stage="hit-limit"
        data-name="dunning-job timeout" data-focal="true"/>
  <text x="648" y="300" fill="#bf4520" font-size="12" font-weight="600"
        font-family="'Geist', sans-serif" text-anchor="middle">dunning-job timeout</text>
  <text x="648" y="318" fill="#4f5d75" font-size="8" font-family="'Geist Mono', monospace"
        text-anchor="middle">dunning-job · 4h</text>
</g>
```

## 反模式

- **无可见性线**，或线位于错误的间隙（不在前台和后台之间）。没有这条线，就只是一张行表格。
- **蓝图上画情感曲线。** 那是旅程；拆成两张图。
- **箭头跨越层。** 那是泳道图。
- **每个失败单元格都加强调。** 一个焦点单元格；其余网格是普查。
- **空的必需层**无 `—` / `Not applicable` 标记。
- **超过 6 个阶段**；单元格文本超过两行。
- **`writing-mode` 垂直层标签。** 仅水平，位于左边距。

## 诚实规则

- **网格是普查，不是流程图。** 阶段顺序即序列。等待时间和系统名称是单元格文本，不是边。
- **必需层完整。** 每个阶段都有客户单元格、前台单元格和后台单元格。空槽仍占据其列并说明。
- **可见性线可检查。** 它横跨绘图区，位于前台/后台间隙，其描边在纸色上达到 3:1。
- **打印文本匹配 `data-name`。** 绘制"Retry payment"却声明另一行为的单元格是两个故事。

这些规则可执行：`scripts/verify-service-blueprint.py` 读取声明，在层顺序、可见性、网格、普查、焦点、预算、打印标签、对比度或 CSS 移动标记上失败。`scripts/test-verify-service-blueprint.py` 证明两种极性——随附示例通过，上述每种变异类都以具名发现失败。

## 示例

- `assets/example-service-blueprint.html` — 最小浅色。*试用转付费——客户永远看不到的*，5 个阶段，焦点后台 `dunning-job timeout` 位于"Hit the limit"下。
- `assets/example-service-blueprint-dark.html` — 最小深色，相同数据。
- `assets/example-service-blueprint-full.html` — 完整编辑版：容器框架 + 3 张变宽摘要卡片 + 页脚。