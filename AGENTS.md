# BlackEngine-Charts

- Public MIT engine library. Normal main checkpoints only; never publish private chart data.
- Require exact Wang 1.0.11 and BlackEngine `>=0.5.0` through the existing sidecars. Future engine versions are not automatically qualified.
- Keep `wang.lock` v3 immutable unless a reviewed update is needed. `WangJson` exact 773cb30ac82968053c8108b3193bffce6f522b84; `Paint` exact `drawlist-v0.2.0`, subdirectory drawlist, commit 04dbca45702e3a9f7bfe54e6d864028c843f3e98. Git is only for exact source acquisition; stock CWANG=0, no raw pointer/C fallback.
- Use PascalCase imports and APIs, `@Test`, const/var, strict ownership. Preserve `Lib.wang` as the chart model; `Batch.wang` owns mesh generation, `PaintGeometry.wang` is a bounded conversion only. Never silently discard label obligations or reinterpret ARGB.
- Source-check all affected ordinary filesystem project entries (when installed Git dependencies exist, select that project entry in an isolated copy; do not force a single-file graph). Use focused `wang test tests/<Suite>.test.wang --strict` in source, `--wbc`, `--native` modes with official compiler. Prefer approved free standard hosted runners, keep fixtures synthetic and bounded; performance/stress and real window/GPU separate. Report exact scope and refusals.
