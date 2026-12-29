# CrossTL translation matrix: Rust to OpenCL C

Measured on commit [`f5ae5f3`](https://github.com/CrossGL/crosstl/commit/f5ae5f39b7ad4b8aa296fbc87a4fdd4b4683d01d) at 2026-12-29T01:56:40Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Rust probe whose feature OpenCL C has too straight to OpenCL C, and clang checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 100.0 %: 309 supported, 0 refused, 0 wrong, 3 untested.

## Gaps

<details>
<summary>3 untested: function 3</summary>

- `untested in the rust input row: the probe itself is rejected: error: Hypot not supported yet`: `Float::hypot`
- `untested in the rust input row: the probe itself is rejected: error: saturating_add is not implemented yet`: `IVec3::saturating_add`
- `untested in the rust input row: the probe itself is rejected: error: saturating_sub is not implemented yet`: `IVec3::saturating_sub`

</details>
