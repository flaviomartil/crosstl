# CrossTL translation matrix: Slang to GLSL

Measured on commit [`f5ae5f3`](https://github.com/CrossGL/crosstl/commit/f5ae5f39b7ad4b8aa296fbc87a4fdd4b4683d01d) at 2026-12-29T01:56:40Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Slang probe whose feature GLSL has too straight to GLSL, and glslangValidator checked the result. The harness recorded compute probe verdicts (393 on vulkan-lavapipe). [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 100.0 %: 518 supported, 0 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>37 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, its native probe did not run (driver-rejected)` (29): `QuadAll`, `QuadAny`, `WaveMatch`, `WaveMultiBitAnd`, `WaveMultiBitOr`, `WaveMultiBitXor`, `WaveMultiMax`, `WaveMultiMin`, `WaveMultiPrefixBitAnd`, `WaveMultiPrefixBitOr`, `WaveMultiPrefixBitXor`, `WaveMultiPrefixExclusiveBitAnd`, `WaveMultiPrefixExclusiveBitOr`, `WaveMultiPrefixExclusiveBitXor`, `WaveMultiPrefixExclusiveMax`, `WaveMultiPrefixExclusiveMin`, `WaveMultiPrefixExclusiveProduct`, `WaveMultiPrefixExclusiveSum`, `WaveMultiPrefixInclusiveBitAnd`, `WaveMultiPrefixInclusiveBitOr`, `WaveMultiPrefixInclusiveBitXor`, `WaveMultiPrefixInclusiveMax`, `WaveMultiPrefixInclusiveMin`, `WaveMultiPrefixInclusiveProduct`, `WaveMultiPrefixInclusiveSum`, `WaveMultiPrefixProduct`, `WaveMultiPrefixSum`, `WaveMultiProduct`, `WaveMultiSum`
- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through` (6): `half`, `unpackHalf2x16ToHalf`, `unpackSnorm2x16ToHalf`, `unpackSnorm4x8ToHalf`, `unpackUnorm2x16ToHalf`, `unpackUnorm4x8ToHalf`
- `on vulkan-lavapipe, its native probe did not run (invalid)`: `InterlockedCompareExchangeFloatBitwise`
- `on vulkan-lavapipe, slangc writes no SPIR-V for it`: `dst`

</details>
