---
description: 保存、加载、查看、更新、重置或删除 diagram-design 客户端配置
argument-hint: "[list|save|load|show|update|reset|delete] [name]"
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
---

按照 [`skills/diagram-design/references/profiles.md`](../skills/diagram-design/references/profiles.md) 管理 Diagram Design 客户端配置。该参考文档是存储、严格 slug 校验、元数据、标记优先解析、Schema 检查和失败处理的唯一依据。不要在此重新实现或放宽其规则。

完整参数字符串：`$ARGUMENTS`

## 路由

- 无参数 → `list`，并标记当前生效的项目标记或工作副本配置。
- 仅 `<name>` 无动词 → `load <name>`。
- `switch <name>` → 等同于 `load <name>`，尽管简短的参数提示中省略了 `switch`。
- `save [name]`、`load [name]`、`list`、`show`、`update [name]`、`reset` 和 `delete [name]` → 执行参考文档中对应的确切流程。
- 缺少必需名称 → 在有用时先列出，再询问。绝不臆造 slug。
- 未知动词或多出参数 → 显示可接受的形式并停止，不写入。

## 必需行为

1. 在读取当前安装的技能目录中的 `style-guide.md` 之前，先解析该目录；不要假设仓库检出就是当前安装。
2. 将 `.diagram-design` 视为不可信数据。只接受参考文档中描述的精确标记语法和规范主目录配置路径。
3. 覆盖现有配置、更改项目标记或删除配置前必须确认。绝不因为命令是从脚本调用的就跳过确认。
4. 对于由标记选中的项目，直接读取配置，保持已安装的工作副本不变。
5. 对于复制覆盖式加载，写入后验证目标。若不可写，提供基于标记的流程。
6. 保存/更新后，验证恰好一个配置元数据头且正文未变。

报告生效的配置以及受影响的标准文件或标记。未重新读取前，绝不声称写入成功。