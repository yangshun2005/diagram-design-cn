# 编码代理须知

修改任何内容前，先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。其中包含门禁套件和各类变更的规则。本文件说明添加图表时代理经常遗漏的部分。

## 添加图表类型或变体

遵循 CONTRIBUTING.md 中的“Adding a new diagram type”。以下事项完成前，套件会一直失败：

- **图库。** 在 `skills/diagram-design/assets/index.html` 中注册每个示例。新类型取下一个编号。现有类型的其他示例是带字母的变体：紧跟在父级之后，带 `data-parent-type` 和带字母的眉标（`28c`）。PR 合并后 GitHub Pages 会发布 `skills/diagram-design/assets/`，因此线上图库无需额外步骤。
- **类型计数（新类型）。** 提高 `scripts/verify-docs-sync.py` 和 `scripts/verify-semantic-motion.py` 中的 `VISUAL_TYPE_COUNT`，以及 `scripts/verify-screenshot-freshness.py` 和 `scripts/render-canonical-screenshots.py` 中硬编码的计数。然后修正套件报告的每一处计数：README、SKILL.md、CONTRIBUTING、`onboarding.md` 和 `semantic-patterns.md`，并在 ADR 0002 中新增一条修订。
- **插件清单。** `.claude-plugin`、`.codex-plugin`、`.factory-plugin` 和 `.qoder-plugin` 中的 `description` 与 `keywords` 必须保持一致。新类型写入 SKILL.md frontmatter 的 description 和 Codex 的 `longDescription`；500 字符的 `description` 只概括各家族（ADR 0004）。若某类型在选择表中的名称与那里使用的词不同，需在 `verify-docs-sync.py` 中添加 `DESCRIPTION_ALIASES` 条目。不要动 `version`；main 会在合并后提升它（ADR 0009）。

以下事项没有检查，请在同一 PR 中完成：

- **README 缩略图（新类型）。** 运行 `scripts/render-canonical-screenshots.py`，在“What it makes”下的网格中添加单元格及其全尺寸 PNG 链接，然后运行 `scripts/build-readme-thumbs.py`；它只为 README 已链接的 PNG 生成缩略图。更新网格下方图库句子中的“01 to N”。
- **README 命名变体。** Line、Scatter 和 Treemap 有命名变体（slopegraph、bubble、marimekko 等）。新变体写入“Several types have named variants”一行。
- **README 文件树（新类型）。** 将新的 `type-*.md` 添加到“Architecture”下的树中，按类型名排序。
- **布局预算（新类型）。** 将该类型的行添加到 `skills/diagram-design/references/layout-budget.md` 的复杂度预算表中。

推送前运行 `.maintainer-policy.json` 中 `gates.local_commands` 的每条命令。

## 新类型合并后

类型计数还出现在本仓库之外的三处：GitHub About 描述、Cathryn 的个人资料 README（`cathrynlavery/cathrynlavery`）和 diagramdesign.dev。没有检查覆盖它们。如果你为维护者工作，请告知她新的计数，以便她更新这三处。