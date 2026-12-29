# CrossTL translation matrix: Slang to Rust

Measured on commit [`f5ae5f3`](https://github.com/CrossGL/crosstl/commit/f5ae5f39b7ad4b8aa296fbc87a4fdd4b4683d01d) at 2026-12-29T01:56:40Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Slang probe whose feature Rust has too straight to Rust, and rust-gpu checked the result. The harness recorded compute probe verdicts (364 on vulkan-lavapipe). [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 99.8 %: 468 supported, 1 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>1 gaps: 1 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.rust-buffer-reference-unsupported: BufferReferenceUnsupportedError: 'cgl_pointer_half2' is a buffer reference, the N-bit address of a block in device memory (GL_EXT_buffer_reference), which rust output cannot hold; Vulkan GLSL, SPIR-V, Slang, Metal, CUDA, HIP and OpenCL C output can (target rust) [project.translate.rust-buffer-reference-unsupported]`: `InterlockedAddF16x2`

</details>

<details>
<summary>14 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through` (8): `asfloat16`, `f32tof16_`, `half`, `unpackHalf2x16ToHalf`, `unpackSnorm2x16ToHalf`, `unpackSnorm4x8ToHalf`, `unpackUnorm2x16ToHalf`, `unpackUnorm4x8ToHalf`
- `on vulkan-lavapipe, it reads a clock or a ray query, which no second run repeats` (4): `clock2x32ARB`, `clockARB`, `getRealtimeClock`, `getRealtimeClockLow`
- `on vulkan-lavapipe, its native probe did not run (invalid)`: `InterlockedCompareExchangeFloatBitwise`
- `on vulkan-lavapipe, slangc writes no SPIR-V for it`: `dst`

</details>
