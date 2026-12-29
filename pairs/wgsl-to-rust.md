# CrossTL translation matrix: WGSL to Rust

Measured on commit [`f5ae5f3`](https://github.com/CrossGL/crosstl/commit/f5ae5f39b7ad4b8aa296fbc87a4fdd4b4683d01d) at 2026-12-29T01:56:40Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native WGSL probe whose feature Rust has too straight to Rust, and rust-gpu checked the result. The harness recorded compute probe verdicts (322 on vulkan-lavapipe). [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 100.0 %: 358 supported, 0 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>8 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, its native probe did not run (invalid)` (6): `barrier-in-loop`, `shared-2d-array`, `shared-memory`, `shared-memory-in-helper`, `shared-struct-array`, `shared-vector-array`
- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through`: `half`
- `on vulkan-lavapipe, naga writes no SPIR-V for it`: `subgroupElect`

</details>
