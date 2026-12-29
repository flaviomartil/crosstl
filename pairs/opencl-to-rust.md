# CrossTL translation matrix: OpenCL C to Rust

Measured on commit [`f5ae5f3`](https://github.com/CrossGL/crosstl/commit/f5ae5f39b7ad4b8aa296fbc87a4fdd4b4683d01d) at 2026-12-29T01:56:40Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native OpenCL C probe whose feature Rust has too straight to Rust, and rust-gpu checked the result. The compute probes of its language constructs also ran on a runtime (212 on vulkan-lavapipe), compared with Rust's own probes. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 99.4 %: 308 supported, 1 refused, 1 wrong, 3 untested.

## Gaps

<details>
<summary>2 gaps: 1 refused, 1 wrong</summary>

Wrong, by cause:

- `the translation loses OpTypeSampler`: `shared-sampler`

Refused, by diagnostic:

- `project.translate.opencl-printf-value-unsupported: OpenCLPrintfValueUnsupportedError: OpenCL C printf returns an int (N, or -N on failure), and CrossGL printf, the Vulkan debug print, returns nothing, so its result cannot be read [project.translate.opencl-printf-value-unsupported]`: `printf`

</details>

<details>
<summary>3 untested: function 3</summary>

- `the target's own probe is rejected: error: Hypot not supported yet`: `hypot`
- `the target's own probe is rejected: error: saturating_add is not implemented yet`: `add_sat`
- `the target's own probe is rejected: error: saturating_sub is not implemented yet`: `sub_sat`

</details>

<details>
<summary>3 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, the translation binds other resources than the native probe` (2): `integer-storage-image`, `unorm-storage-image`
- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through`: `half`

</details>
