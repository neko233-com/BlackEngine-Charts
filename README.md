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
| `SHAPE_TEXT` | tick labels, axis labels | `X Y Text FontSize Color` |

Colours are `0xAARRGGBB` in `int64` (int32 overflows on the high byte).

## Tests

```bash
wang test          # 35 tests: scales, LTTB, geometry, zoom, tooltip, themes, resources
wang check src/Lib.wang
```

## Status

M1 (this commit): line / bar / candle / scatter, nice scales, categorical X,
LTTB decimation, data zoom + pan + zoom-at-anchor, tooltip hit-testing, dark /
light themes, resource manifest validation.

Not yet: pie, radar, legend, mark-line, multi-subplot (MACD/KDJ panes), animation.
Tracked in `src/resources/manifest.json` → `pending`.

## Ownership notes (Wang)

Three rules bit this library during development, worth knowing before editing:

1. mutating through a read-only borrowed parameter (`ch.Series.Push(s)`,
   `ch.Dirty = true`) is `E_BORROW_WRITE` — push mutations down into `Chart`
   methods and keep free functions as forwarding shims;
2. storing a borrowed parameter in a field (`self.Style = t`) is
   `E_BORROW_ESCAPE` — copy field by field into a freshly allocated object;
3. returning a borrowed list element (`return ch.Shapes.Get(i)`) is also
   `E_BORROW_ESCAPE` — copy out, see `ShapeAt`.

Value `struct`s only accept int / float32 / POD fields and cannot live inside a
class, so geometry types (`Rect`, `Shape`) are classes.