---
description: 将图表设计 HTML 文件导出为源文件旁的 .svg 和 .png
argument-hint: <html-file> [--svg-only|--png-only] [--scale=N] [--output=<path>] [--registry]
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
---

将 `$1` 处的图表 HTML 导出为 `.svg` 和/或 `.png`，遵循 [`skills/diagram-design/references/export.md`](../skills/diagram-design/references/export.md) 中记录的过程。以该参考文档为准——不要在此重新实现逻辑。对请求的格式运行打包的 `skills/diagram-design/scripts/export_svg.py` 和 `skills/diagram-design/scripts/export_png.py` 辅助脚本。如果存在 `--registry`，还需遵循 [`skills/diagram-design/references/export-registry.md`](../skills/diagram-design/references/export-registry.md) 生成元数据附属文件——这是与上述 SVG/PNG 光栅化相互独立的流程。

完整参数字符串：`$ARGUMENTS`

## 默认行为

- **无格式标志（什么都不传，或只传 `--scale`/`--output`）且无 `--registry`：** 在源文件旁同时生成 `.svg` 和 `.png`（例如 `diagram.html` → `diagram.svg` + `diagram.png`）。`--svg-only` 或 `--png-only` 将图像输出限制为该单一格式。
- PNG 以 `device_scale_factor=2` 渲染。
- **单独给出 `--registry`，且未同时给出 `--svg-only` 和 `--png-only` 时，*仅*生成 registry JSON。** 上述 SVG/PNG 默认行为不适用，且仅 registry 调用从不需要 Playwright。若要在生成 registry 的同时得到图像，需显式添加 `--svg-only` 或 `--png-only`。

## 标志

- `--svg-only` — 仅生成 SVG。完全跳过 Playwright。
- `--png-only` — 仅生成 PNG。
- `--scale=N` — 用 `1` 到 `4` 之间的有限数字覆盖 PNG 设备缩放因子，包括 `1.25` 等小数值。默认 `2`。
- `--output=<path>` — 覆盖输出基础路径；格式扩展名会被追加。当两种格式都生成时，对两者均生效。
- `--registry` — 生成 `<basename>.registry.json`，即每个块的 `data-block-*` 属性的元数据附属文件。遵循 [`skills/diagram-design/references/export-registry.md`](../skills/diagram-design/references/export-registry.md)，该流程独立于上述 SVG/PNG 光栅化——从不需要 Playwright。单独使用时（见默认行为），它是*唯一*的输出。与 `--svg-only` 或 `--png-only` 组合，可在同一次调用中同时生成图像。

## 必需行为

1. **未提供源路径** → 询问用户要导出哪个 `.html` 文件。不要猜测。
2. **源文件为 `assets/index.html`**（画廊，单文件包含多个 SVG）→ 拒绝并询问具体是哪个图表文件。参见参考文档的边界情况章节。
3. **源文件没有 `<svg>` 块** → 拒绝并告知用户；不要写入任何内容。
4. **请求 PNG 但未安装 Playwright** → 原样展示参考文档中的安装说明并停止。**不要**自动安装。
5. **请求 PNG 但 `--scale` 为非数字或非有限值，或超出 1–4 闭区间** → 拒绝。该范围内的数值有效。
6. **同时提供 `--svg-only` 和 `--png-only`** → 以互斥为由拒绝。
7. **请求 `--registry` 但源文件没有 `data-block-id` 属性** → 拒绝并告知用户；不要生成空的或不完整的 registry 文件。参见 export-registry 参考文档的边界情况章节。
8. **`--registry` 是唯一给出的标志**（无 `--svg-only`/`--png-only`）→ 仅生成 registry JSON。不要同时生成 SVG/PNG，也不要检查 Playwright——仅 registry 调用必须能在完全未安装 Playwright 的主机上成功。

生成输出后，向用户报告文件路径和大小。