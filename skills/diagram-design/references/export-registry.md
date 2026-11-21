# 导出块注册表（`--registry`）

为可追溯块分解图的 `data-block-*` 元数据生成机器可读的 `.registry.json` 附属文件。**仅手动执行——绝不在未提示时运行，且仅在指定 `--registry` 时运行。**

## 触发条件

在以下情况加载本文件：

- 用户调用 `/diagram-design:export-diagram <html-file> --registry`（单独使用，或与 `--svg-only`/`--png-only`/`--scale`/`--output` 组合使用）。
- 用户以自然语言要求获取可追溯块分解图（见 [`semantic-patterns.md` § 8](semantic-patterns.md)）背后的块元数据、ID 列表、注册表或可追溯性数据，且要求以结构化数据而非图片形式提供。

本参考仅管辖 `--registry`。SVG/PNG 栅格化是独立流程——见 [`export.md`](export.md)。两者可在同一次命令调用中运行，但不共享逻辑；应视为相互独立，而非后者的扩展。

## 范围

注册表仅捕获源 HTML 的 `data-block-*` 属性中已编写的内容（定义见 [`semantic-patterns.md` § 8](semantic-patterns.md)）——不多不少。它是**投影，而非第二事实来源**：JSON 中的每个值都必须能追溯到文件中字面存在的属性值。本流程绝不从图文本、节点位置或自身判断中推断、概括或补充块的记录。

仅适用于使用可追溯块分解模式的图（携带 `data-block-id` 的 Tree 节点）。其他任何图——包括未使用该模式的普通 Tree 图——都没有可提取的块；见*边界情况*。

## JSON Schema

```json
{
  "source": "example-tree-block-decomposition.html",
  "blocks": [
    {
      "id": "PAY-001",
      "name": "Payment Gateway",
      "output": "Settled transaction record",
      "constraint": "Every transaction reaches exactly one terminal state",
      "impl": "src/payments/gateway/"
    },
    {
      "id": "PAY-001-01",
      "parent": "PAY-001",
      "name": "Card Authorization",
      "input": "Raw card details from checkout",
      "output": "Authorization token or decline",
      "constraint": "Never persists a raw card number",
      "assumption": "Runs behind the PCI-scoped boundary",
      "impl": "src/payments/authorization/"
    }
  ]
}
```

- `source` — 生成注册表所用 HTML 文件的基名。
- `blocks` — 每个携带 `data-block-id` 的节点对应一条记录，按文档顺序排列：即匹配节点在源文件中出现的顺序，绝不按父节点重新排序。逐行编写的树（先所有 Tier 1 节点，再所有 Tier 2 节点）按该行顺序导出；只有深度优先编写的树才按深度优先导出。
- `id`、`name` — 始终存在；该模式中的每个块都要求这两个属性。
- `parent` — 仅非根块存在，遵循 `data-block-parent` 自身"缺失即根"的约定。根块省略该键，绝不写 `null`。
- `input`、`output`、`constraint`、`assumption`、`impl` — 仅当该节点上存在对应的 `data-block-*` 属性时才存在。完全省略该键，而非写入空字符串。

无其他键，也无生成时间戳：注册表旨在按需重新生成并在版本控制中做差异比较，实时时钟字段会使对相同源的两次运行产生不同输出。来源与日期来自 git 历史，而非文件自身内容。

## 流程

1. 读取源 HTML 文件。
2. 找到所有携带 `data-block-id` 属性的元素。没有该属性的节点不属于该模式——静默跳过，包括在混合了模式与非模式 Tree 节点的图中。
3. 对每个匹配节点，读取 `data-block-id`、`data-block-parent`、`data-block-name`、`data-block-input`、`data-block-output`、`data-block-constraint`、`data-block-assumption`、`data-block-impl`——取其中存在的属性。将 `data-block-name` 映射到 JSON 键 `name`；其余通过去掉 `data-block-` 前缀映射。
4. 逐字保留属性值——除周围空格外不做修剪，不改变大小写，不重新格式化 `impl` 路径。
5. 按上文*JSON Schema*定义的文档顺序组装 `blocks` 数组。
6. 写入源文件旁的 `<basename>.registry.json`（例如 `example-tree-block-decomposition.html` → `example-tree-block-decomposition.registry.json`）。若用户向父导出命令提供了显式 `--output` 路径，则遵循该路径。

## 边界情况

- **源中任何位置都没有 `data-block-id` 属性**：拒绝并告知用户；不要写入空的 `{"blocks": []}` 文件。这很可能是对完全不使用该模式的图请求了 `--registry`——应如实说明。
- **`data-block-id` 值重复**：按文档顺序输出每个匹配记录；不去重、不择一。重复 ID 是 `scripts/verify-block-registry.py` 应捕获的正确性问题，而非由导出静默解决。
- **`data-block-parent` 指向文件中不存在的 ID，或存在父级循环**：完全按编写原样输出数据，包括损坏或循环的引用。理由同重复项——导出镜像源；`scripts/verify-block-registry.py` 是结构检查，运行它是单独的显式步骤，`--registry` 本身并不隐含此步骤。
- **源为 `assets/index.html`**（画廊）：拒绝，与 SVG/PNG 路径相同——询问具体是哪个图文件。
- **`--registry` 与 `--svg-only` 或 `--png-only` 组合**：输出相互独立——在请求的栅格/矢量格式之外，额外生成注册表 JSON。`--registry` 与 `--scale` 无交互；它不产生图像。

## 本流程绝不执行的操作

- 校验 ID 唯一性、父级解析或循环。那是 `scripts/verify-block-registry.py` 的职责——将其作为独立步骤运行，导出并不隐含此步骤。
- 将块的元数据与其绘制位置或连接线几何关联。这完全超出注册表范围，不仅是推迟——JSON 是元数据投影，而非几何审计。
- 写入生成时间戳、工具版本或任何非字面来源于 `data-block-*` 属性的字段。
- 修改源 HTML。
- 在未显式传入 `--registry` 时自动生成 `.registry.json`。每次调用均手动执行，与 SVG/PNG 导出相同。