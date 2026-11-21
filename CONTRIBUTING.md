# 为 Diagram Design 做贡献

感谢你愿意贡献——这个项目正是因为更多人关注才变得更好。

请先阅读 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。所有贡献都应保持社区友好。

---

## 这个项目是什么

Diagram Design 是一个 agent 技能（Claude Code、Codex、Factory Droid、Pi），可生成编辑级质量的图表，输出为自包含的 HTML 文件。仓库以文档为先：`skills/diagram-design/SKILL.md` 是索引，51 种视觉类型各有自己的参考文件，`skills/diagram-design/scripts/` 中的提取器脚本可将 draw.io、Mermaid、Excalidraw 和 PlantUML 源转换为结构化 IR。

完整介绍见 [README.md](README.md)，包括设计系统和导入/导出流程。

---

## 开始之前

- **先创建 Issue**：任何非琐碎的改动（新类型、行为变更、导入语法工作）都要先开 Issue。小修复和文档可直接提 PR。
- **在分支上工作**——绝不要直接提交到 `main`。
- **保持范围紧凑。** 一个 PR = 一件事。把新图表类型和文档重写混在一起会让评审变慢。
- **同时最多保持五个打开的 PR。** GitHub 对无写权限的贡献者强制执行此限制，包括草稿 PR。先完成评审反馈并关闭或合并现有 PR，再开新的。如果你有更多想法，先开 Issue 以便我们商定优先级。维护者可能要求你关闭重复或已被取代的 PR。
- **开发脚本需要 Python 3.10+**（CI 在 Linux、Windows 和 macOS 上运行 3.11 和 3.12）。

---

## 验证关卡

以下每个验证关卡都必须在 PR 就绪前通过。它们也会作为 GitHub Actions CI（`.github/workflows/ci.yml`）自动运行。

**不要在 PR 中提升插件版本。** Claude、Codex、Factory 和 Qoder 的 manifest 版本会在每次合并后由 Auto Version Bump 工作流（`.github/workflows/auto-bump.yml`，ADR 0009）在 `main` 上自动提升，因此 Pull Request 必须保持四个 `plugin.json` 版本不变——CI 会拒绝任何对它们的更改。这样可避免打开的 PR 在每次合并时相互冲突。如果你的改动需要超过补丁版本，请在 PR 描述中说明，维护者会在合并前应用 `release:minor` 或 `release:major` 标签；该标签决定提升幅度。（`scripts/bump-plugin-version.py` 仍为工作流和维护者保留——贡献者永远不需要运行它。）

| 检查内容 | 命令 |
|---|---|
| 插件版本提升辅助脚本和对抗性包用例 | `python3 scripts/test-plugin-package.py` |
| 维护者策略与原生 manifest 及当前 CI 关卡一致 | `python3 scripts/test-maintainer-policy.py` |
| OpenAI 插件目录列表限制和上传 ZIP 内容 | `python3 scripts/test-build-openai-plugin-zip.py` |
| Manifest 版本未改动且同步；市场路径有效；技能已打包 | `python3 scripts/verify-plugin-package.py --require-no-bump origin/main` |
| Claude 市场和插件 Schema，警告视为错误 | `claude plugin validate . --strict` |
| 可访问 SVG 契约（a11y linter 的单元测试） | `python3 scripts/test-lint-a11y.py` |
| 技能中没有 HTML 注释触发 Hermes Agent 安装扫描器的 `html_comment_injection` 规则（#482） | `python3 scripts/test-install-scan.py` |
| 语义模式路由 | `python3 scripts/verify-semantic-motion.py --markdown-only` |
| 动画示例结构和可访问性 | `python3 scripts/verify-semantic-motion.py --example-only` |
| 每个示例和模板的皮肤一致性（颜色、字体、a11y、资源、脚本） | `python3 scripts/lint-skin.py --all --baseline` |
| 皮肤 token 对比度：每个文本 token 在纸色、浅色和深色下达到 4.5:1，每个关键标记达到 3:1，半透明 token 先合成 | `python3 scripts/test-verify-contrast.py && python3 scripts/verify-contrast.py` |
| 渲染布局检查器和随附示例/模板 | `python3 scripts/lint-render.py --self-test && python3 scripts/lint-render.py --all` |
| Unit Grid 等宽单元格、阅读顺序、打印值和移动 | `python3 scripts/test-verify-unit-grid.py && python3 scripts/verify-unit-grid.py --all` |
| 定量极坐标编码和变体一致性 | `python3 scripts/test-verify-polar.py && python3 scripts/verify-polar.py` |
| 热力图单调不透明度渐变、完整 N×M 网格、≤1 个焦点单元格 | `python3 scripts/test-verify-heatmap.py && python3 scripts/verify-heatmap.py --all` |
| 需求可追溯性 ID、类型化链接和显式缺口 | `python3 scripts/verify-requirement-traceability.py --all && python3 scripts/test-verify-requirement-traceability.py` |
| 事件建模阶段顺序、角色 ID 和类型化链接端点 | `python3 scripts/verify-event-modeling.py --all && python3 scripts/test-verify-event-modeling.py` |
| 单个文件，例如新示例 | `python3 scripts/lint-skin.py skills/diagram-design/assets/example-my-type.html` |
| 序列文档一致性、可见 ALT 守卫、普通 OAuth 返回和标题激活 | `python3 scripts/verify-sequence-oauth.py` |
| 语义运动验证器行为（通过 + 对抗性用例） | `python3 scripts/test-verify-semantic-motion.py` |
| 序列 OAuth 验证器行为（通过 + 对抗性用例） | `python3 scripts/test-verify-sequence-oauth.py` |
| draw.io 导入路径（真实提取器 vs 夹具 + 文档同步） | `python3 scripts/verify-drawio-import.py && python3 scripts/test-verify-drawio-import.py` |
| Mermaid 导入路径（语法、对抗性输入、上限、文档同步） | `python3 scripts/verify-mermaid-import.py` |
| Excalidraw 导入路径（场景、对抗性输入、上限、文档同步） | `python3 scripts/verify-excalidraw-import.py && python3 scripts/test-verify-excalidraw-import.py` |
| PlantUML 导入路径（序列/类、对抗性输入、上限、文档同步） | `python3 scripts/verify-plantuml-import.py && python3 scripts/test-verify-plantuml-import.py` |
| 可选运动契约（回退、控件、预算、确定性） | `python3 scripts/test-verify-motion.py` |
| Doctor 诊断契约（环境检查、脚本存在性、路由接线） | `python3 scripts/verify-doctor.py` |
| Doctor 诊断对抗性测试 | `python3 scripts/test-verify-doctor.py` |
| 每个随附运动模板/示例 | `python3 scripts/verify-motion.py --shipped` |
| 文档/路由同步（描述钩子、画廊、README 树、参考链接和样式指南锚点、严格打包器支持路径、命令/提示界面、字体链接一致性、模板标题回退顺序、SKILL.md 拆分路由） | `python3 scripts/verify-docs-sync.py && python3 scripts/test-verify-docs-sync.py` |
| 规范 README 截图与其示例 HTML 源及记录的 PNG 摘要匹配 | `python3 scripts/verify-screenshot-freshness.py` |
| 打包 PNG 导出器的停滞 Web 字体回退（超时 window.stop、警告、正常加载） | `python3 scripts/test-export-wait.py`（需要 Playwright；没有则跳过） |
| 截图新鲜度检查器行为（CRLF 检出、真实源漂移、原始 PNG 摘要） | `python3 scripts/test-verify-screenshot-freshness.py` |
| README WebP 预览与其 PNG、manifest、尺寸和全尺寸链接匹配 | `python3 scripts/test-build-readme-thumbs.py && python3 scripts/build-readme-thumbs.py --check`（需要 `Pillow==12.1.1`） |
| 打包输出自检行为（通过 + 对抗性用例，包括 `--offline`） | `python3 scripts/test-self-check.py` |
| 独立 SVG 导出携带 CSS、命名空间 defs ID，并遵循 `--system-fonts` | `python3 scripts/test-export-svg-standalone.py` |
| 标签遮罩绝不被其后绘制的节点裁剪；连接线保持正交、避开节点边框、拐角和彼此，并位于自己的端口上 | `python3 scripts/verify-geometry.py --all` |
| 标签几何检查器行为（通过 + 对抗性用例） | `python3 scripts/test-verify-geometry.py` |
| 架构增量快照保留身份、账本覆盖、签名、位置和关系端点 | `python3 scripts/verify-architecture-delta.py --all` |
| 架构增量检查器行为（通过 + 对抗性用例） | `python3 scripts/test-verify-architecture-delta.py` |
| 架构包含 ID、父级、几何、PaaS 放置和对等连接 | `python3 scripts/verify-architecture-containment.py --all` |
| 架构包含检查器行为（通过 + 对抗性用例） | `python3 scripts/test-verify-architecture-containment.py` |
| 分解示例是构建器生成的产物 | `python3 scripts/build-exploded-examples.py --check` |
| 分解轴测轮廓与其声明的盒子匹配，间隙相等，标签位于一个清晰的列中 | `python3 scripts/verify-exploded.py --all` |
| 分解轴测检查器行为（通过 + 对抗性用例） | `python3 scripts/test-verify-exploded.py` |
| 轴测平面示例是构建器生成的产物 | `python3 scripts/build-axonometric-plan-examples.py --check` |
| 轴测平面盒子与其声明的占地匹配，从后向前绘制，绝不重叠，每个携带一个清晰标签 | `python3 scripts/verify-axonometric-plan.py --all` |
| 轴测平面检查器行为（通过 + 对抗性用例） | `python3 scripts/test-verify-axonometric-plan.py` |
| SBGN 图是二分的、包含在隔室中，且低于 Bruno 上限 | `python3 scripts/verify-sbgn.py --all` |
| SBGN 检查器行为（通过 + 对抗性用例） | `python3 scripts/test-verify-sbgn.py` |
| 可追溯块分解注册表具有唯一 ID、可解析父级、名称且无循环 | `python3 scripts/verify-block-registry.py --all` |
| 块注册表检查器行为（通过 + 对抗性用例） | `python3 scripts/test-verify-block-registry.py` |
| 树图单元格与其标注的值匹配，标签适配 | `python3 scripts/verify-treemap.py --all` |
| 树图检查器行为（通过 + 对抗性用例） | `python3 scripts/test-verify-treemap.py` |
| Marimekko 列、段和面积与其声明的数量匹配，且系列顺序一致 | `python3 scripts/verify-marimekko.py --all` |
| Marimekko 检查器行为（通过 + 对抗性用例） | `python3 scripts/test-verify-marimekko.py` |
| 哑铃图域有限解析且其标记达到 3:1 | `python3 scripts/verify-dumbbell.py` |
| 哑铃图检查器行为（通过 + 对抗性用例） | `python3 scripts/test-verify-dumbbell.py` |
| 斜率图轴共享一个比例，每个端点与其打印值匹配 | `python3 scripts/verify-slopegraph.py --all` |
| 斜率图检查器行为（通过 + 对抗性用例） | `python3 scripts/test-verify-slopegraph.py` |
| 流图层在对称基线上平铺一个共享比例，每个总量都是和 | `python3 scripts/verify-streamgraph.py --all` |
| 流图检查器行为（通过 + 对抗性用例） | `python3 scripts/test-verify-streamgraph.py` |
| 山脊线共享一个振幅，每个打印范围与其分箱匹配 | `python3 scripts/verify-ridgeline.py --all` |
| 山脊线检查器行为（通过 + 对抗性用例） | `python3 scripts/test-verify-ridgeline.py` |
| 桑基图流量守恒和带几何 | `python3 scripts/verify-sankey.py --all` |
| 桑基图检查器行为（通过 + 对抗性用例） | `python3 scripts/test-verify-sankey.py` |
| 瀑布图累计总量守恒和带符号桥几何 | `python3 scripts/verify-waterfall.py --all` |
| 瀑布图检查器行为（通过 + 对抗性用例） | `python3 scripts/test-verify-waterfall.py` |
| 服务蓝图可见性线、阶段网格和普查 | `python3 scripts/verify-service-blueprint.py --all` |
| 服务蓝图检查器行为（通过 + 对抗性用例） | `python3 scripts/test-verify-service-blueprint.py` |
| 步骤等宽连续轨道、编号、徽章和焦点阶段 | `python3 scripts/verify-steps.py --all` |
| 步骤检查器行为（通过 + 对抗性用例） | `python3 scripts/test-verify-steps.py` |
| 气泡位置位于共享轴比例上，面积编码每个声明的大小 | `python3 scripts/verify-bubble.py --all` |
| 气泡检查器行为（通过 + 对抗性用例） | `python3 scripts/test-verify-bubble.py` |
| 凹凸图顶点恰好位于一个排名网格上，每个端点标签在两个轴上放置 | `python3 scripts/verify-bump.py --all` |
| 凹凸图检查器行为（通过 + 对抗性用例） | `python3 scripts/test-verify-bump.py` |
| 蜂群图点恰好位于其值上，在一个共享比例上，无叠印 | `python3 scripts/verify-beeswarm.py --all` |
| 蜂群图检查器行为（通过 + 对抗性用例） | `python3 scripts/test-verify-beeswarm.py` |
| 箱线图五数概括位于一个共享比例上，有序，异常值在须线外 | `python3 scripts/verify-box-plot.py --all` |
| 箱线图检查器行为（通过 + 对抗性用例） | `python3 scripts/test-verify-box-plot.py` |
| 弧图跨度位于一个共享间距上，每个是上升半圆，其高度是座位数 | `python3 scripts/verify-arc-diagram.py --all` |
| 弧图检查器行为（通过 + 对抗性用例） | `python3 scripts/test-verify-arc-diagram.py` |
| 引用的 CSS 数据不被任何验证器读取为几何声明（通过 + 对抗性用例） | `python3 scripts/test-css-string-scan.py` |
| 每个方向性色调声明与其描述的渐变匹配，在每个皮肤上 | `python3 scripts/verify-skin-polarity.py --all` |
| 皮肤极性检查器行为（通过 + 对抗性用例） | `python3 scripts/test-verify-skin-polarity.py` |
| 生成的图标资源是最新的（`icons.html`、`primitive-icons.md`） | `python3 scripts/build-icons.py` 然后对两个生成文件运行 `git diff --exit-code` |

语义模式关卡还将 `skills/diagram-design/SKILL.md` 限制在 40,000 字节以内，以便安装的技能保持可实际加载。如果该关卡失败，请减少重复或将细节移入路由参考；不要从 frontmatter 中移除路由词汇。SKILL.md 是路由器：SVG 标记和连接线规则的长格式位于 `references/primitives-core.md`，4px 网格表、每类型复杂度预算行、页面布局和摘要卡片位于 `references/layout-budget.md`（ADR 0004，2026-09-27 修订）。新类型的预算行放在 `layout-budget.md`，而不是 SKILL.md。

### 保持图表声明受检

每个图表都要通过上述通用皮肤、可访问性、渲染和几何关卡。带有数值或结构声明的图表还需要类型特定的验证器：识别声明（例如瀑布图累计总量、桑基图流量守恒或树图面积份额），将每个显示值绑定到机器可读数据，并将渲染的标记和标签与重新计算的值比较。添加一个完整的有效示例和至少一个**合理的渲染错误**作为对抗性夹具。[瀑布图案例](docs/pr-previews/waterfall/plausible-wrong.md)展示了一个图表，其结束标签显示 236，而其带符号贡献总和为 238。

将这对脚本命名为 `scripts/verify-<type>.py` 和 `scripts/test-verify-<type>.py`，然后在 CI 中对随附变体运行两者。`scripts/test-maintainer-policy.py` 现在会在任何验证器或其对抗性测试缺失于 CI 支持的本地关卡列表时失败。这在新检查器到来时守护接线。

当前类型检查器验证图表及其声明的**内部一致性**。它们无法证明正确绘制的数字与外部预算、电子表格或 API 匹配。要为生成的图表覆盖该边界，请保留独立的源数据文件，让类型验证器将其与图表声明比较，将验证器与安装的技能一起打包，并从生成输出自检中调用它。在类型具备该路径之前，请显式运行其仓库验证器，不要将源数据描述为已验证。

保持原生插件和市场 `description` 字段在 500 字符以内，以兼容 Cowork 安装（[#208](https://github.com/cathrynlavery/diagram-design/issues/208)）。它们总结主要家族，不需要命名新类型。技能 frontmatter 描述和 Codex `longDescription` 必须命名每个视觉类型。文档同步关卡检查长度和路由词汇，包关卡保持原生描述对齐。

Codex `interface` 块兼作 OpenAI 插件目录列表，因此 `displayName` 和 `shortDescription` 保持在 30 字符以内，`longDescription` 在 4,000 以内。`