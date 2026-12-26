---
name: benchmarks-development
description: Develop or integrate zig-benchmarks (package zig_bench) — mitata-inspired Zig benchmark harness with monotonic std.Io timing, percentiles, outlier detection, A/B testing, flamegraphs, Linux per-thread hardware perf counters (including L1 data load misses), and external-process RSS/PSS/dirty sampling. Use when editing src/*.zig, tests/*_test.zig, or adding zig-bench to downstream zig-* libraries.
---

# zig-benchmarks (`zig_bench`) development

`zig-benchmarks` publishes the `zig-bench` Pantry package (`zig_bench` in
`build.zig.zon`, Zig `0.17.0-dev.1857+3c46da14d` in `deps.yaml`) used across the
`zig-utils` ecosystem (`zig-starter`, `zig-regex`, `zig-anti-virus`, `zig-mime`,
`zig-search`, `zig-audio`, `zig-video`, `zig-ocr`, `zig-speech-recognition`).

## 1. Exported modules & source map

`build.zig` exports 19 focused modules: `bench`, `export`, `comparison`,
`memory_profiler`, `ci`, `flamegraph`, `perf_counters`, `groups`, `warmup`,
`outliers`, `parameterized`, `parallel`, `streaming`, `ab_testing`, `diff`,
`monitoring`, `exporters`, `profiling`, and `process`.

Key files:
- Core harness & clock: [`src/bench.zig`](../../../src/bench.zig), [`src/clock.zig`](../../../src/clock.zig), [`src/warmup.zig`](../../../src/warmup.zig), [`src/outliers.zig`](../../../src/outliers.zig)
- Hardware counters & external-process mode: [`src/perf_counters.zig`](../../../src/perf_counters.zig) (Linux per-thread counters + optional L1 data load misses), [`src/process.zig`](../../../src/process.zig) (RSS, PSS, dirty page sampling)
- Reporting & CI gates: [`src/export.zig`](../../../src/export.zig), [`src/exporters.zig`](../../../src/exporters.zig), [`src/ci.zig`](../../../src/ci.zig), [`src/diff.zig`](../../../src/diff.zig), [`src/ab_testing.zig`](../../../src/ab_testing.zig), [`src/flamegraph.zig`](../../../src/flamegraph.zig)

## 2. Invariants

- **Clean page state in process benchmarks:** When testing RSS/PSS/dirty page
  sampling (`tests/process_test.zig`), sync mapped fixture files before the
  child process maps them so dirty-page counts are deterministic.
- **Cross-platform graceful degradation:** Hardware perf counters
  (`src/perf_counters.zig`) are Linux-specific and optional; macOS and Windows
  builds must degrade cleanly without build breaks.
- **Downstream compatibility:** Preserve JSON export schemas consumed by
  `zig build bench -- zig-out/bench.json` across `zig-*` repos.

## 3. Commands

```bash
zig build test --summary all
zig build test-unit
zig build test-process
zig build test-integration
zig build examples
```

## 4. Commit conventions

- Push small conventional commits directly to `origin/main` as the human author,
  with no `Co-Authored-By` trailers.
