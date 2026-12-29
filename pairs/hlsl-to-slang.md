# CrossTL translation matrix: HLSL to Slang

Measured on commit [`f5ae5f3`](https://github.com/CrossGL/crosstl/commit/f5ae5f39b7ad4b8aa296fbc87a4fdd4b4683d01d) at 2026-12-29T01:56:40Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native HLSL probe whose feature Slang has too straight to Slang, and slangc checked the result. The harness recorded compute probe verdicts (383 on vulkan-lavapipe). [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 100.0 %: 528 supported, 0 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>17 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through` (6): `asfloat16`, `asint16`, `asuint16`, `f16tof32`, `f32tof16`, `half`
- `on vulkan-lavapipe, its native probe did not run (driver-rejected)` (6): `WaveMatch`, `WaveMultiPrefixBitAnd`, `WaveMultiPrefixBitOr`, `WaveMultiPrefixBitXor`, `WaveMultiPrefixProduct`, `WaveMultiPrefixSum`
- `on vulkan-lavapipe, dxc writes no SPIR-V for it` (4): `InterlockedCompareExchangeFloatBitwise`, `InterlockedCompareStoreFloatBitwise`, `IsHelperLane`, `WaveMultiPrefixCountBits`
- `on vulkan-lavapipe, the translation did not run (invalid)`: `cross`

</details>
