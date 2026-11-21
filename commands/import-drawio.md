---
description: 将 draw.io 文件重绘为指定格式、尺寸和细节级别的编辑级图表
argument-hint: <drawio-file> [--format=html|svg|png|html+png] [--size=<preset>] [--detail=faithful|balanced|simplified] [--audience=engineer|mixed|executive] [--type=<diagram-type>] [--page=N|NAME|all] [--variant=light|dark|full] [--output=<path>]
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
---

将 `$1` 处的 draw.io 文件按本技能的设计系统重绘为图表，遵循 [`skills/diagram-design/references/import-drawio.md`](../skills/diagram-design/references/import-drawio.md) 和 [`skills/diagram-design/references/output-spec.md`](../skills/diagram-design/references/output-spec.md)。以这些参考文档为准——不要在此处重新实现逻辑。

完整参数字符串：`$ARGUMENTS`

支持 `.drawio`、`.drawio.xml`、`.xml`、`.drawio.png` 和 `.drawio.svg`。

## 默认值

- `--format=html` — 在源文件旁生成自包含的 HTML 文件。
- `--size=doc-inline` — `viewBox 0 0 960 600`。
- `--detail=balanced` · `--audience=mixed`。
- `--variant=light` — 最简浅色模板。
- 单页文件自动选用唯一页面；多页文件会列出页面并询问使用哪一页。
- 类型由提取的结构推断；`--type` 可强制指定
  [`SKILL.md` §3](../skills/diagram-design/SKILL.md) 中的某个视觉类型。

## 参数

- `--format` — `html`（默认）、`svg`、`png` 或 `html+png`。非 HTML 格式通过 `references/export.md` 从 HTML 生成，绝不手工编写。
- `--size` — `output-spec.md` §2 中的任意预设：`doc-inline`、`doc-wide`、`slide-16x9`、`slide-4x3`、`social-og`、`social-square`、`print-a4-landscape`、`print-a3-landscape`、`print-letter-landscape`、`fit`。
- `--detail` — `faithful`（≤24 个节点，分区）、`balanced`（≤12）、`simplified`（≤7）。
- `--audience` — `engineer`、`mixed`、`executive`。控制措辞，不控制元素数量。
- `--type` — 强制指定图表类型，而非推断。
- `--page` — 页面索引、页面名称或 `all`（每页一个文件）。
- `--variant` — `light`、`dark` 或 `full` 编辑级模板。
- `--output` — 输出基础路径；扩展名按格式追加。

## 必需行为

1. **未提供文件** → 询问是哪个 `.drawio` 文件。不要猜测。
2. **始终先定位已安装的技能并运行 `<skill-dir>/scripts/drawio_extract.py`。** 绝不要假设技能位于当前工作目录下，也绝不要直接读取 `.drawio` 文件——大多数文件是压缩的，原始 XML 只是噪音。
3. **提取器以非零状态退出** → 原样报告其消息并停止。
4. **摘要显示 0 个节点** → 源文件仅为图片或已加密。说明情况；索取原始文件。不要编造内容。
5. **多页文件且未指定 `--page`** → 列出各页面及其节点/边数量，并询问使用哪一页。
6. **请求的细节级别在请求的尺寸下无法实现**（例如在 `slide-16x9` 下对 40 个节点的源使用 `faithful`）→ 在绘制前说明，并建议总览 + 分区详情。
7. **`--detail=faithful` 超过 9 个节点** → 对布局分区；超过 24 个节点，拆分为总览 + 详情文件。
8. **绝不沿用源文件的坐标、颜色或字体。** 输出是按项目 `style-guide.md` 皮肤重绘的图表。
9. 写入前运行 SKILL.md §9 的品味检查门和 `output-spec.md` §6 的检查清单。

写入文件后，报告路径、尺寸、使用的四个调节参数以及保真度台账（合并、折叠或丢弃了什么）。