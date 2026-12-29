# CrossTL translation matrix: Metal to HLSL

Measured on commit [`f5ae5f3`](https://github.com/CrossGL/crosstl/commit/f5ae5f39b7ad4b8aa296fbc87a4fdd4b4683d01d) at 2026-12-29T01:56:40Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Metal probe whose feature HLSL has too straight to HLSL, and dxc checked the result. The compute probes of its language constructs also ran on a runtime (261 on vulkan-lavapipe), compared with HLSL's own probes. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 100.0 %: 398 supported, 0 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>1 supported compute probe a runtime did not run</summary>

- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through`: `half`

</details>
