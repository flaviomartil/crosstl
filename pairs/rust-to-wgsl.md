# CrossTL translation matrix: Rust to WGSL

Measured on commit [`f5ae5f3`](https://github.com/CrossGL/crosstl/commit/f5ae5f39b7ad4b8aa296fbc87a4fdd4b4683d01d) at 2026-12-29T01:56:40Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Rust probe whose feature WGSL has too straight to WGSL, and naga checked the result. The harness recorded compute probe verdicts (350 on vulkan-lavapipe). [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 98.7 %: 381 supported, 5 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>5 gaps: 5 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.wgsl-refused: WGSLRefusal: WGSL target does not support CrossGL texture function textureCompareGrad yet` (2): `Image::sample_depth_reference_by_gradient`, `Image::sample_depth_reference_with(grad)`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target only lowers textureCompareLod() when the explicit LOD operand is literal N because textureSampleCompareLevel samples mip level N` (2): `Image::sample_depth_reference_by_lod`, `Image::sample_depth_reference_with(lod)`
- `project.translate.wgsl-texture-operand-unsupported: TextureOperandUnsupportedError: 'textureCompare' is a depth comparison with a level-of-detail bias, which wgsl output cannot carry: WGSL's textureSampleCompare takes no bias (WGSL section N.N) (target wgsl) [project.translate.wgsl-texture-operand-unsupported]`: `Image::sample_depth_reference_with(bias)`

</details>

<details>
<summary>2 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through`: `half`
- `on vulkan-lavapipe, the translation did not run (invalid)`: `workgroup_memory_barrier_with_group_sync`

</details>
