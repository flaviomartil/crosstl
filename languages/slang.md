<!-- Written from coverage.json by tools/coverage/docs.py when the Coverage workflow publishes. Do not edit. -->

# Slang

Measured on commit [`5ed4874`](https://github.com/CrossGL/crosstl/commit/5ed4874b3dd57dbdf6659a7cfcd6b443b440e4f4) at 2026-12-29T02:12:46Z (CrossTL 3.11.0) by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). The Coverage workflow writes this page from `coverage.json` each time it publishes; [COVERAGE.md](../COVERAGE.md) defines each outcome. Score = supported / (supported + refused + wrong).

The [backend guide](https://github.com/CrossGL/crosstl/blob/main/docs/source/backends/slang.rst) describes how CrossTL translates Slang.

| Direction | Score | Supported | Refused | Wrong | Untested | Executed | Reference tool |
|---|---:|---:|---:|---:|---:|---|---|
| output | 100.0 % | 714 | 0 | 0 | 8 | 498 on vulkan-lavapipe | slangc (2026.20) |
| input | 100.0 % | 714 | 0 | 0 | 8 | 498 on vulkan-lavapipe | slangc (2026.20) |

## Feature lists

- [Slang v2026.20 core module: HLSL-compatible built-in functions](https://github.com/shader-slang/slang/blob/d9ede2dd5836afc0e9586da18d9236b171d0faa8/source/slang/hlsl.meta.slang), pinned at `d9ede2dd5836`
- [Slang v2026.20 core module: core built-in functions](https://github.com/shader-slang/slang/blob/d9ede2dd5836afc0e9586da18d9236b171d0faa8/source/slang/core.meta.slang), pinned at `d9ede2dd5836`

## By category

Each cell counts the supported features of a category over its supported, refused and wrong ones.

| Category | output | input |
|---|---:|---:|
| compute | 37/37 | 37/37 |
| control-flow | 62/62 | 62/62 |
| function | 344/344 | 344/344 |
| graphics | 67/67 | 67/67 |
| operator | 51/51 | 51/51 |
| resource | 69/69 | 69/69 |
| stage | 14/14 | 14/14 |
| type | 70/70 | 70/70 |

## Translation pairs

The cells of the translation matrix that translate Slang straight to another language or another language straight to it, measured on commit [`f5ae5f3`](https://github.com/CrossGL/crosstl/commit/f5ae5f39b7ad4b8aa296fbc87a4fdd4b4683d01d) at 2026-12-29T01:56:40Z. Each cell measures the features of the source's input row that the target has too, and its page lists the gaps.

| Source | Target | Score | Supported | Refused | Wrong | Untested | Executed |
|---|---|---:|---:|---:|---:|---:|---|
| Slang | CUDA | [100.0 %](../pairs/slang-to-cuda.md) | 267 | 0 | 0 | 0 | compile-only |
| Slang | GLSL ES | [99.8 %](../pairs/slang-to-gles.md) | 470 | 1 | 0 | 4 | compile-only |
| Slang | GLSL | [100.0 %](../pairs/slang-to-glsl.md) | 518 | 0 | 0 | 0 | yes |
| Slang | HIP | [100.0 %](../pairs/slang-to-hip.md) | 269 | 0 | 0 | 0 | compile-only |
| Slang | HLSL | [100.0 %](../pairs/slang-to-hlsl.md) | 540 | 0 | 0 | 0 | yes |
| Slang | Metal | [100.0 %](../pairs/slang-to-metal.md) | 443 | 0 | 0 | 0 | compile-only |
| Slang | Mojo | [100.0 %](../pairs/slang-to-mojo.md) | 247 | 0 | 0 | 0 | compile-only |
| Slang | OpenCL C | [100.0 %](../pairs/slang-to-opencl.md) | 304 | 0 | 0 | 0 | compile-only |
| Slang | Rust | [99.8 %](../pairs/slang-to-rust.md) | 468 | 1 | 0 | 0 | yes |
| Slang | SPIR-V | [100.0 %](../pairs/slang-to-spirv.md) | 499 | 0 | 0 | 0 | yes |
| Slang | WebGL | [100.0 %](../pairs/slang-to-webgl.md) | 17 | 0 | 0 | 0 | compile-only |
| Slang | WGSL | [99.7 %](../pairs/slang-to-wgsl.md) | 385 | 1 | 0 | 0 | yes |
| CUDA | Slang | [100.0 %](../pairs/cuda-to-slang.md) | 298 | 0 | 0 | 0 | yes |
| GLSL ES | Slang | [100.0 %](../pairs/gles-to-slang.md) | 452 | 0 | 0 | 4 | compile-only |
| GLSL | Slang | [100.0 %](../pairs/glsl-to-slang.md) | 502 | 0 | 0 | 0 | yes |
| HIP | Slang | [100.0 %](../pairs/hip-to-slang.md) | 299 | 0 | 0 | 0 | yes |
| HLSL | Slang | [100.0 %](../pairs/hlsl-to-slang.md) | 528 | 0 | 0 | 0 | yes |
| Metal | Slang | [99.8 %](../pairs/metal-to-slang.md) | 439 | 0 | 1 | 0 | yes |
| Mojo | Slang | [100.0 %](../pairs/mojo-to-slang.md) | 245 | 0 | 0 | 0 | yes |
| OpenCL C | Slang | [99.7 %](../pairs/opencl-to-slang.md) | 314 | 1 | 0 | 0 | yes |
| Rust | Slang | [100.0 %](../pairs/rust-to-slang.md) | 484 | 0 | 0 | 0 | yes |
| SPIR-V | Slang | [100.0 %](../pairs/spirv-to-slang.md) | 484 | 0 | 0 | 0 | yes |
| WebGL | Slang | [100.0 %](../pairs/webgl-to-slang.md) | 267 | 0 | 0 | 0 | compile-only |
| WGSL | Slang | [100.0 %](../pairs/wgsl-to-slang.md) | 371 | 0 | 0 | 0 | yes |

## Gaps

A diagnostic drops its line numbers and writes the probe's own variables as `<probe>`, and one that several features share writes each feature's name as `<feature>`.

### Output

Untested, by reason:

- `needs the OptiX SDK headers in CROSSTL_COVERAGE_OPTIX_INCLUDE` (8): `GetInstanceTraversable`, `GetTransformListHandle`, `GetTransformListSize`, `GetTraversableChild`, `GetTraversableInstanceId`, `GetTraversableObjectToWorld`, `GetTraversableTransformType`, `GetTraversableWorldToObject`

### Input

Untested, by reason:

- `needs the OptiX SDK headers in CROSSTL_COVERAGE_OPTIX_INCLUDE` (8): `GetInstanceTraversable`, `GetTransformListHandle`, `GetTransformListSize`, `GetTraversableChild`, `GetTraversableInstanceId`, `GetTraversableObjectToWorld`, `GetTraversableTransformType`, `GetTraversableWorldToObject`
