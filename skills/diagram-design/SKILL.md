---
name: diagram-design
description: 以 HTML/SVG/PNG 创建品牌化图表，涵盖架构图、架构变更图、IT 现状图、流程图、时序图、状态机、ER/数据模型、步骤图、时间线、泳道图、象限图、雷达/蜘蛛图、极坐标图（极坐标/径向棒棒糖图）、循环/飞轮图、嵌套图、树形图、组织架构图、层级堆叠图、爆炸轴测图、轴测平面图、维恩图、金字塔/漏斗图、矩形树图与马赛克图、单位网格图、热力图、条形图与哑铃图、瀑布图、折线图（斜率图、山脊线图、流图、凹凸图）、甘特图与散点图（气泡图、蜂群图、箱线图）、高层图、流程图、勋章图、数据流图、DP 集成图、DP 安全矩阵、桑基图、鱼骨图、Wardley 地图、看板、用户旅程图、服务蓝图、部署图、依赖图（弧线图）、UML 类图、故事地图、数据库 Schema、SBGN、需求追溯图、事件建模图、进度网络图，支持 .drawio、Mermaid、.excalidraw 和 PlantUML 导入，以及生命周期阶段图、块分解树和入门引导。
license: MIT
metadata:
  version: "2.6"
---

# 图表设计

以自包含 HTML 文件创建图表，内联 SVG，采用编辑式设计系统。

五十种视觉类型。语义模式描述行为；类型参考描述布局。

---

## 0. 首次设置 — 样式指南门禁

**在新项目中生成第一张图表前，先确认样式指南已定制。**

不要默默地把默认皮肤的图表交付到品牌项目中。

首先按 [`references/profiles.md`](references/profiles.md) 解析项目中的 `.diagram-design` 标记；成功解析的标记会选中其配置并跳过此门禁。该参考文件负责失败处理、受保护的默认值和保存行为。

打开 [`references/style-guide.md`](references/style-guide.md) 检查默认令牌。若仍是出厂默认值（paper `#f5f5f5`、ink `#2d3142`、accent `#bf4520`），**暂停并询问用户**：

> *"这是你在本项目中的第一张图表，样式指南仍是默认值。现在定制？选项：(a) 网站 URL，(b) 已安装的 skill，(c) 本地文件夹/设计系统，(d) 粘贴令牌，(e) 保留默认，(f) 加载已保存的配置。"*

然后按 [`references/onboarding.md`](references/onboarding.md) 中对应小节分支处理；**(f)** 则遵循 [`references/profiles.md`](references/profiles.md)。

**样式指南定制后**（或用户明确选择默认），后续运行跳过此门禁。开头的配置头会标明复制进来的活动配置。无配置头时，任何语义角色值或字体族与出厂默认不同即表示**已定制未保存**：跳过门禁并提议保存为配置。全默认令牌且无标记/配置头则触发门禁。引导完成后，按 `references/profiles.md` 提议保存为具名客户配置。

---

## 1. 理念

**最高质量的动作通常是删除。**

应用于示意图：

- 每个节点代表一个独立概念。总是同时出现的两个节点应合并为一个。
- 每条连接都承载信息。若关系从布局中显而易见，删除该线。
- 珊瑚色是**编辑性的，不是标记。** 每张图 1–2 个焦点节点。用在 5 个节点上就抹掉了信号。
- 示意图不是把所有东西都加上时完成，而是无法再删除任何东西时完成。

**目标密度：4/10。** 足以在技术上完整，又不至于密到需要导读。超过 9 个节点，多半应拆成两张图。

---

## 2. 何时使用

当读者从视觉中比从文字、表格或项目符号列表中学到更多时，用于 §3 中任意一种视觉类型。

**不要用于：**

- 快速 Unicode 图 → 使用独立的纯文本工具（如 wiretext）。本 skill 不附带此类工具。
- 事物列表 → 表格或项目符号。
- 仅属性前后对比 → 表格；拓扑变化 → 架构变更图。
- 单形状"图" → 直接写句子。

画之前先问：*读者从这张图中学到的会比一段写好的文字更多吗？* 若否，不要画。

---

## 3. 选择：先语义模式，再视觉类型

当行为、状态、执行或风险承载含义时，先加载 [`references/semantic-patterns.md`](references/semantic-patterns.md) 并选择一个主模式。然后选择最接近的视觉类型用于布局。若无模式匹配，直接选择类型。

| 行为触发条件 | 语义模式 → 最近类型 |
|---|---|
| 扇入、队列深度、有限容量、瓶颈 | **扇入队列 / 瓶颈** → 数据流 |
| 跨阶段重复的 Question / Input / Governance / Output 槽位 | **带语义槽位的阶段框架** → 流程 |
| 对话或松散输入变为结构化持久产物 | **非结构化输入 → 结构化产物** → 数据流 |
| 两条规则轨迹需要 pass/fail/skipped/not-reached 及首个分歧点 | **成对策略评估轨迹** → 流程图 |
| 信任边界加允许/禁止的入口或部署路径 | **安全铺装路** → 架构 |
| 按执行位置分组的控制项 | **治理 / 控制目录** → 层级堆叠 |
| 防御补偿先前缺口，残余风险传播 | **补偿性安全层** → 层级堆叠 |
| 可 ID 寻址的层级分解，需每块 I/O、约束和代码链接 | **可追溯块分解** → 树形 |
| 一个主体经历阶段、等待、重试、取消和终态 | **生命周期阶段图** → 状态机 |

模式拥有语义原语及其更紧的预算；类型拥有布局语法。仅在请求动效或动效能实质澄清有序变化时使用 [`references/animation.md`](references/animation.md)；静态仍是默认。

### 视觉类型指南（51 种）

| 若你要展示… | 使用 | 参考 |
|---|---|---|
| 单快照中的组件 + 连接；嵌套的管理域与流量域 | **架构** | [type-architecture.md](references/type-architecture.md) |
| 同步前后拓扑间的结构变化，附变更台账 | **架构变更** | [type-architecture-delta.md](references/type-architecture-delta.md) |
| 按阶段或部门展示遗留 IT 格局；展示*之前*状态 | **IT 现状** | [type-it-state.md](references/type-it-state.md) |
| 带分支的决策逻辑 | **流程图** | [type-flowchart.md](references/type-flowchart.md) |
| 参与者间按时间排序的消息 | **时序图** | [type-sequence.md](references/type-sequence.md) |
| 状态 + 转换 + 守卫条件 | **状态机** | [type-state.md](references/type-state.md) |
| 实体 + 字段 + 关系 | **ER / 数据模型** | [type-er.md](references/type-er.md) |
| 带编号阶段、图标和简短说明的简短有序方法 | **步骤** | [type-steps.md](references/type-steps.md) |
| 按时间定位的事件 | **时间线** | [type-timeline.md](references/type-timeline.md) |
| 带交接的跨职能流程 | **泳道** | [type-swimlane.md](references/type-swimlane.md) |
| 双轴定位 / 优先级排序 | **象限** | [type-quadrant.md](references/type-quadrant.md) |
| 多个实体在 3–5 个定量标准上评分 | **雷达 / 蜘蛛** | [type-radar.md](references/type-radar.md) |
| 单一数量序列跨循环类别；角度=类别，半径=量值 | **极坐标图** | [type-polar.md](references/type-polar.md) |
| 强化循环；最后一步反馈第一步，中心累积状态 | **循环** | [type-loop.md](references/type-loop.md) |
| 通过包含 / 作用域体现层级 | **嵌套** | [type-nested.md](references/type-nested.md) |
| 父 → 子关系 | **树形** | [type-tree.md](references/type-tree.md) |
| 人/代理/团队归属、汇报、路由、升级 | **组织架构** | [type-org-chart.md](references/type-org-chart.md) |
| 堆叠的抽象层级 | **层级堆叠** | [type-layers.md](references/type-layers.md) |
| 一个对象沿单轴拆解：拆解图、开箱图、装配顺序 | **爆炸轴测** | [type-exploded.md](references/type-exploded.md) |
| 斜视俯视的单层或场地：带家具的房间、按阶段划分的建筑 | **轴测平面** | [type-axonometric-plan.md](references/type-axonometric-plan.md) |
| 集合间的重叠 | **维恩** | [type-venn.md](references/type-venn.md) |
| 排名层级或转化流失 | **金字塔 / 漏斗** | [type-pyramid.md](references/type-pyramid.md) |
| 跨类别的定量比较 | **条形图** | [type-bar.md](references/type-bar.md) |
| 起始总量经带符号贡献桥接到结束总量（预算桥、人数增减） | **瀑布图** | [type-waterfall.md](references/type-waterfall.md) |
| 部分与整体，相对大小即故事 | **矩形树图** | [type-treemap.md](references/type-treemap.md) |
| 交叉制表数据；填充编码每格值 | **热力图** | [type-heatmap.md](references/type-heatmap.md) |
| 随时间连续趋势、恰好两状态间变化（斜率图）、每系列一分布（山脊线）、跨多个快照的排名变动（凹凸图） | **折线图** | [type-line.md](references/type-line.md) |
| 时间线上的任务和阶段 | **甘特图** | [type-gantt.md](references/type-gantt.md) |
| 两变量的相关性或分布；气泡（三变量）、蜂群（单变量，每项一点）、箱线（每组五数概括）变体 | **散点图** | [type-scatter.md](references/type-scatter.md) |
| 容器集群上的端到端数据栈 | **高层** | [type-high-level.md](references/type-high-level.md) |
| 多参与者顺序流程，带数据交接 | **流程** | [type-process.md](references/type-process.md) |
| 多层级数据存储，带质量等级和访问策略 | **勋章** | [type-medallion.md](references/type-medallion.md) |
| 按角色划分的数据流：每个流水线步骤谁做什么 | **数据流** | [type-data-flow.md](references/type-data-flow.md) |
| 数据平台的集成拓扑 — 源 → 核心 → 消费方 | **DP 集成** | [type-dp-integration.md](references/type-dp-integration.md) |
| 按角色 / 按组件的访问权限矩阵 | **DP 安全矩阵** | [type-dp-security-matrix.md](references/type-dp-security-matrix.md) |
| 数量跨阶段拆分与合并，带宽 = 数量 | **桑基图** | [type-sankey.md](references/type-sankey.md) |
| 一个观察到的结果的原因，按类别分组（根因分析） | **鱼骨图** | [type-fishbone.md](references/type-fishbone.md) |
| 价值链对演进 — 建什么、买什么、什么在移动 | **Wardley 地图** | [type-wardley.md](references/type-wardley.md) |
| 按状态的在制品，带 WIP 限制和阻塞项 | **看板** | [type-kanban.md](references/type-kanban.md) |
| 一个人在体验各阶段做什么，感受如何 | **用户旅程** | [type-journey.md](references/type-journey.md) |
| 客户做什么 vs 服务隐藏什么，跨阶段，带可见性线 | **服务蓝图** | [type-service-blueprint.md](references/type-service-blueprint.md) |
| 软件运行位置 — 区域、主机、产物、副本、端口 | **部署** | [type-deployment.md](references/type-deployment.md) |
| 什么依赖什么，带树无法表达的扇入和环；弧线图（节点在线上，高度为跳跨）变体 | **依赖图** | [type-dependency.md](references/type-dependency.md) |
| 带操作、继承、组合的类（其他 UML 路由见别处） | **UML 类图** | [type-uml-class.md](references/type-uml-class.md) |
| 叙事主干切分为发布版本，带切割线 | **故事地图** | [type-story-map.md](references/type-story-map.md) |
| 物理表：SQL 类型、约束、索引、列级外键 | **数据库 Schema** | [type-db-schema.md](references/type-db-schema.md) |
| 生物过程作为物种/过程二部图 | **SBGN** | [type-sbgn.md](references/type-sbgn.md) |
| 源需求、设计元素和测试通过稳定 ID 链接，缺口显式 | **需求追溯** | [type-requirement-traceability.md](references/type-requirement-traceability.md) |
| 命令、结果事件和读模型跨有序阶段 | **事件建模** | [type-event-modeling.md](references/type-event-modeling.md) |
| 一个有限整体按 100 中的等分离散单位计数 | **单位网格** | [type-unit-grid.md](references/type-unit-grid.md) |
| 由工期得出的任务先后、关键路径和总浮动 | **进度网络** | [type-schedule-network.md](references/type-schedule-network.md) |

经验法则：

- 若 3 列表格能传达同样内容，选表格。
- 若两种类型似乎都有用，选主导轴；语义模式可增加行为特定原语，而非第二套布局语法。
- 若超出复杂度预算（§7），拆为概览 + 详情。

**画前务必加载指南中链接的所选类型参考。** 若上方已路由，还需加载 `semantic-patterns.md`；若选择动效，加载 `animation.md`。

### 画前确认

渲染前，用一条简短消息说明计划：所选视觉类型（及语义模式，若已路由）、尺寸预设，以及复杂度预算（§7）将强制舍弃的内容。若用户可联系，让其在你画前调整方向；若不可，继续并在交付物旁注明假设。仅当请求已精确锁定类型、尺寸和内容，或用户常驻指令（CLAUDE.md、AGENTS.md 等）要求不询问直接进行时，跳过暂停；此时将计划写入报告一行。

---

## 4. 通用反模式

以下标记任何类型的"AI 垃圾"示意图：

| 反模式 | 为何失败 |
|---|---|
| 深色模式 + 青色/紫色辉光 | 看似"技术感"却无设计决策 |
| JetBrains Mono 作为万能"开发"字体 | 等宽字体用于*技术*内容 — 端口、命令、URL。名称用 Geist sans。 |
| 每个节点用相同方框 | 抹掉层级 |
| 图例浮在图表区域内 | 与节点碰撞 |
| 箭头标签无遮罩矩形 | 透过线条渗色 |
| 箭头上垂直 `writing-mode` 文本 | 不可读 |
| 默认 3 张等宽摘要卡 | 通用网格 — 应变化宽度 |
| 任何元素带阴影 | 阴影已淘汰，边框才是。 |
| 方框用 `rounded-2xl` | 最大圆角 6–10px 或无 |
| 每个"重要"节点用珊瑚色 | 珊瑚色是 1–2 个编辑性强调，不是信号系统 |
| 复现 Mermaid 渲染器布局 | 导入自动间距和路由，而非制作编辑式布局 |
| 违反 §6 六条连接器规则中任一条 | 自动失败：斜线、标签触碰笔画、遮罩被后续节点裁剪、路径重叠、共享附着点、穿过非端点方框 |

类型特定反模式见指南中链接的各类型参考。

---

## 5. 设计系统

**设计系统可换肤。** [`references/style-guide.md`](references/style-guide.md) 是颜色、字体、令牌和默认调色板的唯一真相来源；本文件命名语义角色（`paper`、`ink`、`muted`、`accent`、`link` 等）。要应用品牌，编辑 `style-guide.md` 或运行 [`references/onboarding.md`](references/onboarding.md) 中基于 URL 的流程。

> 当下方或类型参考中的规格提到"ink"、"accent"、"muted"等时，在 `style-guide.md` 中查找当前十六进制值。

类型参考片段将角色写为占位符：`{ink}`、`{ink @ 0.40}`（某角色在某不透明度）、以及字体占位符 `{node-name}`、`{sublabel}`、`{eyebrow}`、`{arrow-label}`、`{title}`、`{callout}`。输出前对照 `style-guide.md` 解析每个占位符。

### 语义角色（一览）

| 角色 | 用途 |
|---|---|
| `paper`、`paper-2` | 页面背景和容器背景 |
| `ink` | 主文本 / 描边 |
| `muted`、`soft` | 次要文本、默认箭头、子标签 |
| `rule`、`rule-solid` | 细线边框 |
| `accent`、`accent-tint` | 每张图 1–2 个焦点元素 |
| `link`