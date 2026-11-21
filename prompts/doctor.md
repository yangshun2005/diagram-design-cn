---
description: 为 Diagram Design 就绪状态运行一次性环境诊断
argument-hint: "[--strict] [--json]"
---

为 Diagram Design 运行环境诊断。通过 Pi 公布的 `SKILL.md` 路径定位可用的 `diagram-design` 技能。读取该 `SKILL.md`，再读取其所在目录下的 `references/doctor.md`。以该参考文档为准。不要假设包位于当前工作目录下。

完整参数字符串：`$ARGUMENTS`

## 必需行为

1. 执行 `references/doctor.md` 中定义的精确检查和输出契约。
2. 保持诊断只读：不安装依赖、不编辑文件、不运行破坏性 git 命令。
3. 若检查命令失败，捕获 stderr，按参考文档归类为 `warn` 或 `fail`，并继续执行剩余检查。
4. 打印摘要行及各检查状态；仅当存在 warn/fail 时才包含 `Next actions`。
5. 若传入 `--json`，追加参考文档定义的结构化 JSON 对象。

仅报告本次运行中已验证的结果。