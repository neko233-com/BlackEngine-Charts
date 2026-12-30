---
name: blackengine-charts
description: Use for BlackEngine chart axis/series/LOD, renderer-neutral mesh and bounded DrawList geometry.
---

# BlackEngine-Charts

Read `src/Lib.wang` for chart semantics, `src/Batch.wang` for flat ARGB vertex lists and contiguous color runs, `src/PaintGeometry.wang` for WGDL packet adaptation, `src/Net.wang` for sequence/hash helpers, `src/Resources.wang` for JSON and `src/Svg.wang` for export. Keep shape and mesh generation centralized; do not duplicate geometry or draw labels with a hidden rasterizer. Use exact DrawList tag/lock and preserve the separate label stream. Validate finite coordinates, complete runs, exact color agreement and packet budget before emission. Select bounded affected synthetic tests (`PaintGeometry.test.wang`, Charts, Net, Resources, or exact other cases) under Wang 1.0.11/CWANG=0; compare source/WBC/native, and report actual target scopes without inferring physical GPU or stress acceptance. See `AGENTS.md` for version/lock rules.
