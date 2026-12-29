<!-- Written from coverage.json by tools/coverage/docs.py when the Coverage workflow publishes. Do not edit. -->

# WGSL

Measured on commit [`5ed4874`](https://github.com/CrossGL/crosstl/commit/5ed4874b3dd57dbdf6659a7cfcd6b443b440e4f4) at 2026-12-29T02:12:46Z (CrossTL 3.11.0) by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). The Coverage workflow writes this page from `coverage.json` each time it publishes; [COVERAGE.md](../COVERAGE.md) defines each outcome. Score = supported / (supported + refused + wrong).

The [backend guide](https://github.com/CrossGL/crosstl/blob/main/docs/source/backends/wgsl.rst) describes how CrossTL translates WGSL.

| Direction | Score | Supported | Refused | Wrong | Untested | Executed | Reference tool |
|---|---:|---:|---:|---:|---:|---|---|
| output | 100.0 % | 418 | 0 | 0 | 0 | 375 on vulkan-lavapipe, 8 on webgpu-vulkan | naga (30.0.1) |
| input | 100.0 % | 418 | 0 | 0 | 0 | 379 on vulkan-lavapipe, 8 on webgpu-vulkan | naga (30.0.1) |

## Feature lists

- [Tint's WGSL built-in function definitions](https://github.com/google/dawn/blob/ff7c6960f62d4249f967a78448918eec21705a86/src/tint/lang/wgsl/wgsl.def), pinned at `ff7c6960f62d`

## By category

Each cell counts the supported features of a category over its supported, refused and wrong ones.

| Category | output | input |
|---|---:|---:|
| compute | 34/34 | 34/34 |
| control-flow | 56/56 | 56/56 |
| function | 146/146 | 146/146 |
| graphics | 16/16 | 16/16 |
| operator | 48/48 | 48/48 |
| resource | 59/59 | 59/59 |
| stage | 3/3 | 3/3 |
| type | 56/56 | 56/56 |

## Translation pairs

The cells of the translation matrix that translate WGSL straight to another language or another language straight to it, measured on commit [`f5ae5f3`](https://github.com/CrossGL/crosstl/commit/f5ae5f39b7ad4b8aa296fbc87a4fdd4b4683d01d) at 2026-12-29T01:56:40Z. Each cell measures the features of the source's input row that the target has too, and its page lists the gaps.

| Source | Target | Score | Supported | Refused | Wrong | Untested | Executed |
|---|---|---:|---:|---:|---:|---:|---|
| WGSL | CUDA | [100.0 %](../pairs/wgsl-to-cuda.md) | 228 | 0 | 0 | 0 | compile-only |
| WGSL | GLSL ES | [100.0 %](../pairs/wgsl-to-gles.md) | 366 | 0 | 0 | 0 | compile-only |
| WGSL | GLSL | [100.0 %](../pairs/wgsl-to-glsl.md) | 375 | 0 | 0 | 0 | yes |
| WGSL | HIP | [100.0 %](../pairs/wgsl-to-hip.md) | 231 | 0 | 0 | 0 | compile-only |
| WGSL | HLSL | [100.0 %](../pairs/wgsl-to-hlsl.md) | 358 | 0 | 0 | 0 | yes |
| WGSL | Metal | [100.0 %](../pairs/wgsl-to-metal.md) | 359 | 0 | 0 | 0 | compile-only |
| WGSL | Mojo | [100.0 %](../pairs/wgsl-to-mojo.md) | 230 | 0 | 0 | 0 | compile-only |
| WGSL | OpenCL C | [100.0 %](../pairs/wgsl-to-opencl.md) | 257 | 0 | 0 | 0 | compile-only |
| WGSL | Rust | [100.0 %](../pairs/wgsl-to-rust.md) | 358 | 0 | 0 | 0 | yes |
| WGSL | Slang | [100.0 %](../pairs/wgsl-to-slang.md) | 371 | 0 | 0 | 0 | yes |
| WGSL | SPIR-V | [100.0 %](../pairs/wgsl-to-spirv.md) | 378 | 0 | 0 | 0 | yes |
| WGSL | WebGL | [100.0 %](../pairs/wgsl-to-webgl.md) | 15 | 0 | 0 | 0 | compile-only |
| CUDA | WGSL | [100.0 %](../pairs/cuda-to-wgsl.md) | 233 | 0 | 0 | 0 | yes |
| GLSL ES | WGSL | [100.0 %](../pairs/gles-to-wgsl.md) | 366 | 0 | 0 | 0 | compile-only |
| GLSL | WGSL | [99.7 %](../pairs/glsl-to-wgsl.md) | 376 | 1 | 0 | 0 | yes |
| HIP | WGSL | [100.0 %](../pairs/hip-to-wgsl.md) | 235 | 0 | 0 | 0 | yes |
| HLSL | WGSL | [95.2 %](../pairs/hlsl-to-wgsl.md) | 436 | 22 | 0 | 0 | yes |
| Metal | WGSL | [98.1 %](../pairs/metal-to-wgsl.md) | 361 | 7 | 0 | 0 | yes |
| Mojo | WGSL | [100.0 %](../pairs/mojo-to-wgsl.md) | 233 | 0 | 0 | 0 | yes |
| OpenCL C | WGSL | [100.0 %](../pairs/opencl-to-wgsl.md) | 273 | 0 | 0 | 0 | yes |
| Rust | WGSL | [98.7 %](../pairs/rust-to-wgsl.md) | 381 | 5 | 0 | 0 | yes |
| Slang | WGSL | [99.7 %](../pairs/slang-to-wgsl.md) | 385 | 1 | 0 | 0 | yes |
| SPIR-V | WGSL | [100.0 %](../pairs/spirv-to-wgsl.md) | 377 | 0 | 0 | 0 | yes |
| WebGL | WGSL | [100.0 %](../pairs/webgl-to-wgsl.md) | 257 | 0 | 0 | 0 | compile-only |
