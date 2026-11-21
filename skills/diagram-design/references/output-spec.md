# Draw.io 导入输出规范 — 格式 × 尺寸 × 细节 × 受众

四个维度决定导入的图表最终变成什么。**在**重绘**之前**设定好它们——它们会改变交付物、布局、字号阶梯、节点数量和措辞，事后调整就意味着重绘。

| 维度 | 它回答的问题 | 默认值 |
|---|---|---|
| **格式** | 这个文件最终落在哪里？ | `html` |
| **尺寸** | 画布多大，读者离得多远？ | `doc-inline` |
| **细节层级** | 复现每个元素，还是压缩？ | `balanced` |
| **受众** | 措辞应该多技术化？ | `mixed` |

从请求中能明确推断的选择就直接推断（例如"给我的演示文稿用"意味着幻灯片预设）。对任何仍然模糊且重要的点，提一个简洁的问题。如果用户不在意，使用上面的默认值，并说明你用了哪些。

---

## 1. 格式

| 格式 | 交付物 | 保留 | 丢弃 |
|---|---|---|---|
| `html` | 自包含的 `.html`（默认） | 页眉、图表、摘要卡片、页脚、实时字体 | 无 |
| `svg` | 与源文件同目录的 `.svg` | `<svg>` 节点、矢量文本 | 编辑性外壳；离线工具中字体会被替换 |
| `png` | 按 `device_scale_factor` 输出的 `.png` | 浏览器渲染的精确像素 | 矢量可编辑性 |
| `html+png` | 两者 | — | — |

始终先生成 HTML——`svg` 和 `png` 是**从**它通过 [`export.md`](export.md) 生成的。绝不要直接手写 SVG 文件；HTML 是唯一事实来源，也是品味门禁（SKILL.md §9）唯一针对的产物。

按目的地选择：

| 目的地 | 格式 | 尺寸预设 |
|---|---|---|
| 博客文章、README、文档站点 | `html`（嵌入）或 `png` | `doc-inline` |
| Keynote / PowerPoint / Google Slides | `png` @2 | `slide-16x9` |
| Figma / Illustrator / 进一步编辑 | `svg` | `fit` |
| X / LinkedIn / OG 链接卡片 | `png` @2 | `social-og` |
| 打印讲义、PDF 演示 | `png` @3 | `print-a4-landscape` |
| Confluence / Notion / 内部 wiki | `png` @2 | `doc-wide` |

---

## 2. 尺寸

预设设定 SVG 的 `viewBox`。下面每个值都能被 4 整除，因此 SKILL.md §7 的网格规则仍然成立。

| 预设 | viewBox | 宽高比 | PNG @2 | 字号阶梯 | 用途 |
|---|---|---|---|---|---|
| `doc-inline`（默认） | `0 0 960 600` | 8:5 | 1920×1200 | standard | 文章或 README 中正文宽度的图表 |
| `doc-wide` | `0 0 1280 720` | 16:9 | 2560×1440 | standard | 全宽文档、wiki 页面 |
| `slide-16x9` | `0 0 1280 720` | 16:9 | 2560×1440 | presentation | 演示幻灯片，投影 |
| `slide-4x3` | `0 0 1024 768` | 4:3 | 2048×1536 | presentation | 旧版演示模板 |
| `social-og` | `0 0 1200 632` | ~1.9:1 | 2400×1264 | presentation | 链接预览卡片 |
| `social-square` | `0 0 1080 1080` | 1:1 | 2160×2160 | presentation | 信息流帖子、轮播 |
| `print-a4-landscape` | `0 0 1120 792` | ~1.41:1 | @3 → 3360×2376 | print | A4 横向，96dpi 下约 10mm 边距 |
| `print-a3-landscape` | `0 0 1584 1120` | ~1.41:1 | @3 → 4752×3360 | print | A3 横向，96dpi 下约 10mm 边距 |
| `print-letter-landscape` | `0 0 1056 816` | ~1.29:1 | @3 → 3168×2448 | print | US Letter 横向 |
| `fit` | 由内容推导 | 任意 | @2 | standard | 矢量交付；无固定画框 |

### 在窄屏上保持画布

SVG 在手机上保持可读宽度，而不是缩小塞进去，所以 `min-width` 是**所用预设的 viewBox 宽度**——不是固定数字。把它钉得更低，整张图会缩小并连带字号阶梯一起缩：`doc-wide` 1280 viewBox 上 12px 的节点名钉在 900 时实际绘制为 8.4px，低于本规范设定的所有下限，而屏幕上没有任何提示。

这么宽的画布必须在某处滚动。把它放进一个自行滚动的包装器，否则文档会横向滚动，右侧节点消失，除非读者想到去找它们：

```html
<div class="diagram-container">
  <svg viewBox="0 0 960 600" …> … </svg>
</div>
```

```css
.diagram-container { width: 100%; overflow-x: auto; }
svg { width: 100%; min-width: 960px; display: block; }
```

两种情形需要额外注意。居中的网格或 flex 项会按 SVG 的 max-content 宽度定尺寸，于是包装器的 `width: 100%` 相对这个宽项解析，永远不会滚动——给该项设 `max-width: 100%; min-width: 0`。当祖先元素是 `overflow: hidden`（窗口外壳、被裁剪的卡片）时，SVG 会被截断而不是滚动：没有滚动条，没有页面溢出，页面溢出检查报告文件干净，因为内容是被销毁而非溢出。包装器必须位于该祖先**内部**。

纸张没有滚动条，所以在纸上同一个包装器是裁剪而非滚动。在打印时释放两者，让图缩放适配——小但完整胜过清晰但被截断。规则必须放在 `svg` 规则**之后**，因为媒体查询不增加特异性，后面的普通规则会胜出：

```css
@media print {
  .diagram-container { overflow-x: visible; }
  svg { min-width: 0; }
}
```

`scripts/lint-render.py --all` 在 390px 下渲染每个模板，并在以下情况失败：页面溢出、无法到达的被裁剪 SVG、缺少本地滚动器，或 `min-width` 与 viewBox 不一致——包括缺失的情况，那会让 SVG 缩进手机并连带字号阶梯一起缩。

### 推导 `fit`

将内容边界框**向上**取整到下一个 4 的倍数，然后加上固定外壳：每边 40px 外边距，底部再加 60px 给图例条。绝不要让内容触碰 viewBox 边缘。

### 各尺寸类的字号阶梯

节点名会随画布增大而相对缩小——要抵制这一点。让阶梯随预设缩放，使投影幻灯片从后排仍可读。

| 角色 | standard | presentation | print |
|---|---|---|---|
| 标题（Instrument Serif） | 28 | 40 | 32 |
| 节点名（Geist 600） | 12 | 16 | 12 |
| 子标签（Geist Mono） | 9 | 12 | 9 |
| 箭头标签（Geist Mono） | 8 | 12 | 8 |
| 眉标 / 标签（Geist Mono） | 8 | 8 | 8 |
| 节点框最小高度 | 48 | 64 | 48 |
| 节点间最小间距 | 24 | 40 | 24 |

这些表中命名的字体族属于默认皮肤，也是 `scripts/verify-docs-sync.py` 将每个尺寸绑定到的对象。在自定义皮肤下，将它们读作 [`style-guide.md`](style-guide.md) 中的 `title`、`node-name`、`sublabel`、`arrow-label` 和 `eyebrow` 角色；类型引用将这些角色写作 `{node-name}` 等。

每个 `font-size` 要么是所用预设上述角色值之一，要么是以下命名例外之一：

| 例外 | 字体 | 尺寸 |
|---|---|---|
| 密集注释：图例键、坐标轴刻度、图表数据标签、来源行、框内标签 | Geist Mono 或 Geist regular | 7 到 11，允许半步 |
| 图表系列或行名：条形类别、折线或凹凸系列、甘特行、矩阵表头 | Geist 600 | 10 到 11 |
| 分组或实体标题 | Geist 600 | 14 |
| 不透明度 ≤0.08 的装饰性水印数字 | 任意 | 任意 |

例外与其旁的字体绑定，包括字重：Geist 600 或更重是节点名的声音，更轻的 Geist 是注释。所以 Geist 600 的节点名不能借用密集注释范围低至 7，Geist Mono 刻度不能借用保留给标题的 14。图表行以同样的 Geist 600 声音承载名称，处于阶梯没有对应行的层级，这就是它有自己的例外而非缩小许可的原因：`type-bar.md`、`type-gantt.md` 和 `type-line.md` 都将该名称设为 10 或 11。

其他任何情况都是图表中的 bug，不是新尺寸。唯一常设的豁免是下面的封闭清单。

### 已登记的遗留尺寸

十六个文件中共三十三个声明尺寸早于本契约。它们记录在此，使上述规则精确而非空想，并被冻结，使清单不能悄悄增长。`scripts/verify-docs-sync.py` 将这些行与文件对照读取，若某个获得一个阶梯外尺寸、丢失一个、或从磁盘消失则失败。

每个都按其承载的字体登记，因为那是扫描检查的内容。它先分类每个元素，通过样式表解析 `class` 属性、将 `var(--font-mono)` 解析回它命名的字体族、将 `{node-name}` 令牌解析到拥有它的阶梯行，然后只应用对该字体开放的例外。规范角色尺寸保持为一个并集，所以任何角色阶梯上的尺寸无论出现在哪里都合规。字体无法读取的元素得不到任何例外。它读取 `<svg>` 及其中元素所穿的任何 CSS 规则，所以图表周围的散文不算图表类型。

| 文件 | 尺寸 | 它们是什么 |
|---|---|---|
| `assets/example-data-flow.html` | Geist Mono 5, Geist Mono 6 | 芯片文本和角色标签，均在 CSS 中设置 |
| `assets/example-data-flow-dark.html` | Geist Mono 5, Geist Mono 6 | 芯片文本和角色标签，均在 CSS 中设置 |
| `assets/example-data-flow-full.html` | Geist Mono 5, Geist Mono 6 | 芯片文本和角色标签，均在 CSS 中设置 |
| `assets/example-nested.html` | Instrument Serif 14, Instrument Serif 14 | 两处斜体衬线旁注 |
| `assets/example-nested-dark.html` | Instrument Serif 14, Instrument Serif 14 | 两处斜体衬线旁注 |
| `assets/example-nested-full.html` | Instrument Serif 14, Instrument Serif 14 | 两处斜体衬线旁注 |
| `assets/example-paved-road-animated.html` | Geist 600 13 | 边界节点名 |
| `assets/example-process.html` | Geist Mono 6 | 角色芯片 |
| `assets/example-process-dark.html` | Geist Mono 6 | 角色芯片 |
| `assets/example-process-full.html` | Geist Mono 6 | 角色芯片 |
| `assets/example-quadrant-consultant.html` | Geist 600 13 | `tspan` 中的内联点字形 |
| `assets/example-queue-animated.html` | Geist 600 13, Geist 600 22, Geist 600 24 | 状态说明和两个填充计数器 |
| `assets/example-treemap.html` | Geist 600 7, Geist 600 7, Geist 600 13, Geist 600 13 | 两个单元格索引字形和两个单元格名 |
| `assets/example-treemap-dark.html` | Geist 600 7, Geist 600 7, Geist 600 13, Geist 600 13 | 两个单元格索引字形和两个单元格名 |
| `assets/example-treemap-full.html` | Geist 600 7, Geist 600 7, Geist 600 13, Geist 600 13 | 两个单元格索引字形和两个单元格名 |
| `references/type-treemap.md` | Geist 600 13 | 文档化模式的单元格名行 |

新图表不在此处获得行。将其中之一纳入阶梯是对已发布示例的视觉更改，应放在自己的 PR 中。

演示阶梯意味着更少的节点——64px 框中的 16px 名称会吃掉画布。如果 `slide-16x9` 布局放不下，那是尺寸维度在告诉你细节维度设得太高；降一个层级而不是缩小字号。

### 安全区域

- **所有预设：** 40px 外边距；图例条是底部 60px，那里不放其他东西。
- **`social-og`：** 每边保持外侧 64px 空白——链接卡片裁剪在各平台不可预测。
- **`slide-*`：** 如果演示模板有页脚栏，保持底部 80px 空白；不确定就问。

---

## 3. 细节层级

源有多少存活。这是一个*计数*维度——它管多少元素通过，不管它们如何措辞（那是 §4）。

| 层级 | 节点 | 边 | 子标签 | 存活内容 |
|---|---|---|---|---|
| `faithful`（詳細） | ≤24，分区 | ≤32 | 每个端口、协议、版本 | 源中每个不同组件。仅精确重复合并。 |
| `balanced`（默认） | ≤12 | ≤16 | ≤4 个节点上的技术子标签 | 承载故事的组件；叶簇各折叠为一个节点。 |
| `simplified`（簡略） | ≤7 | ≤9 | 无 | 能力及其顺序。基础设施消失。 |

`balanced` 和 `simplified` 位于标准复杂度预算内（SKILL.md §7）。**`faithful` 故意超出它**——那是代价，并附带条件：

1. **分区是强制的。** 超过 9 个节点时，每个节点属于一个带标签的区域（2–4 个区域，细线边框，`paper-2` 填充，左上角等宽大写区域标签）。未分区的 20 节点图是接线图，不是示意图。
2. **连接器规则不放松。** SKILL.md §6 规则 1–5 在 24 节点时仍适用。如果无法在不重叠的情况下布线，你就超过了真实上限——拆分。
3. **超过 24 个节点，拆分。** 产出一个概览（区域作为节点，`balanced` 语法）加上每个区域一个细节图。命名为 `<base>-overview.html`、`<base>-<zone>.html`。绝不交付 40 节点的单画布。
4. **强调色保持 2 个。** 更多节点从不换来更多焦点元素。

### 降级阶梯

当源超过层级允许时，按此顺序削减，一旦低于预算就停止。绝不临时削减。

1. **装饰性单元格**——便利贴、自由浮动文本、标题块、水印、源自带的图例。（值得保留的笔记变成注释标注——最多 2 个，见 [primitive-annotation.md](primitive-annotation.md)。）
2. **精确重复**——N 个相同的工作者/副本/分片变成一个节点，标记为 `Worker ×N`。
3. **叶簇**——子节点全为叶的容器折叠为容器：`Core Services` 替换它的三个框。提取器在*可折叠组*下列出这些。
4. **不改变故事的度-1 汇点**——监控钩子、日志桶、归档层。
5. **横切基础设施**——日志、指标、密钥、CI。在 `simplified` 下这些不问即去；在 `balanced` 下最多保留一个，且仅当图表就是关于它时。
6. **仍然超出？** 拆分为概览 + 细节。拆分胜过缩小。

步骤 2–6 中削减的任何内容都记入保真度账本（§5）。步骤 1 无需报告。

---

## 4. 受众层级

独立于细节维度：同样的 12 个节点对平台团队和对指导委员会的命名不同。细节设定*多少*；受众设定*它们叫什么*。

| 受众 | 节点名 | 子标签 | 边标签 | 绝不 |
|---|---|---|---|---|
| `engineer` | 精确的服务 / 组件名 | 协议、端口、版本、镜像标签 | `POST /v2/orders`、`SQL`、`gRPC` | 像"连接到"这样的模糊动词 |
| `mixed`（默认） | 组件名，展开缩写 | 仅在改变决策时写技术 | 普通动词——`verifies`、`writes`、`notifies` | 端口、版本、内部代号 |
| `executive` | 能力和结果 | 无 | 业务动词——`approves`、`pays out` | 供应商名、基础设施、协议 |

示例——同一节点在三种受众下：

| 受众 | 节点名 | 子标签 |
|---|---|---|
| `engineer` | `Auth Service` | `JWT · RS256 · :8443` |
| `mixed` | `Auth Service` | `token check` |
| `executive` | `Sign-in` | — |

在每个受众层级都成立的两条规则：

- **绝不编造细节来填槽。** 如果输入命名了