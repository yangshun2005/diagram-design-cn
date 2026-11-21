# ADR 0004 — SKILL.md 字节上限与触发词丰富的 description

**状态：** 已接受（v2.3，审查后上调上限）

## 背景

每次调用技能时，`SKILL.md` 都会加载进 agent 的上下文，因此必须保持精简；字节上限让增长保持克制。但 v2.3 最初将上限设为 35,000 字节，并精简了 frontmatter 中的 `description` 以适配——删掉了全部 27 个类型名称。description 是 agent 在决定加载技能*之前*唯一能看到的文本：从中移除 "flowchart"、"Gantt"、"org chart"，就移除了让 "make me a flowchart" 能触发该技能的词汇钩子。

## 决策

两条规则，按优先级排序：

1. frontmatter 的 `description` 必须列出选择表中的每一种视觉类型（由 `scripts/verify-docs-sync.py` 强制执行），外加导入格式和主要功能词汇。路由面绝不为正文让路。
2. `MAX_SKILL_BYTES` 为 40,000（由 `scripts/verify-semantic-motion.py` 强制执行）。文件接近上限时，删减正文或将细节移入 `references/`——绝不删减 description。

## 后果

- 新增视觉类型必须修改 description；否则 CI 失败，这是有意设计。
- `.gitattributes` 将 SKILL.md 在仓库和每次检出中固定为 LF，且上限按 LF 规范化后的字节计算，因此 `core.autocrlf=true` 的检出也按提交后的大小计量（[#246](https://github.com/cathrynlavery/diagram-design/issues/246)）。规范化从不放宽上限：40,001 个 LF 字节仍然失败，且若移除该固定设置，检查也会失败。

## 修订

**2026-09-27：SKILL.md 成为路由器；细节从两个路由引用加载。** SKILL.md 每次调用都会加载，当时 39,530 字节，仅剩 470 字节余量。现在为 28,869 字节。frontmatter 的 `description` 未变，§0 到 §12 的编号未变，SKILL.md 保留每次运行都需要的内容：设置门禁、§3 路由表、反模式、语义角色与焦点规则、六条连接器规则（每条一行并带编号）、通用复杂度限制与拆分规则、§9 门禁、§11，以及每点一行的无障碍 SVG 契约。其余内容全部移出，逐字保留或改为已存在的等价内容：

- `references/primitives-core.md`（新增）：背景与点状变体、箭头标记与箭头表、六条连接器规则的完整文本、节点框、箭头标签与图例标记，以及无障碍 SVG 契约的完整形式。
- `references/layout-budget.md`（新增）：4px 网格表、每种类型的复杂度预算行、页面布局，以及摘要卡片模式。
- `references/style-guide.md`（已有）：它已包含节点类型到处理方式的表、排版表，以及 SKILL.md 重复的 Google Fonts `<link>`，因此 SKILL.md 现在链接这些章节而非复制。

检查随内容调整。`verify-docs-sync.py` 对 `layout-budget.md` 运行网格规则，对 SKILL.md、`primitives-core.md` 和 `layout-budget.md` 运行类型阶梯字号规则。字体链接一致性不再要求 SKILL.md 中有副本，现在还会检查 SKILL.md 或任何引用中出现的 css2 副本。新增的拆分路由检查会在精简后的 SKILL.md 章节（§5、§6、§7、§8、§12）丢失指向其移出块的精确链接时失败。40,000 字节上限和规则 1 未变。

新类型的预算行放入 `layout-budget.md`。ADR 0007 曾将行保留在 SKILL.md，因为若干较旧的类型引用未声明自己的限制；该理由仍然成立，因此这些行一起移入一张表，而非移入类型引用。

**2026-11-09：插件 description 做摘要；长 description 保留每种类型。** 五个宿主清单中的插件 `description` 因 Cowork 安装限制为 500 字符，列出每种类型已使其达到 499，且还有三种新类型待加。现在它列出主要类别并说明还有更多。Agent 路由未变：SKILL.md frontmatter 的 `description` 仍列出每种类型，Codex 的 `longDescription` 也是如此。`verify-docs-sync.py` 保留每个清单 description 的 500 字符限制和发现钩子，仅在 `longDescription` 中要求每种类型的钩子，现在还检查 Qoder 清单。新增类型仍需修改 SKILL.md 的 description 和 `longDescription`，而非五个短 description。