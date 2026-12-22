<p align="center"><img src="docs/assets/banner.svg" alt="ge-capture banner: a segmented ring buffer with an outgoing arrow" width="760"></p>

# ge-capture

Cheaper, still-faithful acquisition of GE commands and data from live PSP execution: hooks, walking, copying and handoff to the renderer.

**Status: implemented in the fork.** The capture is `core/src/ge_capture.rs` in
[adrenaline-native-res](https://github.com/mrfiskare/adrenaline-native-res); how it works, its limits and its log
lines are in the fork's `docs/ge-integration.md`. This repository holds documentation only.

## Purpose

NativeRes observes the game's GE calls on the PSP side and copies the display lists, vertices,
palettes and textures it needs out of uncached PSP memory for the Vita-side renderer. Its README notes
that this depends on spare Vita CPU time. ge-capture measures where capture time actually goes (walk,
cache maintenance, copies, queueing, synchronization) and delivers the highest-value measured reductions
as an upstreamable module or patch, without losing or reordering any state.

## Scope and non-goals

- **In scope:** the existing hook → event ring → walk → copy → handoff pipeline; redundant scans
  and copies; bounded preallocated buffers; producer-consumer handoff, memory ordering and backpressure;
  byte and trace counters for ge-bench.
- **Non-goals:** translating to GXM, decoding or caching GPU resources (that is ge-cache), full VRAM
  virtualization, scheduler emulation, modifying GE commands, a new persistent dump format.

## Ecosystem position

The ecosystem draws PSP games at the Vita's native 960×544 with GXM, alongside Sony's untouched PSP GE
(dual rendering), in an optimized fork of [NativeRes](https://github.com/Divi-0/adrenaline-native-res).

| Repository | Role | Status |
|---|---|---|
| [ge-gxm](https://github.com/mrfiskare/ge-gxm) | PSP GE → Vita GXM translation core | In development |
| [ge-bench](https://github.com/mrfiskare/ge-bench) | Baselines, profiling and regression measurements | Software verified; hardware deferred |
| [adrenaline-native-res](https://github.com/mrfiskare/adrenaline-native-res) | Integration fork of NativeRes; the final product | Fork · integration planned |
| **ge-capture** (this repository) | Low-overhead, faithful live GE capture and transport | Implemented in the fork; documentation only here |
| [ge-cache](https://github.com/mrfiskare/ge-cache) | Graphics resource reuse and invalidation | Planned · scaffold only |
| [ge-fast](https://github.com/mrfiskare/ge-fast) | Measured performance patches for ge-gxm | Planned · scaffold only |
| [ge-present](https://github.com/mrfiskare/ge-present) | Nonblocking frame delivery and pacing | Planned · scaffold only |
| [ge-vita-companion](https://github.com/mrfiskare/ge-vita-companion) | Optional access to a physical Vita for hardware checks | In development |

Development order: ge-gxm completion → ge-bench → adrenaline-native-res integration → ge-capture → ge-cache → ge-fast → ge-present → final integration and hardware validation in the fork. Benchmark evidence may reorder the optimization projects. No project's core tests may depend on a later project existing.

## Build and test

The live integration's existing capture regressions run in the NativeRes fork
with `cargo test --locked -p nativeres-core ge_capture::tests`. They cover
display-target writes, reused list IDs, and fresh command words across stalls.
They do not show what a retail game needs: that takes a run on a Vita.

`cargo run --release -p nativeres-core --example ge_capture_bench` in the fork times the capture on a PC with
made-up scenes and prints a digest of what it sealed, to compare two revisions (`fuzz 500` for random frames).
It comes with [the fork's pull request 2](https://github.com/mrfiskare/adrenaline-native-res/pull/2).

## Acceptance criteria

- Captured workloads are byte- and semantically equivalent where required, with no lost or reordered
  state.
- Scoped benchmarks show a benefit, or document a decision to keep a faster existing path.
- A production integration patch or module exists.
- Whole-system near-stock cadence remains a later validation in the fork.

The full implementation brief, including the shared engineering rules, is in
[initial-one-shot.md](initial-one-shot.md). The verified upstream sources are listed in
[docs/references.md](docs/references.md).

## License and attribution

GPL-3.0-or-later; see [LICENSE](LICENSE). No third-party code is included at the scaffold stage. Code
later adapted from NativeRes (GPL-3.0-or-later) or PPSSPP (GPL-2.0-or-later) will keep its notices and
record its source revision. Game data, firmware and third-party frame dumps are never committed. This is
an independent community project, not affiliated with Sony or with the upstream projects it builds on.

## Contributing

Issues and pull requests are welcome. Keep changes small and measured. Include the commands you ran and
their real output, report host, Vita3K and hardware results separately, and never commit game content or
private dumps.

## AI disclosure

AI assistance is used for project planning, documentation and development. AI-generated changes are subject to testing and review; no claim of hardware validation is made without measured evidence. Contributions and issue reports are welcome.
