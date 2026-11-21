---
description: 为 Diagram Design 就绪状态运行一次性环境诊断
argument-hint: "[--strict] [--json]"
allowed-tools:
  - Read
  - Bash
  - Glob
---

按照 [`skills/diagram-design/references/doctor.md`](../skills/diagram-design/references/doctor.md) 为 Diagram Design 运行环境诊断。以该参考文档为准，不要在此重新实现其逻辑。

完整参数字符串：`$ARGUMENTS`

## 必需行为

1. 定位并应用 `references/doctor.md` 中的确切检查项和输出约定。
2. 保持此命令只读：不安装依赖、不编辑文件、不执行破坏性 git 操作。
3. 若某检查命令失败，捕获 stderr，按参考文档将该检查标记为 `warn` 或 `fail`，并继续执行剩余检查。
4. 打印紧凑摘要行及各检查状态，仅在需要时包含 `Next actions`。
5. 若传入 `--json`，追加参考文档定义的结构化 JSON 块。

仅报告本次运行中已验证的结果。