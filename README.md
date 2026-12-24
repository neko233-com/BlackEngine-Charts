# BlackEngine-Charts

Renderer-agnostic charting runtime for **BlackEngine**, written in Wang.
API surface and naming mirror **Unity XCharts (Pro)**, so a chart ported from a
Unity project keeps its shape: axis + series + theme + data-zoom + tooltip.

The library never touches a GPU or a font atlas. It turns data into a flat
`Shape` stream (rect / polyline / text) in pixel space; the host engine's Canvas
2D or GUI batcher draws it. That keeps it usable from `BlackEngine-Camera2D`,
`vbuilder`, editor tools and unit tests with no window at all.

## Namespace mapping

Wang has no `namespace` keyword — a module is one flat program, and an imported
module re-exports functions but **not** its types. So the XCharts namespace tree
is mapped onto package + file layout:

| XCharts (C#) | BlackEngine-Charts (Wang) | Where |
| --- | --- | --- |
| `XCharts.Runtime` | `Charts.Runtime` | `src/Lib.wang` (package root, all public types) |
| `XCharts.Runtime.Axis` | `Charts.Runtime.Axis` | `Axis`, `Scale`, `NiceScale()` |
| `XCharts.Runtime.Serie` | `Charts.Runtime.Serie` | `Serie`, `LineSeries()` / `BarSeries()` / `CandleSeries()` / `ScatterSeries()` |
| `XCharts.Runtime.Component` | `Charts.Runtime.Component` | zoom / pan / tooltip: `SetZoom()`, `ZoomAt()`, `Pan()`, `TipAt()` |
| `XCharts.Runtime.Theme` | `Charts.Runtime.Theme` | `Theme`, `ThemeDark()`, `ThemeLight()`, `SetTheme()` |
| `XCharts.Runtime.Util` | `Charts.Runtime.Util` | `NiceNum()`, `FormatNumber()`, `Decimate()`, `ClampF()`, `LerpF()` |
| `XCharts.Runtime.Resource` | `Charts.Runtime.Resource` | `src/Resources.wang` (manifest + theme JSON validation, not runtime) |

Rule of thumb:

- **public types live in `Lib.wang`** — cross-file types are not re-exported, so a
  type declared in `Axis.wang` is invisible to consumers of the package;
- helper *implementations* may live in extra files, types may not;
- `@Version("1")` must come after all `import`s.

## Quick start

```wang
import "BlackEngine-Charts/src/Lib.wang" as ch;

let chart = ch.NewChart(640.0, 320.0);
ch.SetTheme(chart, ch.ThemeDark());

let close = ch.LineSeries(chart, "close", 0);          // 0 = take theme palette colour
let volume = ch.BarSeries(chart, "volume", 0xFF3366FF);

ch.Push(chart, close, 0.0, 101.4);
ch.Push(chart, close, 1.0, 102.8);
ch.Push(chart, volume, 0.0, 1200.0);

ch.SetZoom(chart, 0.6, 1.0);                            // last 40% of the window
ch.Layout(chart);                                       // rebuild the shape stream

var i: int32 = 0;
while (i < ch.ShapeCount(chart)) {
    let s: ch.Shape = ch.ShapeAt(chart, i);             // copy-out, ownership-safe
    // hand s to the engine: s.Kind == SHAPE_RECT | SHAPE_POLYLINE | SHAPE_TEXT
    i += 1;
}
```

Candlesticks:

```wang
let k = ch.CandleSeries(chart, "AAPL", 0);
ch.PushCandle(chart, k, open, high, low, close);        //涨 CANDLE_UP / 跌 CANDLE_DOWN
```

Tooltip (crosshair snapping):

```wang
let tip = ch.TipAt(chart, mouseX, mouseY, close);       // nearest band, not nearest point
if (tip.Ok) { /* tip.Index / tip.X / tip.Y / tip.Value / tip.Label */ }
```

## API

**Chart lifecycle** — `NewChart(w,h)`, `SetTheme`, `SetViewport`, `Layout`,
`ClearData`, `PointCount`, `ShapeCount`, `ShapeAt`.

**Series** — `LineSeries`, `BarSeries`, `CandleSeries`, `ScatterSeries`, `Push`,
`PushCandle`, `SerieColor`.

**Pie / donut** — `PieSeries`, `SetPie(innerRatio, startRadians)` (inner `0` = pie,
`0.55` = donut), slices take palette colours in order unless the serie carries an
explicit colour; zero/negative slices are skipped, sweep is value-proportional,
arc tessellation is capped at 96 points per slice.

**Radar** — `RadarSeries`, `SetRadarRings(n)`. Axis labels come from the serie's
`Xs`, the radius normalises to `max(values) * 1.1`, and each serie closes its own
polygon. Fewer than 3 points draws nothing.

**Multi-pane (subplots)** — `AddPane(ratio)` stacks up to 4 panes under the shared
X window; `SetSeriePane(si, pane)` moves a serie into one, `PaneAt(i)`,
`PaneCount`, `PaneValueToY(ch, pane, v)`, `SeriePane`, `SerieCount` for inspection.
Each pane runs its own nice scale over its own visible series (volume pane keeps
the zero baseline), gets its own grid, Y ticks and frame, while X labels are
drawn once under the bottom pane. Mark lines stay on pane 0. Panes are separated
by a 6 px gap and heights follow the ratio sum.

**Legend / markLine** — `SetLegend(true)` reserves an 18 px band above the plot
and emits a 9x9 swatch plus a label per visible serie; `AddMarkLine(v)` draws a
1 px amber rule across the plot with the value printed at its left end (max 16,
`ClearMarkLines()` to reset). Both work in cartesian and radial mode.

**Secondary Y axis** — `SetSerieAxis(si, 1)` moves a serie onto the right-hand axis
of its pane; that axis gets its own nice scale and its labels are drawn to the
right of the plot, while the left axis keeps its own range and zero baseline.
`AxisValueToY(ch, pane, axis, v)` maps either axis to pixels. Works per pane, so
a MACD sub-pane can carry its own right axis.

**Level of detail** — on by default (`SetLod(false)` to disable). When a visible
band is thinner than a pixel, candles collapse into one aggregated OHLC column
per pixel (open = first, close = last, high/low = extremes, so spikes survive)
and line series sample one point per pixel column. 40k candles on 1280px go from
80,018 shapes to 2,422 without changing what the user sees.

**Axis / scale** — `NiceScale(min,max,splits)`, `ValueToY`, `BandToX`, `BandWidth`.
Scales use Heckbert's 1/2/5/10 nice numbers (same family as XCharts), and bar /
candle charts force the zero baseline into the visible range.

**DataZoom** — `SetZoom(from,to)` in normalized `[0,1]`, `ResetZoom`,
`ZoomAt(anchor,factor)` (anchor stays pixel-fixed), `Pan(delta)`.
The window clamps to `[0,1]` and never collapses below a 2% span.

**Decimation** — `Decimate(xs, ys, threshold)` returns kept indices via LTTB,
endpoints always kept. Feed 500k ticks, draw 2k points.

**Formatting** — `FormatNumber(v, decimals)` is fixed-point and allocation-light;
no dependency on the host's number formatting.

## Output model

`Shape` is the only thing a renderer consumes:

| Kind | Meaning | Fields used |
| --- | --- | --- |
| `SHAPE_RECT` | grid, bar body, candle wick/body, scatter dot | `X Y W H Color` |
| `SHAPE_POLYLINE` | line series, axis frame | `Pts` (x,y pairs), `Width`, `Color` |
| `SHAPE_TEXT` | tick labels, axis labels, legend, markLine | `X Y Text FontSize Color` |
| `SHAPE_POLYGON` | pie wedge, radar area (filled, closed) | `Pts` (x,y pairs), `Color` |

Colours are `0xAARRGGBB` in `int64` (int32 overflows on the high byte).

## Tests

```bash
wang test          # 86 tests: scales, LTTB, geometry, zoom, tooltip, themes, resources
wang check src/Lib.wang
```

## Status

0.4.0 (this commit): secondary right Y axis per pane and automatic pixel-level
LOD aggregation, on top of 0.3.0's multi-pane subplots (per-pane scales, shared X
window), 0.2.0's pie + donut, radar, legend, markLine and M1's line /
bar / candle / scatter, nice scales, categorical X, LTTB decimation, data zoom +
pan + zoom-at-anchor, tooltip hit-testing, dark / light themes, manifest
validation.

Not yet: animation, tooltip for pie/radar. Tracked in
`src/resources/manifest.json` → `pending`.

## Benchmarks

`wang build-bin bench/Bench.wang` (AOT native, plugins on), Mac mini M-series:

| case | shapes | layout |
| --- | --- | --- |
| 40k candles, 1280x720, LOD on | 2,422 | 1 ms |
| 40k candles, same, LOD off | 80,018 | 6 ms |
| 40k candles + 40k volume bars, 2 panes | 42,434 | 12 ms |
| 2k candles + pct band, dual axis, 2 panes, 200 layouts | 4,042 | 76 ms (380 us each) |
| LTTB 500k → 2k points | — | 5 ms |

`wang run bench/Bench.wang` (interpreter) is 25-40x slower on the same cases —
ship AOT.

Layout is linear in emitted shapes, and shape count is now bounded by the pixel
width of the plot rather than by how many points you fed in, so a 40k-tick
series costs the same as a 2k one.
