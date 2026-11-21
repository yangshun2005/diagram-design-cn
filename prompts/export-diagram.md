---
description: 将图表设计 HTML 文件导出为 SVG 和 PNG
argument-hint: "<html-file> [--svg-only|--png-only] [--scale=N] [--output=<path>] [--registry]"
---

将 `$1` 处的图表 HTML 导出为 `.svg` 或 `.png`。通过 Pi 公布的 `SKILL.md` 路径定位可用的 `diagram-design` 技能。读取该 `SKILL.md`，再读取其所在目录下的 `references/export.md`。以该参考文档为准。针对所需格式，运行技能目录下的 `scripts/export_svg.py` 和 `scripts/export_png.py`。不要假定该包位于当前工作目录下。若存在 `--registry`，还需读取同一目录下的 `references/export-registry.md` 并遵循其说明生成元数据 sidecar——这与上述 SVG/PNG 光栅化是独立流程。

完整参数字符串：`$ARGUMENTS`

## 默认行为

- 无格式标志（无任何标志，或仅有 `--scale`/`--output`）且无 `--registry`：在源文件旁同时生成 `.svg` 和 `.png`（例如 `diagram.html` → `diagram.svg` + `diagram.png`）。`--svg-only` 或 `--png-only` 将图像输出限制为单一格式。
- PNG 以 `device_scale_factor=2` 渲染。
- 仅给出 `--registry`，且未同时给出 `--svg-only` 或 `--png-only`：只生成 registry JSON——上述 SVG/PNG 默认行为不适用，且无需 Playwright。需显式添加 `--svg-only` 或 `--png-only` 才会同时生成图像。

## 标志

- `--svg-only` — 仅生成 SVG。跳过 Playwright。
- `--png-only` — 仅生成 PNG。
- `--scale=N` — 用 `1` 到 `4` 之间的有限数值覆盖 PNG 设备缩放因子，包括 `1.25` 等小数值。默认 `2`。
- `--output=<path>` — 覆盖输出基础路径；追加格式扩展名。
- `--registry` — 生成 `<basename>.registry.json`，即每个块 `data-block-*` 属性的元数据 sidecar。无需 Playwright。单独使用时（见默认行为）为唯一输出；与 `--svg-only` 或 `--png-only` 组合可同时生成图像。

## 必需行为

1. 无源路径 → 询问用户要导出哪个 `.html` 文件。不要猜测。
2. 源文件为 `assets/index.html` → 拒绝；要求指定具体图表文件。
3. 源文件缺少 `<svg>` → 拒绝；不写入任何内容。
4. 请求 PNG 但无 Playwright → 原样显示参考文档中的安装说明；停止。不要自动安装。
5. 请求 PNG 但 `--scale` 非数值或非有限，或值超出 1–4 闭区间 → 拒绝。该范围内的小数值有效。
6. 同时提供 `--svg-only` 和 `--png-only` → 以互斥为由拒绝。
7. 请求 `--registry` 但源文件无 `data-block-id` 属性 → 拒绝；不写入任何内容。依据 export-registry 参考文档的边界情况章节。
8. `--registry` 是唯一给出的标志（无 `--svg-only`/`--png-only`）→ 仅生成 registry JSON；不要同时生成 SVG/PNG，也不要检查 Playwright。

导出后，报告输出路径及大小。