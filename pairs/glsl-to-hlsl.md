# CrossTL translation matrix: GLSL to HLSL

Measured on commit [`f5ae5f3`](https://github.com/CrossGL/crosstl/commit/f5ae5f39b7ad4b8aa296fbc87a4fdd4b4683d01d) at 2026-12-29T01:56:40Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native GLSL probe whose feature HLSL has too straight to HLSL, and dxc checked the result. The harness recorded compute probe verdicts (347 on vulkan-lavapipe). [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 100.0 %: 438 supported, 0 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>7 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, its native probe did not run (driver-rejected)` (6): `subgroupPartitionNV`, `subgroupPartitionedExclusiveAddNV`, `subgroupPartitionedExclusiveAndNV`, `subgroupPartitionedExclusiveMulNV`, `subgroupPartitionedExclusiveOrNV`, `subgroupPartitionedExclusiveXorNV`
- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through`: `half`

</details>
