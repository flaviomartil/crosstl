# CrossTL translation matrix: OpenCL C to GLSL

Measured on commit [`f5ae5f3`](https://github.com/CrossGL/crosstl/commit/f5ae5f39b7ad4b8aa296fbc87a4fdd4b4683d01d) at 2026-12-29T01:56:40Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native OpenCL C probe whose feature GLSL has too straight to GLSL, and glslangValidator checked the result. The compute probes of its language constructs also ran on a runtime (223 on vulkan-lavapipe), compared with GLSL's own probes. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 100.0 %: 314 supported, 0 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>2 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through`: `half`
- `on vulkan-lavapipe, the translation binds other resources than the native probe`: `unorm-storage-image`

</details>
