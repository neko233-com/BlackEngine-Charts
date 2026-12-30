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
import "BlackEngine-Charts/src/Lib.wang" as Charts;

const chart = Charts.NewChart(640.0, 320.0);
Charts.SetTheme(chart, Charts.ThemeDark());

const close = Charts.LineSeries(chart, "close", 0);           // 0 = 用主题调色板
const volume = Charts.BarSeries(chart, "volume", 0xFF3366FF);

Charts.Push(chart, close, 0.0, 101.4);
Charts.Push(chart, close, 1.0, 102.8);
Charts.Push(chart, volume, 0.0, 1200.0);

Charts.SetZoom(chart, 0.6, 1.0);                            // 只看窗口后 40%
Charts.Layout(chart);                                       // 重建 Shape 流

var i: int32 = 0;
while (i < Charts.ShapeCount(chart)) {
    const s: Charts.Shape = Charts.ShapeAt(chart, i);             // 拷贝返回，不会借出
    // 交给引擎：s.Kind == SHAPE_RECT | SHAPE_POLYLINE | SHAPE_TEXT
    i += 1;
}
```

K 线：

```wang
const k = Charts.CandleSeries(chart, "AAPL", 0);
Charts.PushCandle(chart, k, open, high, low, close);        // 涨 CANDLE_UP，跌 CANDLE_DOWN
```

十字光标提示（按 band 吸附，不按最近点）：

```wang
const tip = Charts.TipAt(chart, mouseX, mouseY, close);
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

**第二 Y 轴** — `SetSerieAxis(si, 1)` 把系列挪到该子图右侧轴；右轴独立算 nice 刻度，
标签画在绘图区右侧，左轴保持自己的范围与 0 基线。`AxisValueToY(ch, pane, axis, v)`
可把任一轴的值映射成像素。按子图生效，所以 MACD 子图也能有独立右轴。

**自动 LOD** — 默认开启（`SetLod(false)` 关闭）。当可见带宽小于 1 px 时，K 线按像素列
聚合成一根 OHLC 柱（open 取首根、close 取末根、high/low 取极值，尖峰不会丢），折线按
像素列每列取一点。1280 px 画布上 4 万根 K 线从 80,018 个 Shape 降到 2,422 个，观感不变。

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
| `SHAPE_TEXT` | Y 刻度文字、X 标签、图例、标线 | `X Y Text FontSize Color Align`（Align：0 左 / 1 中 / 2 右） |
| `SHAPE_POLYGON` | 饼图扇区、雷达面（填充，闭合） | `Pts`（x,y 成对）、`Color` |

颜色统一 `0xAARRGGBB`，用 `int64` 存（`int32` 高位溢出）。

## 测试

```bash
wang test          # 128 个用例：刻度、LTTB、几何、缩放、tooltip、标签、
                   # 动画、SVG 导出、多子图、双轴、LOD、主题、资源
wang check src/Lib.wang
```

## 动画

XCharts 式缓动入场，库内不起定时器，由宿主帧循环驱动：

```wang
Charts.SetAnimation(chart, 600);      // 装填，进度从 0 开始
Charts.Advance(chart, dtMs);         // 每帧调用
Charts.Layout(chart);                // 重新产出 Shape 流
Charts.FinishAnimation(chart);       // 直接跳到终帧（如中途换数据）
```

`AnimationProgress()` 返回**缓动后**的值（`EaseOutCubic`，`[0,1]`），`Progress`
驱动全部发射器，所以每类系列各自动得有理：折线/柱状/K 线/散点是渐进显露，饼图
按角度扫开，雷达从中心向外扩张。没调 `SetAnimation()` 的图是静态的，`Progress` 恒为 1。

## 条目标签（饼图扇区 / 雷达轴名）

```wang
Charts.SetSerieLabel(chart, pieSerie, 0, "AAPL");   // 单条
Charts.SetSerieLabels(chart, radarSerie, axes);     // 整组
```

饼图有标签时，图例显示扇区名而不是系列名；雷达有标签时，名字画在外圈顶点上。

## 饼图 / 雷达 tooltip

`PieTipAt(px,py,serie)` 在环内做角度命中，返回 `Ok/Index/Value/Label`（百分比）；
`RadarTipAt(px,py,serie)` 取夹角最近的轴（半径 15% 内有效）。

## 平滑线 / 面积填充 / 堆叠柱

```wang
Charts.SetSmooth(chart, serie, 1.0);   // Catmull-Rom 重采样，0 = 直线折线
Charts.SetArea(chart, serie, true);    // 半透明填充到零轴/基线
Charts.SetStack(chart, serieA, 0);     // 同一个 stack id 即堆叠，刻度按总和算
Charts.SetStack(chart, serieB, 0);
```

平滑每段重采样 2~8 个子段（够手机宽度用，不多画），并把三次曲线的溢出夹回刻度区间，
不会戳出绘图区。堆叠柱按声明顺序累加，且始终把 0 基线留在视野内，所以成交量/MACD
这类正负混合的子图也能直接堆。

## 仪表盘

```wang
Charts.SetGauge(chart, 0.0, 100.0, 210.0, -30.0);  // min, max, 起角, 止角
Charts.SetGaugeWidth(chart, 18.0);
const si = Charts.GaugeSeries(chart, "RSI", 0xFF4C9AFF);
Charts.Push(chart, si, 0.0, 62.0);
```

画马蹄形轨道（默认 240 度）、刻度点、随 `Progress` 扫动的数值弧，中心是大号数值 +
系列名。数值自动夹在 `[min,max]`，几何按画布自适应。

## 标题 / 轴名 / tooltip 框

```wang
Charts.SetTitle(chart, "AAPL · 1D", "悬停查看");
Charts.SetAxisName(chart, "交易日", "美元");
Charts.Hover(chart, px, py);   // 在该列画出 tooltip 框 + 十字线
Charts.ClearHover(chart);
```

tooltip 是画进 Shape 流的框，不依赖引擎 UI：`Hover()` 记录指针位置，下一次
`Layout()` 输出底色矩形、每个可见直角坐标系列一行（`名称  数值`）和竖直十字线。
靠近右边缘时自动翻到光标左侧，且不会超出画布。图例现在最多换行 4 行，并相应压缩
绘图区，12 条系列也不会把图例挤出屏幕。

## 接引擎（Batch.wang）

`src/Batch.wang` 把 Shape 流压成 GPU 真正吃的东西 —— 一份交错的三角形顶点表 +
合并后的 draw call，避免 8 万次绘制调用：

```wang
import "BlackEngine-Charts/src/Batch.wang" as MeshBatch;

const mesh = MeshBatch.Pack(chart);          // 数据变了才重打包，不是每帧
// mesh.Verts: x, y, r, g, b, a（float64，每顶点 6 个，颜色 0..1）
// mesh.Calls: { First, Count, Color } —— 连续同色三角形合并成一次调用
// mesh.Labels: 交给引擎字体图集的文本，永不进顶点缓冲
```

AOT 实测（`wang run tools/Engine.wang`）：

| 图 | shapes | 顶点 | 三角形 | draw call | 文本 |
| --- | --- | --- | --- | --- | --- |
| 4 万 K 线，LOD 开，1280×720 | 2,422 | 14,466 | 4,822 | 130 | 11 |
| 4 万 K 线，LOD 关 | 80,018 | 480,042 | 160,014 | **3** | 11 |
| 4 万 K + 4 万量柱，双子图 | 42,434 | 254,508 | 84,836 | 133 | 16 |
| 环形饼图，12 扇区带标签 | 36 | 648 | 216 | 24 | 12 |
| 200 点双折线 + tooltip | 32 | 2,454 | 818 | 8 | 19 |

4 万 K 线打包一次 0.68 ms（100 次 68 ms），所以拖拽缩放时每帧重打包也在 1 ms 内。

喂给 BlackEngine 的 `render/DrawBatches.Plan` 就是一次拷贝：按
`count = mesh.Verts.Len()` 预留顶点，按 6×f32 写入，然后每个 `Call` 加一条
`primitive = 4`（三角形）的绘制。文本走引擎的 BMFont/图集，库本身不含字体。

## SVG 导出

`src/Svg.wang` 的 `ToSvg(chart) -> string` 把 Shape 流写成独立 `.svg`（rect /
polyline / polygon / text，带 `fill-opacity` 与 `text-anchor`）。不碰 GPU、不需要
字体图集，适合文档、CI 比对和肉眼验收：

```bash
wang run tools/Samples.wang     # 产出 samples/*.svg 与 samples/index.html
```

## 现状

0.8.0（本次提交）：接引擎 —— `Batch.Pack()` 输出交错三角形顶点表 + 同色合并的
draw call（8 万 shapes 压到 3 次调用），文本单独作为 label 列表交给引擎字体。

0.7.0：标题/副标题、轴名、带十字线的 tooltip 框、可换行图例 ——
金融教学 app 需要的 XCharts Pro 能力到此补齐。

0.6.0：Catmull-Rom 平滑线、面积填充、堆叠柱、带扫动动画的仪表盘 ——
补完金融教学 app 目标下的 XCharts Pro 功能清单。

0.5.0：动画状态机 + 全系列缓动入场、饼图/雷达 tooltip、条目标签、
文字对齐、右轴动态留白、SVG 导出适配器与可跑样例画廊，在 0.4.0 的第二右轴 +
自动 LOD、0.3.0 的多子图、0.2.0 的饼图/环形图 + 雷达 + 图例 + 标线，以及 M1 的
折线 / 柱状 / K 线 / 散点、nice 刻度、类目 X 轴、LTTB 抽稀、dataZoom + pan +
锚点缩放、tooltip 命中、深/浅主题、资源清单校验之上。

`src/resources/manifest.json` 的 `pending` 已清空。

未做：原生 Canvas2D / BlackEngine 渲染绑定（Shape 流是契约，SVG 是当前的落地验证）。

## 实测性能

`wang build-bin bench/Bench.wang`（AOT 原生，plugins on），Mac mini M 系列：

| 场景 | Shape 数 | 耗时 |
| --- | --- | --- |
| 4 万根 K 线，1280×720，LOD 开 | 2,422 | 1 ms |
| 同上，LOD 关 | 80,018 | 6 ms |
| 4 万 K 线 + 4 万成交量柱，双子图 | 42,434 | 12 ms |
| 2 千 K 线 + 百分比带，双轴双子图，连做 200 次 Layout | 3,958 | 78 ms（每次 390 us） |
| LTTB 50 万点 → 2 千点 | — | 5 ms |

`wang run bench/Bench.wang`（解释器）在同样场景慢 25~40 倍，上线请用 AOT。

Layout 与输出 Shape 数线性相关，而现在 Shape 数由绘图区像素宽度决定，不再由喂进多少点
决定：4 万点的序列和 2 千点的序列开销一样。

## 网络同步 / 确定性

`src/Net.wang` 只处理图表上线需要的两件事——有序投递与稳定缓存键：

- `SnapshotSerie(s)` / `RestoreSerie(ch, si, snap)`：把一个 serie 的点打成扁平列表（`[kind, count, points...]`）；类型不匹配直接拒绝，不做静默转换。
- `SerieHash(s)` / `MeshHash(m)`：1e-4 量化后的 FNV-1a。`MeshHash` 对打包后的 `Mesh` 跨次稳定，可直接当对端共享的顶点/纹理缓存键。
- `Feed`：按 serie 追踪序号。`Push` / `PushCandle` 只有点真的被接受才推进 `Seq`；`PointsSince(ch, fromSeq)` 就是重连客户端要的追平数据，`Gap(fromSeq)` 告诉它落后多少。

图表本身不含模拟，所以这里没有需要回滚的东西：数据归服务端（或图表所绘那局游戏的锁步日志）所有，图表端只负责重放。若要求图表本身逐位一致，就用 `MeshHash` 做断言。

## Wang 1.0.11 / BlackEngine 兼容要求与 DrawList 几何输出

`wang-toolchain.toml` 要求 Wang 1.0.11；`blackengine-module.toml` 声明 BlackEngine `>=0.5.0`。未来引擎版本不代表已经实测。`wang.lock` v3 固定 `WangJson` 提交 `773cb30ac82968053c8108b3193bffce6f522b84` 与 `Paint` 子目录 `drawlist` 标签 `drawlist-v0.2.0` 提交 `04dbca45702e3a9f7bfe54e6d864028c843f3e98`。不能隐式更新锁。

`src/PaintGeometry.wang` 使用现有 `Batch.Mesh` 的连续 ARGB 色段和三角形顺序，生成纯 WGDL/v1 几何命令。先校验全部顶点、色段、范围、预算和视口，再生成独占数据包；拒绝返回空数据，不修改原网格。不隐式缩放；坐标用 `Math.Round` 转成整数，单包最多4096个输入三角形。透明/裁剪/退化命令可能是空操作。`LabelCount` 明确通知调用方仍需负责字体图集绘制，标签保持原网格的独立流。**这不是完整图表文字或可见 GPU 渲染。**

实际官方 Wang 1.0.11 Apple ARM64，CWANG=0，Git-only PATH、网络传输关闭：16个普通项目图严格所有权检查零诊断；核心30、资源5、网络5、几何3各模式共43/43，Source VM/WBC/native 均通过（129次），零失败、跳过或不支持。独立128字节WGDL包 SHA256 `0cb4087894683aa62fb373bde581d8baf5920a7d1af8f40b7de42311d84131a1`、7×5 CPU RGBA、半透明色、无效网格前置拒绝、实际小图表与标签分离均已验证。其他测试和40k压力场景仅检查源码，未在此阶段执行；无物理GPU、其他平台或未来引擎版本结论。旧性能表是历史记录。
