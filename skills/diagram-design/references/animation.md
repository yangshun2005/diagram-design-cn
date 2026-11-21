# 可选动画

动画用于解释完整的静态图，绝不承担补充缺失含义的职责。仅在明确要求动效，或动效能实质性说明顺序、累积、评估、包含关系或传播时，才加载本参考文档。否则使用 `none` 模式，交付静态 HTML。

## 模式

每个图选择一个模式，通过 `data-motion-mode="none|reveal|step|loop"` 指定。

| 模式 | 行为 | 控件 / 实现 | 用途 |
|---|---|---|---|
| `none` | 完整稳定的图 | 无 JavaScript | 默认、打印、截图、导出、减少动效回退（播放控件不可用） |
| `reveal` | 一次确定性自动播放，结束时完整 | ≤5s 时仅用 CSS；否则使用作用域控制器 | 简短的有序说明；绝不自动重播 |
| `step` | 暂停的语义状态 | 最小内联 JS，提供播放、暂停、重播、上一步、下一步 | 教学、对比、策略追踪 |
| `loop` | 一个装饰性标记重复，不改变含义 | 默认仅用 CSS | 轻量流动提示；周期 ≥3s |

只有 `loop` 会重复。队列状态、打字、字段值、策略结果、包含关系和审计条目使用 `reveal` 或 `step`，并最终完整呈现。

`reveal` 是唯一被认可的自动播放模式：在明确要求动效时，可在初始加载时运行一次，之后保持完整。它不会在视口重新进入时重启，也不会在没有明确重播操作时重启。

## 静态优先增强契约

1. **源内容完整。** 每个语义节点、标签、连接线、状态和结果在增强前都已在 HTML/SVG 中可见。只有 `.motion-ready` 下的选择器可以隐藏或变换它们。
2. **稳定捕获。** 初始 `data-frame="static"`、`?motion=static`、打印、无 JS 和独立 SVG 导出都暴露完整帧，并隐藏控件/装饰性标记。不要在任意延迟后捕获。
3. **CSS 负责呈现。** 外观和移动使用 CSS 过渡/关键帧。最小内联 JavaScript 仅用于绑定显式控件、更新步骤/状态属性、调度确定性步骤，以及更新专用实时状态区域。禁止发起请求、注入标记、测量路径，或修改语义图标签或值。
4. **单一时钟。** 使用 `--motion-fast: 160ms`、`--motion-step: 480ms`、`--motion-hold: 720ms`，且 `--motion-total` ≤ `8000ms`；延迟由整数步推导。禁止随机、弹簧或过渡事件计时。
5. **显式顺序。** 为条目标记 `data-motion-item data-step="N"`，N 为 1–8 的整数步。DOM 顺序遵循叙述顺序。每步最多进入两个条目。
6. **稳定结束。** 完成时暴露所有条目并设置 `data-frame="end"`。重播先重置到步骤 0。暂停清除待定定时器，恢复时从同一步继续。
7. **作用域状态。** 控件仅作用于最近的 `[data-motion-root]`；ID、定时器、实时区域和步骤状态绝不跨图边界。
8. **故障安全启动。** JavaScript 仅在控件绑定且初始渲染成功后添加 `.motion-ready`。在此之前发生脚本错误时，完整源内容保持可见。

## 语义原语

每个原语除颜色外，还具有文本、计数、符号、图案或轮廓。

| 原语 | 机制 | 静态 / 减少动效结果 | 限制 |
|---|---|---|---|
| **路径绘制** | 装饰性重复路径，`pathLength="1"` 并动画 dash offset | 带标签的基础连接线保持可见 | ≤2 条路径；一条激活 |
| **交错显现**（阶段显现） | `data-motion-item` + 不透明度/位移 ≤8px | 所有阶段可见 | ≤8 步，12 个条目 |
| **队列计数器**（队列累积） | 稳定槽位；条目显现加可见数字计数 | 最终队列和计数可见 | ≤5 个条目；不重排 |
| **打字 / 字段填充** | 完整可访问字符串；裁剪的装饰性覆盖层或带标签行显现 | 完整文本/字段一次性可见 | ≤32 个打字字符或 6 个字段 |
| **策略评估**（规则评估） | 有序规则行，带文本状态和当前行轮廓 | 每个状态和结果可见 | 3–6 条规则；2 条追踪 |
| **流动标记** | 固定路径上的 `aria-hidden` 标记 | 标记隐藏；连接线保留 | 一个标记；循环 ≥3s |
| **包含关系** | 先显现子项，再显现持久带标签边界 | 子项和边界可见 | 一次边界过渡 |
| **审计追加** | 按时间顺序显现行；稳定时间戳/序列 | 完整有序日志可见 | ≤5 个追加行 |

不要动画布局坐标、连接线路由、`viewBox`、节点尺寸或语义文本。避免缩放、视差、弹跳、抖动、发光、粒子和无限闪烁。

```css
:root {
  --motion-fast: 160ms;
  --motion-step: 480ms;
  --motion-hold: 720ms;
  --motion-total: 3600ms; /* 五步 × 保持时间；按图设置 */
  --motion-ease: cubic-bezier(.2,.8,.2,1);
}
.motion-ready [data-motion-item] {
  opacity: .12;
  transform: translateY(8px);
  transition: opacity var(--motion-step) var(--motion-ease),
              transform var(--motion-step) var(--motion-ease);
}
.motion-ready [data-motion-item].is-visible,
.motion-ready[data-frame="end"] [data-motion-item] {
  opacity: 1;
  transform: none;
}
[data-motion-controls][hidden] { display: none !important; }
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.001ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.001ms !important;
    scroll-behavior: auto !important;
  }
  [data-motion-item] { opacity: 1 !important; transform: none !important; }
  [data-motion-decorative] { display: none !important; }
  [data-motion-controls] { display: none !important; }
}
@media print {
  [data-motion-controls], [data-motion-decorative] { display: none !important; }
  [data-motion-item] { opacity: 1 !important; transform: none !important; }
}
```

## 交互控件与键盘

每个交互式 `step` 图都在 SVG 外提供原生按钮：**播放、暂停、重播、上一步、下一步**。使用 `data-motion-action="play|pause|replay|prev|next"`，目标 ≥44×44px，可见焦点，不可用操作显示禁用状态，播放/暂停状态使用 `aria-pressed`。

当焦点在动效根内时：`ArrowRight` 前进，`ArrowLeft` 后退，`Home` 重置，`End` 完成，`Space` 在焦点不在原生控件上时切换播放/暂停，未修饰的 `R` 重播。按住 Control、Command 或 Alt 时绝不拦截 `R`。不要从输入框、链接或无关区域捕获按键。帧变化时绝不移动焦点。

提供可见说明和一个作用域内的 `role="status" aria-live="polite" aria-atomic="true"`。将该实时区域放在动效根内但在 `[data-motion-controls]` 外，这样为减少/静态状态隐藏控件时不会隐藏播报。播报用户操作，如“第 3 步，共 5 步：首次分歧”；不要播报每个自动播放帧。控件仅作用于最近的 `[data-motion-root]`。

使用 [`assets/template-motion.html`](../assets/template-motion.html)，不要另造控制器。其内联控制器是可执行的实现契约：逐字复制该脚本主体。皮肤 linter 会拒绝修改过或额外的控制器，即使它们带有 `data-diagram-controls`。替换图内容和带 slug 前缀的 ID，但保留控制器及其状态/控件属性。

## 减少动效、颜色与可访问性

- `prefers-reduced-motion: reduce` 在完整静态帧初始化，禁用并隐藏所有播放控件，隐藏装饰性运动，并暴露 `data-motion-state="reduced"` 以及播放不可用的状态文本。它绝不在完整帧旁呈现部分步骤播报。
- SVG 的 `<title>` 和 `<desc>` 描述完整含义，而非动画。交互说明保持为可见 HTML 文本。
- 装饰性覆盖层带有 `aria-hidden="true" focusable="false"`。语义文本在可访问性树中只出现一次。
- 状态绝不只靠颜色：策略使用符号 + `PASS/FAIL/SKIPPED/NOT REACHED`；队列显示计数；活动阶段使用编号/标签/轮廓。
- 任何内容不得每秒闪烁或改变亮度超过三次。

## 复杂度与确定性计时

动效不提高静态图预算：≤8 个语义步骤（目标 3–6），≤12 个标记条目，≤2 个同时显现，≤2 条绘制路径，一个流动标记循环，160–600ms 过渡，400–1200ms 保持，≤24px 位移，自动播放总计 3–8s。

位移限制有一个作用域例外：爆炸轴测图中的零件可沿正上方移动恰好其爆炸距离，即声明的 `--lift`，`scripts/verify-exploded.py` 会对照其几何检查（`type-exploded.md`）。该图中其他任何内容移动不超过 24px，其他所有类型保持限制。

声明 `data-step-count`；不要从过渡事件推断步骤。将 `--motion-total` 设为步骤数 × `--motion-hold`，并保持在 8 秒预算内。每个根使用一条 `setTimeout` 链，其保持时间从 `--motion-hold` 推导，在暂停/重播/页面隐藏时以及渲染最终步骤后立即清除，语义播放绝不使用 `setInterval`。当 `document.visibilityState` 变为隐藏时暂停，之后不追赶。`?motion=step&step=N` 可暴露精确的零时长帧用于视觉回归，仅当 `N` 是从 0 到 `data-step-count` 的非负十进制整数；缺失、小数、负数和超预算值保持正常播放。

最终状态捕获契约是同步的：`?motion=static`、`<html data-motion="static">` 或模式 `none` 暴露每个语义条目，隐藏控件和装饰性覆盖层，并设置 `data-frame="static"`。捕获前等待 `document.fonts.ready`。渲染裁剪验证器在比较编写与溢出释放绘制前使用同一静态 URL。同一 URL、视口、字体和设备缩放下的两次捕获必须像素一致；禁止随机延迟、生成 ID、时钟和运行时路径测量。

## 导出与验证

PNG 和 SVG 导出是静态最终状态产物，除非用户明确请求命名步骤。捕获前，打开 `?motion=static`，等待 `document.fonts.ready`，并断言 `data-frame="static"`。SVG 提取省略 HTML 控件和脚本；源可见语义标记保证结果完整。

运行：

```bash
python3 scripts/verify-motion.py path/to/animated-diagram.html
python3 scripts/test-verify-motion.py
python3 scripts/lint-skin.py path/to/animated-diagram.html
```

验证器检查模式/状态声明、连续步骤、动效预算、完整 SVG 命名、无 JS 源可见性、装饰性可访问性、完整控件集、实时状态、减少动效/打印 CSS、键盘处理、页面隐藏暂停、有界静态/测试覆盖、最终步骤立即停止，以及精确的规范控制器身份。标记为 `aria-hidden="true"` 的根 SVG 图标免于图命名检查，但文档仍需一个可访问 SVG（策略追踪示例恰好一个）。其对抗性测试会变异规范模板，以证明每种失败都被拒绝。

然后在浏览器中验证：

1. 禁用 JavaScript：完整图保持可见且有意义。
2. 模拟 `prefers-reduced-motion: reduce`：最终状态完整，播放控件隐藏且禁用，DOM 状态显示播放不可用。
3. 仅用键盘：Tab 到达每个原生控件；Enter/Space 操作它；Left/Right/Home/End 步进而不移动焦点。
4. 暂停、恢复并重播两次：顺序和最终状态一致。
5. 在 `document.fonts.ready` 后捕获 `?motion=static` 两次：像素稳定。
6. 打印预览加 PNG/SVG 导出：控件和装饰性标记不存在，而所有语义标签和关系保留。

## 反模式

- 未请求的自动播放、超出单次认可 `reveal` 运行的自动播放、视口重新进入，或无休止的语义循环。
- 空白/部分的无 JS 或减少动效帧。
- 用动效挽救过密或无标签的静态图。
- 仅用色相编码通过/失败、队列满或结果。
- 远程脚本、通用应用逻辑、运行时几何或重复语义文本。
- 在挂钟延迟而非显式静态覆盖时捕获。