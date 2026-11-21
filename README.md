

> **[中文化] diagram-design**
>
> 此项目是 [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) 的中文翻译版本。
> - 原项目 Stars: 69300
> - 主语言: HTML
> - 许可证: MIT
> - 翻译日期: 2026-11-21
> - 原始 README: [README_en.md](README_en.md)
>
> 说明：下方 README 正文为**原项目文档的中文翻译**，力求忠于原文；本页顶部的「中文快速上手」为**面向中文用户的补充导读**（非原文内容），目的是让你不用读完整篇 README 就能先把项目跑起来。
>
> 如有翻译不准确之处，欢迎提 Issue 或 PR。

---


## 🚀 中文快速上手（补充导读，非原文）

### 这是什么 / 解决什么问题

Diagram Design 是一个「Agent Skill」（智能体技能），让 AI 编程助手用自然语言生成图表，输出为单个自包含的 HTML + SVG 文件，可直接双击打开。它支持 51 种图表类型，并能按你的品牌配色和字体来绘制。主要解决的是：不想手动画图、也不想用 Mermaid 那种默认样式，希望得到可直接交付、风格统一的图表。

### 快速上手（最短路径）

1. 用跨智能体的 skills CLI 安装（适用于 Cursor、Claude Code、Codex、Qoder、GitHub Copilot、Gemini CLI、Cline、Windsurf、Amp 等支持 Agent Skills 的宿主）：

   ```bash
   npx skills add cathrynlavery/diagram-design
   ```

2. 若使用 Claude Code，也可通过插件市场安装（可获得更新和斜杠命令）：

   ```text
   /plugin marketplace add cathrynlavery/diagram-design
   /plugin install diagram-design@diagram-design
   ```

3. 在智能体会话里用自然语言提需求，例如：「Make me an architecture diagram of my app: frontend, backend, database, Redis cache.」

4. 智能体会选择图表类型、说明计划，并写出一个 `.html` 文件，双击即可打开查看。

5. （可选）让图表匹配你的品牌：对智能体说「Onboard diagram-design to https://yoursite.com」，它会抓取你的配色和字体。

### 环境要求

- **操作系统**：原文未说明具体限制（提到 Windows 无开发者模式时符号链接不可用，CLI 会回退为复制）。
- **硬件**：原文未说明。
- **依赖**：需要一个支持 Agent Skills 的宿主（如 Cursor、Claude Code、Codex、Qoder、GitHub Copilot、Gemini CLI、Cline、Windsurf、Amp 等）；安装命令依赖 `npx`（Node.js 环境）。
- **版本要求**：原文未说明。
- **网络提示**：安装需从 npm 拉取 `skills` CLI 并从 GitHub 解析仓库，国内网络可能需要配置镜像源或加速。

### 常见坑与注意事项

- **安装方式影响更新**：用 `npx skills add` 的独立安装不会自动跟随市场更新，需手动执行 `npx skills update diagram-design`；且它只装 Agent Skill，`/export-diagram`、`/import-mermaid`、`/import-plantuml`、`/profile`、`/doctor` 等命令需用原生包（市场安装）才有。
- **Claude Code 默认不自动更新**：第三方市场默认关闭自动更新，需在 `/plugin` → Marketplaces → 选 diagram-design → 启用 auto-update。
- **Windows 符号链接限制**：无开发者模式时无法创建符号链接，CLI 会回退为复制，多宿主安装时更新不会同步到所有目录。
- **来源可信性**：官方构建仅来自本仓库；其他名称的插件目录列表为非官方副本。

---



---

<div align="center">

<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/hero/hero-dark.webp">
    <img alt="Diagram Design。你的设计师不会嫌弃的编辑级图表。" src="docs/hero/hero-light.webp">
  </picture>
</h1>

**一个 Agent Skill，把图表画成一个自包含的 HTML + SVG 文件，并套用你的品牌风格。<br>51 种图表类型。没有阴影。没有 Mermaid 的粗糙感。**

[![GitHub stars](https://img.shields.io/github/stars/cathrynlavery/diagram-design?style=flat-square&color=bf4520)](https://github.com/cathrynlavery/diagram-design/stargazers)
[![skills.sh installs](https://skills.sh/b/cathrynlavery/diagram-design?style=flat-square)](https://skills.sh/cathrynlavery/diagram-design/diagram-design)
[![CI](https://img.shields.io/github/actions/workflow/status/cathrynlavery/diagram-design/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/cathrynlavery/diagram-design/actions/workflows/ci.yml)
[![Plugin version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fcathrynlavery%2Fdiagram-design%2Fmain%2F.claude-plugin%2Fplugin.json&query=%24.version&label=version&style=flat-square&color=555555)](CHANGELOG.md)
[![MIT license](https://img.shields.io/badge/license-MIT-555555?style=flat-square)](LICENSE)

<a href="https://trendshift.io/repositories/26141" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/repositories/26141" alt="cathrynlavery/diagram-design on Trendshift" width="250" height="55"/></a>

**[网站](https://diagramdesign.dev) · [图库](https://cathrynlavery.github.io/diagram-design/) · [更新日志](CHANGELOG.md)**

[安装](#install) · [它能做什么](#what-it-makes) · [快速开始](#quickstart) · [匹配你的品牌](#onboarding-make-it-look-like-your-brand) · [导入](#import-from-drawio-mermaid-excalidraw-or-plantuml) · [导出](#export-to-png--svg) · [贡献](#contributing)

<code>npx skills add cathrynlavery/diagram-design</code>

<br><br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/hero/demo.gif">
  <source media="(prefers-color-scheme: light)" srcset="docs/hero/demo-light.gif">
  <img src="docs/hero/demo.gif" alt="在 Agent 会话中输入一句提示，得到一张完成的架构图；随后用该 Skill 重绘一张普通初稿图；最后展示各类图表图库" width="900">
</picture>

</div>

<br>

用大白话向你的 Agent 提要求：

- *"给我的应用画一张架构图：前端、后端、数据库、Redis 缓存。"*
- *"我需要一张象限图，按影响力和投入展示 Q2 项目。"*
- *"给我一个 bearer 调用的时序图，401 时刷新 token。"*
- *"把 diagram-design 接入 https://yoursite.com"*（抓取你的配色和字体，之后每张图都与你的网站一致）

Agent 会选定图表类型、说明方案，然后写一个 `.html` 文件，双击即可打开。

---

## 安装

适用于任何能读取 Agent Skills 的宿主，包括 Cursor、Claude Code、Codex、Qoder、GitHub Copilot、Gemini CLI、Cline、Windsurf 和 Amp：

```bash
npx skills add cathrynlavery/diagram-design
```

在 Claude Code 中，通过插件市场可获得更新和斜杠命令：

```text
/plugin marketplace add cathrynlavery/diagram-design
/plugin install diagram-design@diagram-design
```

官方构建仅来自本仓库。Cathryn Lavery 的公司 LittleMight 负责发布插件目录条目；以其他名义出现的条目均为非官方副本。[PRIVACY.md](PRIVACY.md) 列出了该 Skill 通过网络发送的内容。

<details>
<summary><b>Claude Code</b>：开启自动更新</summary>

安装后运行 `/plugin`，打开 **Marketplaces**，选择 **diagram-design**，然后选择 **Enable auto-update**。Claude Code 默认对第三方市场禁用自动更新；开启后，它会在启动后于后台刷新市场和已安装插件。按提示运行 `/reload-plugins`，或让下一个会话加载更新。

</details>

<details>
<summary><b>Cursor</b>、Cline、Gemini CLI、Windsurf、Amp、Zed、Warp、Roo、Kilo 及其他 Agent Skills 宿主</summary>

跨 Agent 的 [`skills` CLI](https://skills.sh) 会解析本仓库，检测到 `skills/diagram-design/SKILL.md`，并把整个 Skill（`references/`、`assets/`、`scripts/`）安装到你选择的每个宿主根目录，包括 Cursor 的目录：

```bash
npx skills add cathrynlavery/diagram-design
```

当所选根目录解析到多个 skills 目录时，CLI 会询问安装方式，并推荐 **Symlink**：一份规范副本链接到各根目录，后续更新一次即可覆盖全部。传入 `--copy` 则为每个宿主创建独立副本。若选择只解析到单一目录，则直接复制，因为此时区别无意义。在无法使用符号链接的环境（未开启开发者模式的 Windows）中，CLI 回退为复制，并报告复制了哪些根目录。

这是独立安装，与下方市场无关：它不会自动跟随市场更新。用 `npx skills update diagram-design` 拉取已合并的更新。它也只安装 Agent Skill，因此 `/export-diagram`、`/import-mermaid`、`/import-plantuml`、`/profile` 和 `/doctor` 命令仍随原生包提供。若宿主有下方某个市场，优先使用市场。

> **一次性迁移：** 已有的独立 `npx skills add` 副本不会自动改为跟随 Codex 市场。请删除该独立副本，然后使用 Codex 市场命令。同样，卸载个人 Cowork 副本，并从组织的市场重新安装 Diagram Design。之后市场版本升级会通过各客户端的原生更新路径生效。

</details>

<details>
<summary><b>Codex</b></summary>

```bash
codex plugin marketplace add cathrynlavery/diagram-design
codex plugin add diagram-design@diagram-design
```

Codex 在启动时刷新已配置的 Git 市场。要立即拉取，运行 `codex plugin marketplace upgrade diagram-design` 并开始新会话。

</details>

<details>
<summary><b>Qoder</b></summary>

克隆仓库，验证原生插件，并在本地安装：

```bash
git clone https://github.com/cathrynlavery/diagram-design.git
qoder plugins validate ./diagram-design
qoder plugins install ./diagram-design
qoder plugins list
```

Qoder 直接加载规范的 `skills/diagram-design/` 目录树和共享命令定义；不维护 Qoder 专用副本。对于 Qoder IDE，从受跟踪的插件内容构建一个有界 ZIP，并通过 **Extensions → Plugins → Add Plugins → Upload Plugin** 导入：

```bash
git -C diagram-design archive --format=zip \
  --output=../diagram-design-qoder.zip HEAD \
  .qoder-plugin commands skills LICENSE
```

安装或更新插件后，开始新任务。

</details>

<details>
<summary><b>GitHub Copilot</b></summary>

```bash
copilot plugin marketplace add cathrynlavery/diagram-design
copilot plugin install diagram-design@diagram-design
```

Copilot 从现有仓库市场安装共享的 Diagram Design Skill 及其 doctor、export、import 和 profile 能力。用 `copilot skill list`（或交互会话中的 `/skills`）确认发现，然后用自然语言请求图表。要拉取已合并的更新，运行 `copilot plugin marketplace update diagram-design`，再运行 `copilot plugin update diagram-design@diagram-design`。

</details>

<details>
<summary><b>Factory Droid</b></summary>

```bash
droid plugin marketplace add https://github.com/cathrynlavery/diagram-design
droid plugin install diagram-design@diagram-design --scope user
```

Droid 按提交跟踪 Git 插件，而非清单中的显示版本。要拉取已合并的更新，运行 `droid plugin marketplace update diagram-design`，再运行 `droid plugin update diagram-design@diagram-design --scope user`，然后开始新会话。

</details>

<details>
<summary><b>Claude Cowork</b>（组织市场）</summary>

组织 GitHub 市场目前要求私有或内部仓库，因此先把本公开仓库镜像到组织拥有的仓库。在 **Organization settings → Plugins** 中选择 **Add plugin → GitHub**，连接该镜像，并在市场菜单中启用 **Sync automatically**。当包含插件版本升级的 Pull Request 合并到镜像默认分支时，自动同步会运行；直接推送不会触发 webhook。从生成的组织市场安装 Diagram Design。

</details>

<details>
<summary><b>Pi</b></summary>

```bash
pi install https://github.com/cathrynlavery/diagram-design
```

在打开的 Pi 会话中运行 `/reload`。Pi 会在匹配图表请求时提供该 Skill；用 `/skill:diagram-design` 显式调用。Pi 还会加载 `/export-diagram`、`/import-mermaid`、`/import-excalidraw`、`/import-plantuml`、`/profile` 和 `/doctor` 提示模板。不固定版本的 Git 安装是有意为之：Pi 没有自动包刷新，需运行 `pi update --extensions` 拉取已合并的更新。

</details>

<details>
<summary><b>Kiro</b></summary>

从仓库子目录 URL 导入 Agent Skill：

```text
https://github.com/cathrynlavery/diagram-design/tree/main/skills/diagram-design
```

Kiro 会把导入的 Skill 复制到工作区的 `.kiro/skills/` 或全局的 `~/.kiro/skills/`，因此需重新导入 URL 才能获取更新。声明资源的自定义 Agent 应包含 `skill://diagram-design/**/SKILL.md`。

</details>

<details>
<summary><b>OpenCode</b></summary>

把 `skills/diagram-design/` 复制或符号链接到项目的 `.opencode/skills/diagram-design`，或全局的 `~/.config/opencode/skills/diagram-design`。OpenCode 没有 Diagram Design 市场包；复制安装只有在你用更新的检出替换目录时才会更新。

</details>

<details>
<summary><b>可编辑安装</b>（在克隆中自定义风格指南）</summary>

托管安装很方便，但对 `references/style-guide.md` 的修改可能被包更新覆盖。`~/.diagram-design/profiles/` 中保存的 profile 在更新后仍保留，带 `.diagram-design` 标记的项目不受影响。若打算直接自定义工作风格指南，请克隆仓库并安装本地路径：

```bash
git clone git@github.com:cathrynlavery/diagram-design.git ~/code/diagram-design

# Pi：将检出注册为本地包
pi install ~/code/diagram-design

# Claude Code：符号链接内部 Skill
ln -s ~/code/diagram-design/skills/diagram-design ~/.claude/skills/diagram-design

# 其他 Agent Skills 宿主：只创建你使用的根目录
mkdir -p ~/.agents/skills ~/.cursor/skills ~/.cline/skills ~/.kiro/skills ~/.config/opencode/skills ~/.copilot/skills
ln -s ~/code/diagram-design/skills/diagram-design ~/.agents/skills/diagram-design
ln -s ~/code/diagram-design/skills/diagram-design ~/.cursor/skills/diagram-design
ln -s ~/code/diagram-design/skills/diagram-design ~/.cline/skills/diagram-design
ln -s ~/code/diagram-design/skills/diagram-design ~/.kiro/skills/diagram-design
ln -s ~/code/diagram-design/skills/diagram-design ~/.config/opencode/skills/diagram-design
ln -s ~/code/diagram-design/skills/diagram-design ~/.copilot/skills/diagram-design
```

共享 Skill 位于 `skills/diagram-design/`。Pi 通过仓库标准的 `skills/` 包目录发现它；Claude Code、GitHub Copilot、Codex、Factory Droid、Cursor 及其他兼容 Agent Skills 的工具使用相同文件。

</details>

---

## 对比

| | Mermaid / PlantUML | draw.io / Excalidraw | Diagram Design |
|---|---|---|---|
| 制作方式 | 写文本 | 手动拖拽形状 | 向 Agent 描述 |
| 布局 | 自动 | 手动 | Agent 在 4px 网格上放置，CI 检查重叠和裁剪 |
| 外观 | 渲染器主题 | 你画成什么样就是什么样 | 统一的编辑风格，匹配你的品牌 |
| 输出 | 在 GitHub 上渲染的文本 | 可编辑的 `.drawio` 或 `.excalidraw` 文件 | 一个含内联 SVG 的 HTML 文件，可导出为 SVG 或 PNG |
| 后续修改 | 编辑文本 | 编辑画布 | 再次询问 Agent，或编辑 SVG |
| 已有图表 | | | 重绘 Mermaid、draw.io、Excalidraw 和 PlantUML 文件 |

缺点确实存在。输出质量取决于所用模型，同一提示两次布局可能不同。结果不是可编辑的源格式：Pull Request 中没有可 diff 的文本，也没有可拖拽方框的画布。对于存放在 Git 中、每个迭代都变化的文档，Mermaid 仍更合适。Diagram Design 面向你准备发布的图表。

---

## 我为什么做它

我想要 [littlemight.com](https://littlemight.com) 博客文章中自己真正喜欢的图表。每次需要一张图——架构草图、流程图或重要性金字塔——我向 Claude 提要求，得到的都是通用的圆角方框，和网站其余部分完全不搭。要么和 Figma 纠缠 30 分钟，要么干脆不放图。

模型已经理解内容，缺的是品味，于是我把品味写下来：一种强调色只用于一两件重要的事，1px 细线，无阴影，每个坐标都在 4px 网格上。

> *最高质量的动作通常是删除。* 每个节点都要证明自己的位置。强调色只留给读者应最先看的一两件事。目标密度：4/10。

---

## 它能做什么

51 种图表类型，每种有三个静态变体：极简浅色、极简深色和完整编辑风格。可直接在浏览器中打开。无构建步骤、无 JavaScript、无外部图片依赖。

<table>
<tr>
  <td align="center" width="33%"><a href="docs/screenshots/architecture.png"><img src="docs/screenshots/thumbs/architecture.webp" alt="架构图"></a><br><b>架构图</b><br><sub>组件 + 连接</sub></td>
  <td align="center" width="33%"><a href="docs/screenshots/it-state.png"><img src="docs/screenshots/thumbs/it-state.webp" alt="IT 现状图"></a><br><b>IT 现状图</b><br><sub>遗留系统 + 现代化</sub></td>
  <td align="center" width="33%"><a href="docs/screenshots/flowchart.png"><img src="docs/screenshots/thumbs/flowchart.webp" alt="流程图"></a><br><b>流程图</b><br><sub>决策逻辑</sub></td>
</tr>
<tr>
  <td align="center"><a href="docs/screenshots/sequence.png"><img src="docs/screenshots/thumbs/sequence.webp" alt="时序图"></a><br><b>时序图</b><br><sub>随时间传递的消息</sub></td>
  <td align="center"><a href="docs/screenshots/state.png"><img src="docs/screenshots/thumbs/state.webp" alt="状态机"></a><br><b>状态机</b><br><sub>状态 + 转换</sub></td>
  <td align="center"><a href="docs/screenshots/er.png"><img src="docs/screenshots/thumbs/er.webp" alt="ER 图"></a><br><b>ER / 数据模型</b><br><sub>实体 + 字段</sub></td>
</tr>
<tr>
  <td align="center"><a href="docs/screenshots/timeline.png"><img src="docs/screenshots/thumbs/timeline.webp" alt="时间线"></a><br><b>时间线</b><br><sub>轴上的事件</sub></td>
  <td align="center"><a href="docs/screenshots/swimlane.png"><img src="docs/screenshots/thumbs/swimlane.webp" alt="泳道图"></a><br><b>泳道图</b><br><sub>跨职能流程</sub></td>
  <td align="center"><a href="docs/screenshots/quadrant.png"><img src="docs/screenshots/thumbs/quadrant.webp" alt="象限图"></a><br><b>象限图</b><br><sub>双轴定位</sub></td>
</tr>
<tr>
  <td align="center"><a href="docs/screenshots/radar.png"><img src="docs/screenshots/thumbs/radar.webp" alt="雷达图"></a><br><b>雷达 / 蜘蛛图</b><br><sub>多轴对比</sub></td