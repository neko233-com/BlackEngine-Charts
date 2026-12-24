# BlackEngine-Charts

BlackEngine 的纯 Wang 图表库，对标 Unity **XCharts Pro**：轴 + 系列 + 主题 +
dataZoom + tooltip 一套语义与命名，Unity 项目里的图表可以按原结构搬过来。

库不碰 GPU、不碰字体图集。它只把数据算成一层 `Shape` 流（矩形 / 折线 / 文字，
像素坐标），由宿主引擎的 Canvas 2D 或 GUI 批渲染器画出来。因此它能在
`BlackEngine-Camera2D`、`vbuilder`、编辑器工具里跑，也能完全无窗口跑单测。

## 命名空间映射

Wang 没有 `namespace` 关键字——一个模块就是一个扁平程序，且被 import 的模块
只导出函数、**不导出类型**。所以 XCharts 的命名空间树映射到「包 + 文件」结构：

| XCharts (C#) | BlackEngine-Charts (Wang) | 位置 |
| --- | --- | --- |
| `XCharts.Runtime` | `Charts.Runtime` | `src/Lib.wang`（包根，所有公开类型） |
| `XCharts.Runtime.Axis` | `Charts.Runtime.Axis` | `Axis`、`Scale`、`NiceScale()` |
| `XCharts.Runtime.Serie` | `Charts.Runtime.Serie` | `Serie`、`LineSeries()` / `BarSeries()` / `CandleSeries()` / `ScatterSeries()` |
| `XCharts.Runtime.Component` | `Charts.Runtime.Component` | 缩放/平移/提示：`SetZoom()`、`ZoomAt()`、`Pan()`、`TipAt()` |
| `XCharts.Runtime.Theme` | `Charts.Runtime.Theme` | `Theme`、`ThemeDark()`、`ThemeLight()`、`SetTheme()` |
| `XCharts.Runtime.Util` | `Charts.Runtime.Util` | `NiceNum()`、`FormatNumber()`、`Decimate()`、`ClampF()`、`LerpF()` |
| `XCharts.Runtime.Resource` | `Charts.Runtime.Resource` | `src/Resources.wang`（清单与主题 JSON 校验，不进运行时） |

三条硬规则：

- **公开类型只能写在 `Lib.wang` 里**——跨文件声明的类型对包的消费者不可见；
- 辅助*实现*可以拆文件，类型不行；
- `@Version("1")` 必须放在所有 `import` 之后，否则报 "imports cannot have annotations"。

## 快速开始

```wang
import "BlackEngine-Charts/src/Lib.wang" as ch;

let chart = ch.NewChart(640.0, 320.0);
ch.SetTheme(chart, ch.ThemeDark());

let close = ch.LineSeries(chart, "close", 0);           // 0 = 用主题调色板
let volume = ch.BarSeries(chart, "volume", 0xFF3366FF);

ch.Push(chart, close, 0.0, 101.4);
ch.Push(chart, close, 1.0, 102.8);
ch.Push(chart, volume, 0.0, 1200.0);

ch.SetZoom(chart, 0.6, 1.0);                            // 只看窗口后 40%
ch.Layout(chart);                                       // 重建 Shape 流

var i: int32 = 0;
while (i < ch.ShapeCount(chart)) {
    let s: ch.Shape = ch.ShapeAt(chart, i);             // 拷贝返回，不会借出
    // 交给引擎：s.Kind == SHAPE_RECT | SHAPE_POLYLINE | SHAPE_TEXT
    i += 1;
}
```

K 线：

```wang
let k = ch.CandleSeries(chart, "AAPL", 0);
ch.PushCandle(chart, k, open, high, low, close);        // 涨 CANDLE_UP，跌 CANDLE_DOWN
```

十字光标提示（按 band 吸附，不按最近点）：

```wang
let tip = ch.TipAt(chart, mouseX, mouseY, close);
if (tip.Ok) { /* tip.Index / tip.X / tip.Y / tip.Value / tip.Label */ }
```

## API

**图表生命周期** — `NewChart(w,h)`、`SetTheme`、`SetViewport`、`Layout`、
`ClearData`、`PointCount`、`ShapeCount`、`ShapeAt`。

**系列** — `LineSeries`、`BarSeries`、`CandleSeries`、`ScatterSeries`、`Push`、
`PushCandle`、`SerieColor`。

**饼图 / 环形图** — `PieSeries`、`SetPie(innerRatio, startRadians)`（inner 为 `0` 是饼图，
`0.55` 是环形），扇区按顺序取主题调色板，系列自带颜色则整块同色；0 值与负值跳过，
角度严格按数值占比，单扇区弧线细分上限 96 点。

**雷达图** — `RadarSeries`、`SetRadarRings(n)`。轴标签取系列的 `Xs`，半径按
`max(值) * 1.1` 归一化，每个系列各自闭合多边形；少于 3 个轴不绘制。

**多子图** — `AddPane(ratio)` 最多叠 4 个子图，共用同一条 X 窗口；`SetSeriePane(si, pane)`
把系列挪进指定子图，`PaneAt(i)`、`PaneCount`、`PaneValueToY(ch, pane, v)`、`SeriePane`、
`SerieCount` 用于查询。每个子图按自己可见的系列单独算 nice 刻度（成交量子图保留 0 基线），
各自绘制网格、Y 刻度与边框；X 标签只在最底部子图下方绘制一次；标线只画在主图（pane 0）。
子图间留 6 px 间隙，高度按 ratio 之和分配。

**图例 / 标线** — `SetLegend(true)` 在绘图区上方预留 18 px，为每个可见系列画
9×9 色块加名称；`AddMarkLine(v)` 在对应值处横贯一条 1 px 琥珀色标线并在左端写数值
（最多 16 条，`ClearMarkLines()` 清空）。笛卡尔与径向模式都生效。

**轴与刻度** — `NiceScale(min,max,splits)`、`ValueToY`、`BandToX`、`BandWidth`。
刻度用 Heckbert 的 1/2/5/10 nice number（与 XCharts 同族）；柱状图与 K 线强制
把 0 基线纳入可视区间，负值柱从零轴向下长。

**DataZoom** — `SetZoom(from,to)` 归一化 `[0,1]`、`ResetZoom`、
`ZoomAt(anchor,factor)`（锚点像素不动）、`Pan(delta)`。窗口夹在 `[0,1]`，
最小跨度 2%，不会被捏成 0。

**抽稀** — `Decimate(xs, ys, threshold)` 用 LTTB 返回保留索引，端点恒定保留。
50 万点实时行情，只画 2 千点。

**格式化** — `FormatNumber(v, decimals)` 自写定点格式化，不依赖宿主数字格式。

## 输出模型

渲染器只消费 `Shape`：

| Kind | 含义 | 使用字段 |
| --- | --- | --- |
| `SHAPE_RECT` | 网格线、柱体、K 线影线/实体、散点 | `X Y W H Color` |
| `SHAPE_POLYLINE` | 折线系列、轴框 | `Pts`（x,y 成对）、`Width`、`Color` |
| `SHAPE_TEXT` | Y 刻度文字、X 标签、图例、标线 | `X Y Text FontSize Color` |
| `SHAPE_POLYGON` | 饼图扇区、雷达面（填充，闭合） | `Pts`（x,y 成对）、`Color` |

颜色统一 `0xAARRGGBB`，用 `int64` 存（`int32` 高位溢出）。

## 测试

```bash
wang test          # 68 个用例：刻度、LTTB、几何、缩放、tooltip、主题、资源
wang check src/Lib.wang
```

## 现状

0.3.0（本次提交）：多子图（每子图独立刻度、共用 X 窗口），在 0.2.0 的
饼图 + 环形图、雷达图、图例、标线，以及 M1 的折线 / 柱状 / K 线 / 散点、
nice 刻度、类目 X 轴、LTTB 抽稀、dataZoom + pan + 锚点缩放、tooltip 命中、
深/浅主题、资源清单校验之上。

未做：动画、饼图与雷达的 tooltip、同子图内第二 Y 轴。
见 `src/resources/manifest.json` 的 `pending`。

## 实测性能

`wang run bench/Bench.wang`（解释器）对比 `wang build-bin bench/Bench.wang`（AOT 原生），
Mac mini M 系列，1280×720 画布：

| 场景 | AOT | 解释器 |
| --- | --- | --- |
| 4 万根 K 线，单子图 → 80,018 个 Shape | 18 ms | 515 ms |
| 4 万 K 线 + 4 万成交量柱，双子图 → 120,030 个 Shape | 17 ms | 741 ms |
| 2 千点双子图连续 200 次 Layout | 75 ms（每次 375 us） | 5 min 16 s（每次 26 ms） |
| LTTB 50 万点 → 2 千点 | 5 ms | 910 ms |

开销中心是 Shape 流：Layout 与 Shape 数线性相关，所以 4 万点不要直接画满 1280 px
（每根 0.03 px 宽，视觉上无意义），先 Decimate 或先缩放。

## Wang 所有权坑（改代码前先看）

1. 通过只读借用参数改内部状态（`ch.Series.Push(s)`、`ch.Dirty = true`）报
   `E_BORROW_WRITE`——把变更下沉成 `Chart` 的成员方法，自由函数只做转发；
2. 把借用参数存进字段（`self.Style = t`）报 `E_BORROW_ESCAPE`——逐字段复制到
   新对象里再存；
3. 直接返回列表元素（`return ch.Shapes.Get(i)`）同样报 `E_BORROW_ESCAPE`——
   见 `ShapeAt` 的拷贝返回。

值类型 `struct` 只允许 int / float32 / POD 字段，且不能作为 class 字段，所以
几何类型（`Rect`、`Shape`）用 class。

另外：Wang 字符串不支持 `\"` 转义，JSON 一律用 `r#"..."#` 原始字符串；wang-json
不接受浮点字面量（`11.0` 会 parse 失败），资源 JSON 里数字用整数。