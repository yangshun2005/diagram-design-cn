# 甘特图

**最适合：** 项目计划和路线图——具有明确开始和结束日期的任务，按阶段分组。当读者需要一眼看清时间重叠、并行轨道和里程碑顺序时使用。

如需任务工期、关键路径和总浮动时间，请使用[进度网络图](type-schedule-network.md)。其固定的 ES/EF/LS/LF 网格和无环完成-开始约束与本视图相互独立。

## 布局约定

- **左侧标签列：** x=20–200（180px）。任务名称使用 `node-name` 角色，11px 600。阶段标签使用 `eyebrow` 角色，7px，置于每组上方。
- **时间轴区域：** x=200–960（760px）。时间轴从左→右延伸。
- **行高：** 每个任务 40px。每个条形占 h=24px，在行内居中（顶部内边距 8px）。
- **时间轴：** `arrow-label` 角色，8px 周/月标签，位于 x=200+i×pitch，y=56（紧邻第一行任务上方）。y=64 处有一条细线分隔。
- **阶段分组：** 每个阶段的行后方有一个淡色区域矩形（与架构区域相同的模式），左上边距处有 eyebrow 标签。使用 `ink @ 0.02` 填充，`ink @ 0.10` 描边。
- **焦点任务条：** 1 个条形使用 accent 填充/描边（关键交付物或关键路径任务）。其余全部：muted 填充 @ 0.15，muted 描边。
- **今天/里程碑标记：** 可选，在当前周 x 位置使用 `muted` 的垂直虚线。

### 任务条模式

```svg
<!-- Non-focal task -->
<rect x="X_start" y="ROW_Y+8" width="DURATION_PX" height="24" rx="4"
      fill="{muted @ 0.15}" stroke="{muted}" stroke-width="1"/>
<text x="X_start+8" y="ROW_Y+25" fill="{ink}" font-size="10" font-weight="600"
      font-family="{node-name}">Task name</text>

<!-- Focal task -->
<rect x="X_start" y="ROW_Y+8" width="DURATION_PX" height="24" rx="4"
      fill="{accent @ 0.12}" stroke="{accent}" stroke-width="1"/>
<text x="X_start+8" y="ROW_Y+25" fill="{accent}" font-size="10" font-weight="600"
      font-family="{node-name}">Key task</text>
```

像素时长：`(end_week - start_week) × pitch`。Pitch = timeline_width / total_weeks。

## 反模式

- 超过 12 个任务（拆分为子计划或折叠为阶段级视图）。
- 每个阶段超过 5 条并行轨道（重叠不可读）。
- v1 中任务之间的依赖箭头（仅在必要时添加；标签使用注释图元）。
- 条形标签中包含开始/结束日期（改为放在 x 轴或 tooltip 注释中）。
- 所有条形视觉权重相同（焦点任务必须突出）。

## 示例

- `assets/example-gantt.html` — 极简浅色
- `assets/example-gantt-dark.html` — 极简深色
- `assets/example-gantt-full.html` — 完整编辑风格