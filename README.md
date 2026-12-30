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
| `XCharts.Runtime.Component` | `Charts.Runtime.Component` | zoom / pan / tooltip / labels / animation: `SetZoom()`, `ZoomAt()`, `Pan()`, `TipAt()`, `PieTipAt()`, `RadarTipAt()`, `SetSerieLabel()`, `SetAnimation()`, `Advance()` |
| `XCharts.Runtime.Export` | `Charts.Runtime.Export` | SVG writer: `src/Svg.wang` → `ToSvg()` |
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
import "BlackEngine-Charts/src/Lib.wang" as Charts;

const chart = Charts.NewChart(640.0, 320.0);
Charts.SetTheme(chart, Charts.ThemeDark());

const close = Charts.LineSeries(chart, "close", 0);          // 0 = take theme palette colour
const volume = Charts.BarSeries(chart, "volume", 0xFF3366FF);

Charts.Push(chart, close, 0.0, 101.4);
Charts.Push(chart, close, 1.0, 102.8);
Charts.Push(chart, volume, 0.0, 1200.0);

Charts.SetZoom(chart, 0.6, 1.0);                            // last 40% of the window
Charts.Layout(chart);                                       // rebuild the shape stream

var i: int32 = 0;
while (i < Charts.ShapeCount(chart)) {
    const s: Charts.Shape = Charts.ShapeAt(chart, i);             // copy-out, ownership-safe
    // hand s to the engine: s.Kind == SHAPE_RECT | SHAPE_POLYLINE | SHAPE_TEXT
    i += 1;
}
```

Candlesticks:

```wang
const k = Charts.CandleSeries(chart, "AAPL", 0);
Charts.PushCandle(chart, k, open, high, low, close);        //涨 CANDLE_UP / 跌 CANDLE_DOWN
```

Tooltip (crosshair snapping):

```wang
const tip = Charts.TipAt(chart, mouseX, mouseY, close);       // nearest band, not nearest point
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
| `SHAPE_TEXT` | tick labels, axis labels, legend, markLine | `X Y Text FontSize Color Align` (`Align`: 0 start / 1 middle / 2 end) |
| `SHAPE_POLYGON` | pie wedge, radar area (filled, closed) | `Pts` (x,y pairs), `Color` |

Colours are `0xAARRGGBB` in `int64` (int32 overflows on the high byte).

## Tests

```bash
wang test          # 128 tests: scales, LTTB, geometry, zoom, tooltip, labels,
                   # animation, SVG export, panes, dual axis, LOD, themes, resources
wang check src/Lib.wang
```

## Animation

XCharts-style eased entrance, driver-friendly (no timer inside the library):

```wang
Charts.SetAnimation(chart, 600);      // arm; progress starts at 0
Charts.Advance(chart, dtMs);         // call from your frame loop
Charts.Layout(chart);                // re-emit the shape stream
if (Charts.IsAnimating(chart)) { ... }
Charts.FinishAnimation(chart);       // jump to the end (e.g. data reload mid-anim)
```

`AnimationProgress()` returns the **eased** value (`EaseOutCubic`) in `[0,1]`;
`Progress` drives every emitter, so each series type animates in its own idiom:
line/bar/candle/scatter reveal progressively, pie sweeps its sectors, radar
expands from the centre. A chart with no `SetAnimation()` call is static and
`Progress` stays at 1.

## Item labels (pie sectors / radar axes)

```wang
Charts.SetSerieLabel(chart, pieSerie, 0, "AAPL");   // one item
Charts.SetSerieLabels(chart, radarSerie, axes);     // whole axis-name list
Charts.SerieLabelCount(chart, serie);
Charts.SerieLabelAt(chart, serie, index);
```

A pie with labels puts the sector names in the legend instead of the series
name; a radar with labels prints them at the outer vertices.

## Tooltips for pie / radar

`PieTipAt(px,py,serie)` returns `Ok/Index/Value/Label` (percentage) after an
angular hit test inside the ring; `RadarTipAt(px,py,serie)` picks the axis whose
spoke is closest to the pointer (within 15% of the radius).

## Smooth lines, area fill, stacked bars

```wang
Charts.SetSmooth(chart, serie, 1.0);   // Catmull-Rom resampling, 0 = straight polyline
Charts.SetArea(chart, serie, true);    // translucent fill down to the zero/baseline
Charts.SetStack(chart, serieA, 0);     // same stack id = stacked; scale covers the sum
Charts.SetStack(chart, serieB, 0);
```

Smoothing resamples each span into 2-8 sub-segments (enough for phone width, not
more), and clamps overshoot back into the scale so a cubic cannot poke out of the
plot. Stacked bars accumulate in declaration order and keep the zero baseline in
view, so a volume/MACD sub-pane can mix positives and negatives.

## Gauge

```wang
Charts.SetGauge(chart, 0.0, 100.0, 210.0, -30.0);  // min, max, start deg, end deg
Charts.SetGaugeWidth(chart, 18.0);
const si = Charts.GaugeSeries(chart, "RSI", 0xFF4C9AFF);
Charts.Push(chart, si, 0.0, 62.0);
```

Draws a horseshoe track (240 degrees by default), tick dots, a value arc that
sweeps with `Progress`, and a big readout + series name inside. Values are
clamped into `[min, max]`; geometry auto-fits the viewport.

## Title, axis names, tooltip box

```wang
Charts.SetTitle(chart, "AAPL · 1D", "hover to inspect");
Charts.SetAxisName(chart, "session", "USD");
Charts.Hover(chart, px, py);   // renders a tooltip box + crosshair at that column
Charts.ClearHover(chart);
```

The tooltip is a rendered shape box, not engine UI: `Hover()` stores the pointer,
the next `Layout()` emits a background rect, one line per visible cartesian
series (`name  value`) and a vertical crosshair. It flips to the left of the
cursor near the right edge and stays inside the viewport. The legend now wraps to
up to 4 rows and the plot shrinks accordingly, so a 12-series chart no longer
runs its legend off the edge.

## Engine binding (Batch.wang)

`src/Batch.wang` turns the shape stream into what a GPU actually eats — one
interleaved triangle list plus merged draw calls — so charts stop being 80,000
draw calls:

```wang
import "BlackEngine-Charts/src/Batch.wang" as MeshBatch;

const mesh = MeshBatch.Pack(chart);          // once per data change, not per frame
// mesh.Verts: x, y, r, g, b, a  (float64, 6 per vertex, 0..1 colour)
// mesh.Calls: { First, Count, Color }  — consecutive same-colour triangles
// mesh.Labels: text runs for the engine's font atlas, never in the vertex buffer
```

Measured on the AOT build (`wang run tools/Engine.wang`):

| chart | shapes | verts | triangles | draw calls | labels |
| --- | --- | --- | --- | --- | --- |
| 40k candles, LOD on, 1280x720 | 2,422 | 14,466 | 4,822 | 130 | 11 |
| 40k candles, LOD off | 80,018 | 480,042 | 160,014 | **3** | 11 |
| 40k candles + 40k volume, 2 panes | 42,434 | 254,508 | 84,836 | 133 | 16 |
| pie, 12 labelled sectors | 36 | 648 | 216 | 24 | 12 |
| 200-pt dual line + tooltip | 32 | 2,454 | 818 | 8 | 19 |

Packing 40k candles costs 0.68 ms per call (100 runs: 68 ms), so a live K-line
panel can repack on every frame of a drag-zoom and still stay inside 1 ms.

Feeding BlackEngine's `render/DrawBatches.Plan` is a straight copy: reserve
`count = mesh.Verts.Len()` vertices, write them as 6 x f32, then add one draw per
`Call` with `primitive = 4` (triangles). Text goes through the engine's BMFont /
atlas path using the `Label` list, which keeps the library font-free.

## SVG export

`src/Svg.wang` → `ToSvg(chart) -> string` turns the shape stream into a
standalone `.svg` (rect / polyline / polygon / text with `fill-opacity` and
`text-anchor`). No GPU, no font atlas — good for docs, CI diffing and eyeballing:

```bash
wang run tools/Samples.wang     # writes samples/*.svg + samples/index.html
                                # kline+volume, MACD dual axis, donut, radar,
                                # smooth area, stacked bars, gauge, 3 anim frames
```

## Status

0.8.0 (this commit): engine mesh binding — `Batch.Pack()` emits an interleaved
triangle list with colour-run draw calls (80k shapes → 3 calls), and text runs as
a separate label list for the engine font.

0.7.0: title/subtitle, axis names, a rendered tooltip box with
crosshair, and a wrapping legend — the last pieces of the XCharts Pro surface the
finance-teaching app needs.

0.6.0: smooth (Catmull-Rom) lines, area fill, stacked bars and a
gauge chart with animated sweep — closing out the XCharts Pro feature list this
library targets for the finance-teaching app.

0.5.0: animation state machine + eased entrance for every series,
pie/radar tooltips, per-item labels, text alignment, dynamic right-axis gutter,
and an SVG export adapter with a runnable sample gallery — on top of 0.4.0's
secondary right Y axis and automatic pixel-level LOD, 0.3.0's multi-pane
subplots, 0.2.0's pie/donut + radar + legend + markLine, and M1's line / bar /
candle / scatter, nice scales, categorical X, LTTB decimation, data zoom + pan +
zoom-at-anchor, tooltip hit-testing, dark / light themes, manifest validation.

`src/resources/manifest.json` → `pending` is now empty.

Not yet: a native Canvas2D / BlackEngine renderer binding (the shape stream is
the contract; SVG is today's proof of life).

## Benchmarks

`wang build-bin bench/Bench.wang` (AOT native, plugins on), Mac mini M-series:

| case | shapes | layout |
| --- | --- | --- |
| 40k candles, 1280x720, LOD on | 2,422 | 1 ms |
| 40k candles, same, LOD off | 80,018 | 6 ms |
| 40k candles + 40k volume bars, 2 panes | 42,434 | 12 ms |
| 2k candles + pct band, dual axis, 2 panes, 200 layouts | 3,958 | 78 ms (390 us each) |
| LTTB 500k → 2k points | — | 5 ms |

`wang run bench/Bench.wang` (interpreter) is 25-40x slower on the same cases —
ship AOT.

Layout is linear in emitted shapes, and shape count is now bounded by the pixel
width of the plot rather than by how many points you fed in, so a 40k-tick
series costs the same as a 2k one.

## Networking / determinism

`src/Net.wang` handles the only two things a chart needs on the wire -- ordered
data delivery and a stable cache key:

- `SnapshotSerie(s)` / `RestoreSerie(ch, si, snap)` -- a serie's points as a flat
  list (`[kind, count, points...]`); a kind mismatch is refused rather than
  silently coerced.
- `SerieHash(s)` / `MeshHash(m)` -- FNV-1a over 1e-4-quantised values. `MeshHash`
  over a packed `Mesh` is stable across packs, so it works as a shared vertex /
  texture cache key between peers.
- `Feed` -- per-serie sequence tracking. `Push` / `PushCandle` only advance `Seq`
  when the point was actually accepted; `PointsSince(ch, fromSeq)` is the catch-up
  a reconnecting client asks for, and `Gap(fromSeq)` tells you how far behind it
  is.

Charts holds no simulation, so there is nothing here to roll back: the server (or
the lockstep log of the game the chart is drawing) owns the data, and a chart
peer only ever replays it. If you need the chart itself to be bit-identical,
`MeshHash` is the assertion to use.

## Wang / BlackEngine requirements and scoped DrawList geometry

Requires official Wang 1.0.11 (`wang-toolchain.toml`) and declares BlackEngine
`>=0.5.0` (`blackengine-module.toml`); future engine versions are not
prequalified. The immutable v3 `wang.lock` pins `WangJson` commit
`773cb30ac82968053c8108b3193bffce6f522b84` and the verified source-only
DrawList package `Paint`, `drawlist-v0.2.0`, subdirectory `drawlist`, commit
`04dbca45702e3a9f7bfe54e6d864028c843f3e98`. Do not implicitly update the lock.

`src/PaintGeometry.wang` is a direct source module, like `Batch.wang`; the
root package entry remains `Lib.wang`. `BuildGeometry(mesh,width,height,clearRGB,
maxCommands)` consumes no ownership and converts the existing Mesh's contiguous
uniform ARGB color runs, in order, into an owned WGDL/v1 packet. It validates
all vertices, runs, viewport and conservative triangle budget before private
paint allocation. Invalid input returns an empty packet, not partial output.
The integer surface extent must equal the mesh extent; coordinates use
`Math.Round`, no implicit scale or offset. At most 4096 input triangles per
packet; clipped, degenerate and zero-alpha triangles may emit no command.
`InputTriangles` and `Commands` are separate; `LabelCount` explicitly counts
the unchanged, independent label stream for the caller's font/atlas pass.
This is **geometry only**, not complete chart text or visible GPU rendering.

Actual official Wang 1.0.11 Apple ARM64 (`CWANG=0`, Git-only PATH with Git
transports disabled), compiler SHA256
`da1e03b7ec26f5a51114ba8cb23aaad987791f16a361fcdc2c4cd2a0422f9f9b`.
Sixteen ordinary filesystem project ownership checks: zero diagnostics.
Core Charts30, Resources5, Net5, PaintGeometry3 each passed 43/43 in
Source VM, WBC and native (129 executions; zero failures, skipped or
unsupported). Independent exact 128-byte WGDL packet SHA256
`0cb4087894683aa62fb373bde581d8baf5920a7d1af8f40b7de42311d84131a1`,
exact 7×5 CPU RGBA partial-alpha pixels, malformed run/vertex,
viewport/budget refusal and real small-chart label handoff passed. The
immutable lock remained SHA256
`049684660d3bb24723595b75617dd469674cac760d0bea99ec55680b8ba684dc`.
Other suites and the 40k stress scenarios were source-checked only here;
no new GPU, physical window, other-target, future-engine or performance
qualification. Earlier benchmark tables are historical, not this gate.

Exact WBC raw receipt SHA256 values:
- `Charts.wbc.json`: `77ebf7624133b6d4b0303558799b64e9515228fd443130017761c767fce22462`
- `Resources.wbc.json`: `71d63f9856e436099a83a0771c88f0c2608334101a381fccb6251c3fb7931d3a`
- `Net.wbc.json`: `4422f19cbc7a28c18450495ac6e1572c5940dbef54474fea8419679ad67275a6`
- `PaintGeometry.wbc.json`: `bd026934ade1e799c0489f05f4489ff4cc556ab3db8081f0e8ad7482be4b4059`
