# CrossTL translation matrix: Rust to Slang

Measured on commit [`f5ae5f3`](https://github.com/CrossGL/crosstl/commit/f5ae5f39b7ad4b8aa296fbc87a4fdd4b4683d01d) at 2026-12-29T01:56:40Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Rust probe whose feature Slang has too straight to Slang, and slangc checked the result. The harness recorded compute probe verdicts (391 on vulkan-lavapipe). [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 100.0 %: 484 supported, 0 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>3 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, it reads a clock or a ray query, which no second run repeats` (2): `read_clock_khr`, `read_clock_uvec2_khr`
- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through`: `half`

</details>
