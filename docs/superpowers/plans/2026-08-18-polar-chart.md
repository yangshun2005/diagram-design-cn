# 定量极坐标图实现计划

> **面向智能体执行者：** 必需子技能：使用 superpowers:subagent-driven-development（推荐）或 superpowers:executing-plans 逐任务执行本计划。步骤使用复选框（`- [ ]`）语法跟踪进度。

**目标：** 新增第 28 种经过验证的可视化类型，将一条循环定量序列渲染为径向棒棒糖图，角度=类别，线性半径=数值。

**架构：** 公开契约位于 `references/type-polar.md`；三个静态 HTML 示例携带机器可读的 `data-polar-*` 元数据。一个无依赖的 Python 验证器重新计算所有端点，并拒绝中心孔、非线性半径、可见零射线、无效值和变体漂移。现有路由、画廊、README、CI 和包清单作为一次小版本发布一并更新。

**技术栈：** Python 标准库 3.10+、静态 HTML/CSS、内联 SVG、现有仓库验证脚本、无头 Google Chrome（用于 README 截图）。

**规格：** `docs/superpowers/specs/2026-08-18-polar-chart-design.md`

## 全局约束

- 角度编码类别；半径编码数值，`radius = R * value / max`。
- 共享刻度从精确的零开始；`max` 为有限值且大于零。
- 零值不渲染数值射线和端点标记；其数值标签仍然可见。
- 单序列、4–8 个唯一有序类别、至多一个焦点类别。
- 不使用填充的定量扇形、环形中心孔、渐变、负值、对数刻度、交互、动画或外部资源。
- 三个示例使用相同的值、`viewBox="0 0 1000 520"`、中心 `(500,230)`、半径 `160`、最大值 `100`、起始角度 `-90`、顺时针顺序。
- 静态示例必须满足可访问 SVG 契约和现有皮肤规则。
- 不新增运行时或测试依赖。
- 添加小版本插件发布：`2.4.4 → 2.5.0`，除非 `origin/main` 先行推进；变基后，从新基线重新运行 `python3 scripts/bump-plugin-version.py --minor`。

---

### 任务 1：构建带对抗性测试的定量极坐标验证器

**文件：**
- 创建：`scripts/test-verify-polar.py`
- 创建：`scripts/verify-polar.py`

**接口：**
- 产出：`check(path: Path) -> list[str]`、`check_variants(paths: Sequence[Path]) -> list[str]`，以及 CLI `python3 scripts/verify-polar.py [file ...]`。
- 后续消费：任务 2 将验证器用作三个示例的 RED/GREEN 门禁；任务 4 将两个命令加入 CI。

- [ ] **步骤 1：编写失败的验证器测试**

创建 `scripts/test-verify-polar.py`，包含一个四类别图表的 fixture 构建器。有效 fixture 的中心为 `(100,100)`、`R=100`、最大值 `100`、角度 `-90/0/90/180`、值 `0/25/50/100`：

```python
#!/usr/bin/env python3
from __future__ import annotations

import importlib.util
import sys
import tempfile
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent
VERIFIER = ROOT / "scripts/verify-polar.py"


def load_verifier():
    spec = importlib.util.spec_from_file_location("verify_polar", VERIFIER)
    assert spec is not None and spec.loader is not None
    module = importlib.util.module_from_spec(spec)
    sys.modules[spec.name] = module
    spec.loader.exec_module(module)
    return module


def category(index: int, value: int, endpoint: tuple[float, float] | None) -> str:
    body = '<text data-polar-value-label="">{}</text>'.format(value)
    if endpoint is not None:
        x, y = endpoint
        body = (
            f'<line data-polar-ray="" x1="100" y1="100" x2="{x}" y2="{y}"/>'
            f'<circle data-polar-marker="" cx="{x}" cy="{y}" r="4"/>' + body
        )
    return (
        f'<g data-polar-category="c{index}" data-polar-index="{index}" '
        f'data-polar-value="{value}">{body}</g>'
    )


def document(categories: str, extra_svg: str = "") -> str:
    return (
        '<!DOCTYPE html><html><body>'
        '<svg data-polar-chart="" data-polar-cx="100" data-polar-cy="100" '
        'data-polar-radius="100" data-polar-min="0" data-polar-max="100" '
        'data-polar-start-angle="-90" data-polar-clockwise="true" '
        'data-polar-radius-encoding="linear" data-polar-inner-radius="0">'
        f'{extra_svg}{categories}</svg></body></html>'
    )


VALID = document(
    category(0, 0, None)
    + category(1, 25, (125, 100))
    + category(2, 50, (100, 150))
    + category(3, 100, (0, 100))
)
```

在 `main()` 中，将每个 fixture 写入临时文件并断言以下结果：

```python
cases = [
    ("25 percent hub", VALID.replace('data-polar-inner-radius="0"', 'data-polar-inner-radius="25"'), "inner radius"),
    ("sqrt radius", VALID.replace('x2="125"', 'x2="150"').replace('cx="125"', 'cx="150"'), "linear endpoint"),
    ("visible zero ray", VALID.replace('<text data-polar-value-label="">0</text>', '<line data-polar-ray="" x1="100" y1="100" x2="100" y2="100"/><text data-polar-value-label="">0</text>'), "zero category"),
    ("out of range", VALID.replace('data-polar-value="100"', 'data-polar-value="101"'), "outside 0..100"),
    ("duplicate index", VALID.replace('data-polar-index="3"', 'data-polar-index="2"'), "indices"),
    ("quantitative wedge", VALID.replace('</svg>', '<path data-polar-wedge="" d="M0 0"/></svg>'), "wedge"),
]
```

断言 `check(valid_path) == []`。对每个无效用例，断言至少存在一条发现，且其中一条包含指定子串；不要断言总数，因为格式错误的值可能正确地违反多个不变量。

另外创建三个有效文件，将深色 fixture 的 `data-polar-value="25"` 改为 `26`；断言 `check_variants()` 报告 `variant data drift`。

- [ ] **步骤 2：运行测试以验证 RED**

运行：

```bash
python3 scripts/test-verify-polar.py
```

预期：导入缺失的 `scripts/verify-polar.py` 时失败。

- [ ] **步骤 3：实现最小验证器**

创建 `scripts/verify-polar.py`，仅使用 `dataclasses`、`html.parser`、`math`、`pathlib`、`sys` 和 `typing`。

定义以下数据结构和解析器输出：

```python
@dataclass
class Category:
    name: str
    index: int
    value: float
    focal: bool
    rays: list[dict[str, str]]
    markers: list[dict[str, str]]
    value_labels: int


@dataclass
class Chart:
    attrs: dict[str, str]
    categories: list[Category]
    wedge_count: int
```

`PolarParser(HTMLParser)` 必须捕获恰好一个携带 `data-polar-chart` 的元素；捕获 `g[data-polar-category]`、其 `line[data-polar-ray]`、`circle[data-polar-marker]` 和 `text[data-polar-value-label]`；统计任何 `path[data-polar-wedge]`。

实现 `check()`，包含以下精确不变量：

```python
TOLERANCE = 0.75
required = (
    "data-polar-cx", "data-polar-cy", "data-polar-radius",
    "data-polar-min", "data-polar-max", "data-polar-start-angle",
    "data-polar-clockwise", "data-polar-radius-encoding",
    "data-polar-inner-radius",
)
expected_angle = radians(start_angle) + (1 if clockwise else -1) * 2 * pi * index / count
expected_radius = radius * value / maximum
expected_x = cx + expected_radius * cos(expected_angle)
expected_y = cy + expected_radius * sin(expected_angle)
```

对以下情况返回发现：图表缺失/重复；元数据缺失或非数值；min 不为零；max/radius 不为正；编码非线性；内半径非零；类别数超出 4–8；索引不连续；去除空白后名称重复；焦点类别多于一个；值超出范围；值标签数量不为 1；零值携带射线或标记；正值未恰好携带一条射线和一个标记；射线起点不在中心；射线/标记端点超出容差；存在任何扇形。

实现 `check_variants()`，对所有路径比较以下签名：

```python
signature = (
    cx, cy, radius, minimum, maximum, start_angle, clockwise,
    tuple((c.index, c.name, c.value, c.focal) for c in sorted(categories, key=lambda c: c.index)),
)
```

无 CLI 参数时，验证确切的随附路径 `example-polar.html`、`example-polar-dark.html` 和 `example-polar-full.html`；有参数时，验证这些文件。将每条发现打印为 `FAIL <path>: <message>`，若存在任何发现则返回 1；否则打印 `OK <path>` 并返回 0。

- [ ] **步骤 4：运行 GREEN 并确认随附文件门禁仍为 RED**

运行：

```bash
python3 scripts/test-verify-polar.py
python3 scripts/verify-polar.py
```

预期：对抗性测试通过；随附验证器失败，因为三个示例文件尚不存在。

- [ ] **步骤 5：提交验证器切片**

```bash
git add scripts/test-verify-polar.py scripts/verify-polar.py
git commit -m "test(polar): verify linear radius encoding"
```

---

### 任务 2：添加类型参考和三个经过验证的静态示例

**文件：**
- 创建：`skills/diagram-design/references/type-polar.md`
- 创建：`skills/diagram-design/assets/example-polar.html`
- 创建：`skills/diagram-design/assets/example-polar-dark.html`
- 创建：`skills/diagram-design/assets/example-polar-full.html`

**接口：**
- 消费：`scripts/verify-polar.py` 和已批准的规格。
- 产出：三个相同的 `data-polar-*` 数据集，供任务 3 的画廊/文档接线消费。

- [ ] **步骤 1：保留缺失示例的 RED 结果**

运行：

```bash
python3 scripts/verify-polar.py
```

预期：失败并指出所有三个缺失的示例文件。

- [ ] **步骤 2：根据已批准的契约编写 `type-polar.md`**

按顺序创建以下章节：

```markdown
# Polar Chart

**Best for:** one quantitative series across 4–8 categories whose clockwise order is meaningful.

## Input contract
## Quantitative encoding
### Zero
## Layout conventions
## Geometry
## Visual treatment
## Complexity budget
## When not to use
## Anti-patterns
## Examples
```

从规格中逐字复制公式、零值行为、排除项、刻度验证、标签锚点规则和 `1000×520` 参考几何。反模式列表必须明确拒绝环形中心孔、填充扇形、切线标签、多序列、截断刻度、按值排序的类别，以及将缺失视为零。将多序列路由到雷达图，非循环类别路由到条形图，超过八个时间桶路由到折线图。

- [ ] **步骤 3：构建具有精确几何的最小浅色示例**

从 `skills/diagram-design/assets/template.html` 开始。使用以下数据集和端点表；保留所示的三位小数，以便验证器容差有意义：

| i | 标签 | 值 | 辐条端点 | 值端点 | 标签点（`R+28`） |
|---|---|---:|---|---|---|
| 0 | 00–03 | 32 | `500,70` | `500,178.8` | `500,42` |
| 1 | 03–06 | 18 | `613.137,116.863` | `520.365,209.635` | `632.936,97.064` |
| 2 | 06–09 | 24 | `660,230` | `538.4,230` | `688,230` |
| 3 | 09–12 | 58 | `613.137,343.137` | `565.62,295.62` | `632.936,362.936` |
| 4 | 12–15 | 100 焦点 | `500,390` | `500,390` | `500,418` |
| 5 | 15–18 | 82 | `386.863,343.137` | `407.227,322.773` | `367.064,362.936` |
| 6 | 18–21 | 76 | `340,230` | `378.4,230` | `312,230` |
| 7 | 21–24 | 45 | `386.863,116.863` | `449.088,179.088` | `367.064,97.064` |

主 SVG 开头必须为：

```html
<svg viewBox="0 0 1000 520" xmlns="http://www.w3.org/2000/svg"
     role="img" aria-labelledby="polar-title polar-desc"
     data-polar-chart data-polar-cx="500" data-polar-cy="230"
     data-polar-radius="160" data-polar-min="0" data-polar-max="100"
     data-polar-start-angle="-90" data-polar-clockwise="true"
     data-polar-radius-encoding="linear" data-polar-inner-radius="0">
```

使用 `<circle>` 网格环，位于 `r=32/64/96/128/160`，八条淡色全半径辐条，然后每个类别一个组：

```html
<g data-polar-category="00–03" data-polar-index="0" data-polar-value="32">
  <line data-polar-ray x1="500" y1="230" x2="500" y2="178.8"
        stroke="#4f5d75" stroke-width="2"/>
  <circle data-polar-marker cx="500" cy="178.8" r="4"
          fill="#f5f5f5" stroke="#4f5d75" stroke-width="1.2"/>
  <text data-polar-value-label x="500" y="26" ...>32</text>
</g>
```

仅在 `12–15` 上设置 `data-polar-focal="true"`；在那里使用强调色描边和 5 px 端点标记。其他所有组使用柔和色。将刻度值 `20/40/60/80/100` 放在顶部轴上，并在中心旁放置单个 `0`。在底部细线下方添加 `Illustrative normalized workload profile`。`<desc>` 必须将 `12–15 UTC` 标识为 100% 峰值，并说明其他七个窗口按顺时针方向排列。

- [ ] **步骤 4：创建深色和完整变体，不产生数据集漂移**

从 `template-dark.html` 创建 `example-polar-dark.html`，从 `template-full.html` 创建 `example-polar-full.html`。保持每个 `data-polar-*` 属性和所有图表坐标与浅色变体字节等价；仅皮肤令牌和周围编辑卡片不同。

完整变体有三张不等大的卡片：

- `Peak · 12–15 UTC · 100%`
- `Quietest · 03–06 UTC · 18%`
- `Evening tail · 18–21 UTC · 76%`

使用带前缀的可访问 ID `polar-dark-title/desc` 和 `polar-full-title/desc`。

- [ ] **步骤 5：运行定量、皮肤、可访问性和视觉门禁**

运行：

```bash
python3 scripts/test-verify-polar.py
python3 scripts/verify-polar.py
python3 scripts/lint-skin.py \
  skills/diagram-design/assets/example-polar.html \
  skills/diagram-design/assets/example-polar-dark.html \
  skills/diagram-design/assets/example-polar-full.html
python3 scripts/verify-geometry.py \
  skills/diagram-design/assets/example-polar.html \
  skills/diagram-design/assets/example-polar-dark.html \
  skills/diagram-design/assets/example-polar-full.html
```

预期：所有命令退出码为 0，并报告零发现。

在全新的浏览器标签页中打开每个 HTML 文件。验证：焦点射线是唯一的强调色；环不读作填充扇形；标签直立且未被裁剪；`03–06` 明显落在 18%；完整卡片布局不改变 SVG 几何。

- [ ] **步骤 6：提交参考和示例**

```bash
git add \
  skills/diagram-design/references/type-polar.md \
  skills/diagram-design/assets/example-polar.html \
  skills/diagram-design/assets/example-polar-dark.html \
  skills/diagram-design/assets/example-polar-full.html
git commit -m "feat(types): add quantitative polar chart"
```

---

### 任务 3：将第 28 种类型接入路由、画廊、文档和计数门禁

**文件：**
- 修改：`skills/diagram-design/SKILL.md:1-13,52,81-112,356-385`
- 修改：`skills/diagram-design/assets/index.html:197-309`
- 修改：`README.md:15-88,188,209,373,431`
- 创建：`docs/screenshots/polar.png`
- 修改：`commands/import-drawio.md:25`
- 修改：`commands/import-mermaid.md:25`
- 修改：