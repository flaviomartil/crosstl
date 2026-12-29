# CrossTL translation matrix: HLSL to Rust

Measured on commit [`f5ae5f3`](https://github.com/CrossGL/crosstl/commit/f5ae5f39b7ad4b8aa296fbc87a4fdd4b4683d01d) at 2026-12-29T01:56:40Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native HLSL probe whose feature Rust has too straight to Rust, and rust-gpu checked the result. The harness recorded compute probe verdicts (400 on vulkan-lavapipe). [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 99.6 %: 561 supported, 2 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>2 gaps: 2 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: subgroup operation QuadReadAcrossX(vec2) has no spirv_std lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `QuadReadAcrossX`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: subgroup operation QuadReadLaneAt(vec2, uint) has no spirv_std lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `QuadReadLaneAt`

</details>

<details>
<summary>37 supported compute probes a runtime did not run</summary>

- `on vulkan-lavapipe, it reads a clock or a ray query, which no second run repeats` (31): `RayQuery.Abort`, `RayQuery.CandidateGeometryIndex`, `RayQuery.CandidateInstanceContributionToHitGroupIndex`, `RayQuery.CandidateInstanceID`, `RayQuery.CandidateInstanceIndex`, `RayQuery.CandidateObjectRayDirection`, `RayQuery.CandidateObjectRayOrigin`, `RayQuery.CandidateObjectToWorld4x3`, `RayQuery.CandidatePrimitiveIndex`, `RayQuery.CandidateTriangleBarycentrics`, `RayQuery.CandidateTriangleFrontFace`, `RayQuery.CandidateTriangleRayT`, `RayQuery.CandidateType`, `RayQuery.CommitNonOpaqueTriangleHit`, `RayQuery.CommittedGeometryIndex`, `RayQuery.CommittedInstanceContributionToHitGroupIndex`, `RayQuery.CommittedInstanceID`, `RayQuery.CommittedInstanceIndex`, `RayQuery.CommittedObjectRayDirection`, `RayQuery.CommittedObjectRayOrigin`, `RayQuery.CommittedObjectToWorld4x3`, `RayQuery.CommittedPrimitiveIndex`, `RayQuery.CommittedRayT`, `RayQuery.CommittedStatus`, `RayQuery.CommittedTriangleBarycentrics`, `RayQuery.CommittedTriangleFrontFace`, `RayQuery.Proceed`, `RayQuery.RayFlags`, `RayQuery.RayTMin`, `RayQuery.WorldRayDirection`, `RayQuery.WorldRayOrigin`
- `on vulkan-lavapipe, dxc writes no SPIR-V for it` (3): `InterlockedCompareExchangeFloatBitwise`, `InterlockedCompareStoreFloatBitwise`, `IsHelperLane`
- `on vulkan-lavapipe, its SPIR-V declares a 16-bit float, which lavapipe does not round through` (3): `asfloat16`, `dot2add`, `half`

</details>
