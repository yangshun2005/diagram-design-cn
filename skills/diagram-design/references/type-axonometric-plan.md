# 轴测平面图

**最适合：** 从斜上方俯视的一层楼或一个场地，以及其上所立之物。带房间和家具的办公楼层、带建筑和道路的园区、带分区的仓库、店铺布局。当读者需要在单一视图中看清房间或建筑之间的相对关系及其用途时使用。

**不适用此类型：**

- 沿轴拆开单个物体的各部分 → **爆炸轴测图**（`type-exploded.md`）。平面图只有一块底板，没有东西爆炸。
- 无地理位置的包含关系 → **嵌套图**（`type-nested.md`）。
- 软件运行位置 → **部署图**（`type-deployment.md`）。
- 房间与容量列表 → 表格。

## 投影

与爆炸轴测图相同的 2:1 二测投影，来自同一个函数：

```python
def iso(x, y, z, ox, oy):
    """Model point to SVG point. (ox, oy) is where model (0, 0, 0) lands."""
    return ox + x - y, oy + (x + y) / 2 - z
```

每个元素都是立在底板上的圆角棱柱：墙壁、家具和建筑取 `r = 0`，树冠取 `r = w / 2`。`type-exploded.md` § 投影 涵盖角部椭圆和面矩阵；仓库中的 `scripts/build-axonometric-plan-examples.py` 用同一套辅助函数构建所有随附示例。

## 布局约定

- **底板：** 一块楼板（6 单位）或一个场地（8 单位，小圆角）。一切都立在底板上，不超出其边缘。
- **墙壁：** 厚 6 单位，在桌面高度处剖切，约 22 单位，使墙壁不遮挡房间。门是墙上的缺口。墙壁相接不重叠：一面墙穿过交接处，另一面墙止于其表面。
- **家具和建筑：** 底板上的盒子，使用房屋面着色（`type-exploded.md` § 面与线）。高度彼此成比例。两个占地轮廓永不重叠。
- **平面标记：** 道路、小径和地面色块作为无厚度的平面填充（`ink` 0.07）置于底板顶面。虚线中心线（`ink` 0.25，`6,5`）可标记道路。
- **货架：** 高货架是 `rack` 类型的盒子，使用房屋着色，每 14 单位一条搁板线，每 30 单位一根立柱。货架排沿 x 方向排列，使读者看到受光面和排间通道。
- **树木：** 树冠圆柱位于短树干上方 8 单位处，树冠顶部用 `rule-solid` 浅色或 `soft` 深色。树木是绿化，保持小尺寸并避开所有占地轮廓。
- **绘制顺序：** 先底板，再平面标记，然后所有盒子从后到前。用拓扑排序：当 A 完全位于 B 之后（`A.x1 <= B.x0` 或 `A.y1 <= B.y0`）且屏幕轮廓重叠时，A 先于 B 绘制。单纯的 `x + y` 排序在长墙上会失败。
- **画框：** 画布宽 1000，底板居中。viewBox 高度跟随底板及其最高盒子，加 48px 顶部边距。

### 标签

- 房间和建筑用水平标签命名：名称用 `node-name` 角色，600 字重，12px，位于 `sublabel` 角色的 8px 副标签上方，置于不透明 `paper` 底衬上，带 `rule` 细线，高 32px，宽度向上取整到 4 的倍数。
- 房间标签位于房间内的空地上。建筑标签位于其屋顶上。标签在所有盒子之后绘制，墙壁不会切断它们。
- 标签互不重叠。先移到空地，再考虑缩短名称。
- 每个名称一两个词。不用引线，不用编号图例。

### 焦点元素

一个房间或一栋建筑使用强调色。焦点房间的地面获得 `accent` 色调和强调标签；焦点建筑获得强调色面渐变和强调标签。焦点房间内的家具保持中性，使强调色只标记一个对象。

## 可选动效

分阶段建设的场地可用 `assets/template-motion.html` 中的固定控制器以 `reveal` 模式逐阶段显示建筑。每栋建筑及其标签组成一个 `data-motion-item`，其 `data-step` 为所属阶段，每步最多两个。建筑下落 16px 就位并淡入，在 `animation.md` 的 24px 限制内。

平面图也可按区域同样揭示。给每个区域的家具一个 `step`，构建器将每个阶段绘制为一组连续的盒子（它在深度排序中将一个阶段收缩为一个节点，因此若某阶段必须绘制在静态墙的两侧则构建失败），并在所有盒子之后绘制该阶段房间标签的一组。即每阶段两个动效项，在每步两个的限制内。墙壁和未分阶段的房间保持静态。静态、无 JavaScript、减少动效、打印和导出状态显示完成的场地。

## 元数据契约

`scripts/verify-axonometric-plan.py` 根据每个元素的声明重新投影：

- 图形：一个 `<g data-axo-plan data-origin="ox oy">`。
- 底板：一个 `<g data-plate data-rect="x0 y0 x1 y1 r" data-z="0" data-t="t">`。
- 每个盒子：一个 `<g data-box>`，带 `data-rect`、`data-z`（底板顶面，树冠为上方 8）、`data-h`、`data-kind`（`wall`、`furniture`、`building`、`tree`、`rack`），建筑还需 `data-name`。其第一个 path 为 `data-role="silhouette"`。
- 每个房间：一个 `<g data-room data-name data-rect>`。
- 每个标签：一个 `<g data-role="tag" data-name data-at="x y z">`，含底衬 `<rect>` 和 `<text data-role="name">`。其完整文本（包括内联 `<tspan>` 后代）必须匹配标签的 `data-name`。该点位于其所命名房间内底板顶面处，或建筑屋顶上。
- 焦点房间或建筑带 `data-focal`。

轮廓验证器在现有绝对 M/L/A/Z 路径契约内接受带符号十进制和科学计数法坐标。每个操作数必须有限；投影顶点、圆角半径和弧标志仍会检查。这不增加相对路径命令。

## 反模式

- 全高墙壁遮挡其后房间。
- 底板上盒子重叠，或盒子伸出底板边缘。
- 仅按 `x + y` 绘制，导致长墙画在其前方家具之上。
- 标签倾斜到地面平面、标签重叠，或图形下方有编号图例。
- 焦点房间及其家具都使用强调色。
- 底板或盒子上使用渐变、阴影或发光。

## 示例

- `assets/example-axonometric-plan.html`：办公楼层，极简浅色
- `assets/example-axonometric-plan-dark.html`：办公楼层，极简深色
- `assets/example-axonometric-plan-full.html`：办公楼层，完整编辑风格
- `assets/example-axonometric-plan-campus.html`、`-dark`、`-full`：带道路、树木和按阶段标记建筑的园区场地平面图
- `assets/example-axonometric-plan-coffee-shop.html`、`-dark`、`-full`：带入口和排队柱、浓缩咖啡吧台、圆桌、厨房和洗手间的咖啡店
- `assets/example-axonometric-plan-warehouse.html`、`-dark`、`-full`：带装卸门、高货架、拣货区、打包站和发货码头的履约楼层
- `assets/example-axonometric-plan-campus-animated.html`：逐阶段建成的园区
- `assets/example-axonometric-plan-coffee-shop-animated.html`、`assets/example-axonometric-plan-warehouse-animated.html`：每层楼分三阶段逐区域揭示