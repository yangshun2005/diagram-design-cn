# 图表设计操作手册

本仓库的操作指南。设计系统仍位于 [`skills/diagram-design/SKILL.md`](../skills/diagram-design/SKILL.md)；本文件是操作手册：说什么、加载哪些文件、运行哪些命令。

请从**可编辑的克隆**（当前检出）中使用它。托管市场安装仍可遵循这些操作指南，但不要在会被更新替换的包内编辑 `references/style-guide.md`——改为保存[客户端配置](../skills/diagram-design/references/profiles.md)。

---

## 导航

| 我想要… | 跳转 |
|---|---|
| 将此克隆接入 Claude、Codex、Cursor、Cline、Kiro、OpenCode 或 Copilot | [R0](#r0-可编辑安装) |
| 确认 Python、Playwright、PNG 导出 | [R1](#r1-诊断) |
| 在真实项目中绘制第一张图表 | [R2](#r2-项目中的第一张图表) |
| 匹配品牌 | [R3](#r3-接入皮肤) |
| 无需重读整个技能即可选择类型 / 模式 / 尺寸 | [R4](#r4-选择速查表) |
| 浏览已发布的示例 | [R5](#r5-图库与模板) |
| 重绘 draw.io、Mermaid、Excalidraw 或 PlantUML | [R6](#r6-导入) |
| 交付 SVG 或 PNG | [R7](#r7-导出) |
| 检查生成的 HTML 文件 | [R8](#r8-品味与几何检查) |
| 向智能体粘贴请求 | [R9](#r9-提示词包) |

---

## R0. 可编辑安装

技能根目录为 `skills/diagram-design/`（`SKILL.md` + `references/` + `assets/`）。将技能宿主指向该内层目录。Pi 和本仓库的原生市场包是例外，因为它们已从仓库根目录解析 `skills/` 目录。

本仓库不会将 `SKILL.md` 复制到宿主特定的加载器存根中。对于可编辑安装，请将规范内层目录符号链接或联接（junction）到宿主使用的某个发现根目录。

### 宿主矩阵

| 宿主 | 如何发现技能 | 你需要做什么 |
|---|---|---|
| **Claude Code** | 市场插件、`~/.claude/skills/` 或项目 `.claude/skills/` | 使用 `/plugin install` 进行托管更新，或链接内层技能以进行可编辑工作。 |
| **Codex** | 市场插件或 `~/.agents/skills/` | 使用市场进行托管更新，或链接内层技能以进行可编辑工作。 |
| **Cursor** | `~/.cursor/skills/`、`~/.agents/skills/`、项目 `.cursor/skills/` 或项目 `.agents/skills/` | 链接内层技能，然后在 Agent 聊天中提问。 |
| **Cline CLI / VS Code** | `~/.cline/skills/`、`~/.agents/skills/`、工作区 `.cline/skills/` 或工作区 `.agents/skills/` | 链接内层技能，需要时在 Skills 视图中启用它。 |
| **Kiro** | 工作区 `.kiro/skills/` 或全局 `~/.kiro/skills/` | 链接内层技能，或导入其 GitHub 子目录 URL；导入的技能是副本，更新时必须重新导入。 |
| **OpenCode** | 项目 `.opencode/skills/` 或全局 `~/.config/opencode/skills/` | 链接或复制内层技能；复制的安装必须替换才能更新。 |
| **GitHub Copilot** | 市场插件；项目 `.github/skills/`、`.agents/skills/` 或 `.claude/skills/`；用户 `~/.copilot/skills/`、`~/.agents/skills/` 或 `~/.claude/skills/` | 使用市场进行托管更新，或链接内层技能以进行可编辑工作。 |

如果你**不**需要在树内编辑 `style-guide.md`，市场安装（Claude `/plugin`、`copilot plugin install`、`codex plugin add`、`droid plugin install`）仍是正确路径。改用配置。对于矩阵中没有市场包的宿主，`npx skills add cathrynlavery/diagram-design` 一条命令即可完成同样工作——它将内层技能安装到你选择的每个根目录，默认符号链接到一份规范副本，在 `--copy` 下则独立复制。该安装是独立的：它属于 CLI，而非你的检出或任何市场，因此不会自动跟随市场更新。用 `npx skills update diagram-design` 刷新它。

### Unix（用户全局内层技能）

```bash
git clone https://github.com/cathrynlavery/diagram-design.git ~/code/diagram-design
DIAGRAM_SKILL=~/code/diagram-design/skills/diagram-design
mkdir -p ~/.claude/skills ~/.cursor/skills ~/.agents/skills ~/.cline/skills \
  ~/.kiro/skills ~/.config/opencode/skills ~/.copilot/skills
ln -s "$DIAGRAM_SKILL" ~/.claude/skills/diagram-design
ln -s "$DIAGRAM_SKILL" ~/.cursor/skills/diagram-design
ln -s "$DIAGRAM_SKILL" ~/.agents/skills/diagram-design
ln -s "$DIAGRAM_SKILL" ~/.cline/skills/diagram-design
ln -s "$DIAGRAM_SKILL" ~/.kiro/skills/diagram-design
ln -s "$DIAGRAM_SKILL" ~/.config/opencode/skills/diagram-design
ln -s "$DIAGRAM_SKILL" ~/.copilot/skills/diagram-design
```

只为你使用的宿主创建目标目录。当宿主同时扫描其原生根目录和 `.agents/skills/` 时，选择其一，以免重复发现同一技能。

### Windows（目录联接——不是文件符号链接）

```powershell
$src = "E:\diagram-design\skills\diagram-design"
foreach ($t in @(
  "$env:USERPROFILE\.claude\skills\diagram-design",
  "$env:USERPROFILE\.cursor\skills\diagram-design",
  "$env:USERPROFILE\.agents\skills\diagram-design",
  "$env:USERPROFILE\.cline\skills\diagram-design",
  "$env:USERPROFILE\.kiro\skills\diagram-design",
  "$env:USERPROFILE\.config\opencode\skills\diagram-design",
  "$env:USERPROFILE\.copilot\skills\diagram-design"
)) {
  $parent = Split-Path $t -Parent
  if (-not (Test-Path $parent)) { New-Item -ItemType Directory -Path $parent -Force | Out-Null }
  if (-not (Test-Path $t)) { cmd /c mklink /J "$t" "$src" }
}
```

将 `E:\diagram-design` 替换为你的克隆路径。如果联接已存在，保留它；不要将技能复制到托管插件文件夹上。

Pi 仍注册**仓库根目录**：`pi install <clone-path>`。

---

## R1. 诊断

在任意宿主中提问：`run diagram-design doctor` 或 `/diagram-design:doctor` / `/doctor`。

流程见 [`references/doctor.md`](../skills/diagram-design/references/doctor.md)。它不得安装包。PNG 导出的典型本地设置：

```bash
python -m pip install playwright
python -m playwright install chromium
```

在 Windows 上，`python` 是常用解释器；当宿主只有 `python3` 时，技能也接受它。

---

## R2. 项目中的第一张图表

在**将拥有该 HTML 的项目**中工作，除非你在贡献示例，否则不要在 `skills/diagram-design/assets/` 内工作。

1. **风格指南检查**（[SKILL.md §0](../skills/diagram-design/SKILL.md)）。如果工作副本仍是出厂默认值（纸张 `#f5f5f5`、墨色 `#2d3142`、强调色 `#bf4520`），智能体必须暂停并提供接入、配置或显式默认值。当有效的 `.diagram-design` 标记选择了配置（包括 `profile: default`）时，跳过该检查。
2. **绘制前确认**（[SKILL.md §3](../skills/diagram-design/SKILL.md)）：视觉类型、可选语义模式、尺寸预设，以及复杂度预算将削减什么。
3. **加载**匹配的 `references/type-*.md`，再编写 SVG。如果适用语义模式，先加载 [`semantic-patterns.md`](../skills/diagram-design/references/semantic-patterns.md)。
4. **编写**项目中的自包含 HTML 文件（例如 `docs/diagrams/<name>.html`）。不要静默覆盖图库示例。
5. **渲染并查看**（[SKILL.md §10](../skills/diagram-design/SKILL.md)）：用 `scripts/export_png.py` 栅格化临时预览，打开它，在检查清单前修复重叠或裁剪。
6. **运行**输出前检查清单（[SKILL.md §9](../skills/diagram-design/SKILL.md)）。正交连接线、4px 网格、除非拆分否则 ≤9 个节点、强调色用于 ≤2 个焦点。

项目根目录的标记文件，完整内容：

```text
profile: <slug>
```

参见 [`profiles.md`](../skills/diagram-design/references/profiles.md)。配置位于 `~/.diagram-design/profiles/`，不在本克隆中。

---

## R3. 接入皮肤

完整流程：[`onboarding.md`](../skills/diagram-design/references/onboarding.md)。

说出以下之一：

- `Onboard diagram-design to https://example.com`
- `Extract diagram-design tokens from the local design-system folder <path>`
- `Use these tokens: paper … ink … accent …`（手动）
- `Proceed with the default skin`（可选：经同意写入 `profile: default`）

然后：提出风格指南差异，等待批准，写入 `references/style-guide.md` **或**保存命名配置并将项目标记指向它。当此克隆被共享，或插件更新会覆盖自定义工作副本时，优先使用配置。

---

## R4. 选择速查表

不要在此重复 40 种类型的表格。打开 [SKILL.md §3](../skills/diagram-design/SKILL.md) 并选择一种布局语法。

**行为优先**（然后选最接近的类型）：

| 如果故事是… | 模式 → 类型 |
|---|---|
| 扇入、队列、瓶颈 | 扇入队列 → 数据流 |
| 重复的阶段槽位 | 阶段框架 → 流程 |
| 混乱输入变为持久产物 | 非结构化 → 结构化 → 数据流 |
| 两条策略轨迹，首次分歧 | 成对轨迹 → 流程图 |
| 信任边界 / 铺就之路 | 安全铺就之路 → 架构 |
| 按执行层划分的控制 | 治理目录 → 层堆叠 |
| 补偿性防御、残余风险 | 补偿层 → 层堆叠 |

**硬性停止：** 如果表格或段落更清晰，就不要画。如果超出[复杂度预算](../skills/diagram-design/SKILL.md)（默认上限 9 节点 / 12 箭头），拆分为概览 + 详情。

**尺寸**（[output-spec.md](../skills/diagram-design/references/output-spec.md)）：文档用 `doc-inline`，幻灯片用 `slide-16x9`，卡片用 `social-og`，Figma SVG 用 `fit`。尺寸改变类型阶梯，而不仅是 viewBox。

**动效：** 默认静态。仅当用户要求动效或有序变化否则不清晰时，才加载 [`animation.md`](../skills/diagram-design/references/animation.md)。

---

## R5. 图库与模板

从克隆根目录：

```bash
# macOS / Linux
open skills/diagram-design/assets/index.html
xdg-open skills/diagram-design/assets/index.html

# Windows
start skills/diagram-design/assets/index.html
```

复制脚手架，然后替换 SVG：

```bash
cp skills/diagram-design/assets/template.html my-diagram.html
cp skills/diagram-design/assets/template-full.html my-diagram.html
cp skills/diagram-design/assets/template-motion.html my-diagram.html
```

已发布示例为 `assets/example-<type>.html` 以及 `-dark` 和 `-full` 变体。将它们视为标本，而非临时文件。

---

## R6. 导入

加载 [`import-drawio.md`](../skills/diagram-design/references/import-drawio.md)、[`import-mermaid.md`](../skills/diagram-design/references/import-mermaid.md)、[`import-excalidraw.md`](../skills/diagram-design/references/import-excalidraw.md) 或 [`import-plantuml.md`](../skills/diagram-design/references/import-plantuml.md)，并在重绘**之前**设置四个旋钮（[output-spec.md](../skills/diagram-design/references/output-spec.md)）：

| 旋钮 | 典型值 |
|---|---|
| 格式 | `html` · `svg` · `png` · `html+png` |
| 尺寸 | `doc-inline` · `slide-16x9` · `social-og` · `fit` · … |
| 细节 | `faithful` · `balanced` · `simplified` |
| 受众 | `engineer` · `mixed` · `executive` |

斜杠形式（Claude）：`/diagram-design:import-drawio <file>`、`/diagram-design:import-mermaid <file-or-md>`、`/diagram-design:import-excalidraw <file>` 和 `/diagram-design:import-plantuml <file>`。始终报告**保真度账本**（合并、折叠、丢弃）。源坐标、源调色板、Mermaid 自动布局、Excalidraw 手绘几何和 PlantUML skinparams 不会保留。

此检出中的提取器：`skills/diagram-design/scripts/drawio_extract.py`、`mermaid_extract.py`、`excalidraw_extract.py`、`plantuml_extract.py`。

---

## R7. 导出

**绝不未经提示导出。** 流程：[`export.md`](../skills/diagram-design/references/export.md)。

- SVG：仅第一个 `<svg>`，XML 转义的 Google Fonts `@import`，仅图表（无整页卡片）。
- PNG：该 SVG 框的 Playwright 截图，透明背景。动效 HTML：`?motion=static`，等待 `document.fonts.ready`、`data-frame="static"`。

```
/diagram-design:export-diagram path/to/diagram.html
/diagram-design:export-diagram path/to/diagram.html --png-only --scale=2
```

---

## R8. 品味与几何检查

在此克隆中生成 HTML 后（示例或你正在贡献的文件）：

```bash
python skills/diagram-design/scripts/self_check.py path/to/diagram.html
python scripts/lint-skin.py path/to/diagram.html
python scripts/verify-geometry.py path/to/diagram.html
```

完整贡献者检查：[CONTRIBUTING.md](../CONTRIBUTING.md)。文档/路由：`python scripts/verify-docs-sync.py`。

---

## R9. 提示词包

复制并填写。保持一种类型、一个尺寸、一个目标。

**架构（文档）：**

> 绘制 [system] 的架构图。节点：[列表 ≤9]。焦点：[1–2]。尺寸 `doc-inline`，格式 HTML。使用 diagram-design 技能。绘制前确认类型和削减。保存到 `[path].html`。

**幻灯片：**

> 为 16:9 幻灯片重绘 `[file].drawio`，细节 `simplified`，受众 `executive`，格式 PNG。

**README 中的 Mermaid：**

> 导入 `[file].md` 中的每个 Mermaid 块，尺寸 `doc-wide`，细节 `balanced`，受众 `mixed`。报告保真度账本。

**先品牌，后图表：**

> 从 `https://[site]` 接入 diagram-design。如果我批准令牌，保存配置 `[slug]` 并写入 `.diagram-design`，内容为 `profile: [slug]`。然后绘制 [topic] 的 [type]。

**不要：**

> 让它看起来像 Mermaid / 添加阴影 / 每个框都用珊瑚色 / 对角连接线 / 一张图中超过九个节点。

---

## 参考

| 主题 | 文件 |
|---|---|
| 理念、类型、检查清单 | [`SKILL.md`](../skills/diagram-design/SKILL.md) |
| 令牌 | [`style-guide.md`](../skills/diagram-design/references/style-guide.md) |
| 已确定的设计决策 | [`docs/adr/`](adr/) |
| 维护者验证 | [`CONTRIBUTING.md`](../CONTRIBUTING.md) |