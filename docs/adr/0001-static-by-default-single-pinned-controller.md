# ADR 0001 — 默认静态；动效使用单一固定控制器

**状态：** 已接受（v2.3）

## 背景

图表以单个 HTML 文件形式共享，并嵌入文章、幻灯片和文档中。可共享产物中的任意内联 JavaScript 既是安全风险面，也是审查负担：每个生成的文件都需要审计其脚本。然而，动效确实能清晰表达有序变化（队列填充、策略轨迹分叉）。

## 决策

默认输出为静态且无脚本（`data-motion-mode="none"`）。当请求动效时，文件可携带恰好一个 `<script data-diagram-controls>` 块，其内容必须与 `assets/template-motion.html` 中经审查的控制器逐字节一致。该匹配由两处强制校验：`lint-skin.py` 中的 SHA-256 和 `verify-motion.py` 中的字符串相等性；打包的 `scripts/self_check.py` 会为已安装的 agent 重复该检查。

## 后果

- 动效的任何行为变更都是对 `template-motion.html` 的变更，需审查一次，并逐字重新传播；手工编辑的控制器无法通过任何关卡。
- 控制器不能按图表扩展。需要定制交互的图表不在本 skill 的范围内。
- 检查锚定到同一提交中的模板，因此同时削弱模板和副本的 PR 仍能通过一致性检查——审查者对 `template-motion.html` 差异的关注才是真正的关卡。