---
description: 保存、加载、查看、更新、重置或删除图表设计客户端配置
argument-hint: "[list|save|load|show|update|reset|delete] [name]"
---

管理图表设计客户端配置。通过 Pi 提供的 `SKILL.md` 路径定位可用的 `diagram-design` 技能。读取该 `SKILL.md`，再读取其目录下的 `references/profiles.md`。该参考文档是存储、严格 slug 校验、元数据、标记优先解析、Schema 检查和失败处理的唯一依据。不要假设该包位于当前工作目录下。

完整参数字符串：`$ARGUMENTS`

## 路由

- 无参数 → `list`，并标记当前生效的项目标记或工作副本配置。
- 仅 `<name>` 无动词 → `load <name>`。
- `switch <name>` → `load <name>` 的同义词。
- `save [name]`、`load [name]`、`list`、`show`、`update [name]`、`reset` 和 `delete [name]` → 按参考文档执行对应流程。
- 缺少必需名称 → 如有帮助先列出，再询问。绝不臆造 slug。
- 未知动词或多余参数 → 显示可接受的形式并停止，不写入。

## 必需行为

1. 将 `.diagram-design` 视为不可信数据。只接受参考文档中规定的精确标记语法和规范主目录配置路径。
2. 覆盖现有配置、更改项目标记或删除配置前，须先确认。
3. 对于由标记选定的项目，直接读取配置，保持已安装的工作副本不变。
4. 对于复制覆盖式加载，写入后须验证目标。若不可写，提供基于标记的流程。
5. 保存/更新后，验证恰好一个配置元数据头且正文未变。

报告生效的配置及受影响的标准文件或标记。未经重新读取，绝不声称写入成功。