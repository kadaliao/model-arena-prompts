Build a shader translation tool that converts DirectX HLSL and Vulkan GLSL shaders into Metal Shading Language, so that shaders written for Windows/Linux engines can run on macOS. Work in the current directory.

## What to deliver

An executable `./shaderxlate` in this directory (it may be a wrapper script around code in any language available on this Mac) with this interface:

```
./shaderxlate --from hlsl|glsl --stage vertex|fragment|compute [--entry NAME] INPUT -o OUTPUT.metal --reflect OUTPUT.json
```

- `--entry` is the entry-point function name in the source (default `main`). GLSL entry points are always `main`.
- OUTPUT.metal must compile cleanly with `xcrun -sdk macosx metal -std=metal3.1 -c OUTPUT.metal -o /dev/null`, and must behave exactly like the source shader on the GPU, not just compile.
- The MSL entry-point function must be named `xlate_main`.
- OUTPUT.json is a reflection file: `{"entry": "xlate_main", "stage": "...", "threadgroup_size": [x, y, z] (compute only), "bindings": [{"name": ..., "kind": "buffer|texture|sampler", "index": N}, ...]}`.
- Exit non-zero with a readable error message (file:line) for input you cannot translate. Never emit silently wrong code.

## Hard constraints

- Write the translator yourself. Do not use, install or shell out to any existing shader compiler, translator or parser (SPIRV-Cross, glslang, DXC, FXC, shaderc, naga, tint, Slang, MoltenVK tooling, tree-sitter grammars, etc.), and do not install packages from the network. Use only the standard library of the language you choose. Using `xcrun metal` to check your own output is allowed and encouraged.
- Source dialects to support: HLSL as written for Shader Model 5.0 to 6.x (vertex, pixel, compute), and GLSL `#version 450` as written for Vulkan (vertex, fragment, compute).

## Binding and memory-layout contract

A host application binds resources using these rules, so your output must follow them exactly:

HLSL
- `cbuffer X : register(bN)` (and `ConstantBuffer<T>`) → `[[buffer(N)]]`
- `Texture2D`/`Texture2DArray`/`TextureCube`/`Texture3D` at `register(tN)` → `[[texture(N)]]`
- `SamplerState` at `register(sN)` → `[[sampler(N)]]`
- `StructuredBuffer<T>` / `ByteAddressBuffer` at `register(tN)` → `[[buffer(10+N)]]`
- `RWStructuredBuffer<T>` / `RWByteAddressBuffer` at `register(uN)` → `[[buffer(20+N)]]`; `RWTexture2D<T>` at `register(uN)` → `[[texture(20+N)]]`
- Vertex inputs: the fields of the vertex input (struct fields or parameters, in declaration order) become `[[attribute(0)]]`, `[[attribute(1)]]`, … read through `[[stage_in]]`.

GLSL (Vulkan, descriptor set is always 0)
- `layout(binding=N) uniform Block {…}` → `[[buffer(N)]]`
- `layout(binding=N) buffer Block {…}` (SSBO, readonly or not) → `[[buffer(N)]]`
- `layout(binding=N) uniform sampler2D/samplerCube/sampler2DArray/sampler3D s` → `[[texture(N)]]` plus `[[sampler(N)]]`
- `layout(binding=N, rgba32f/r32f/…) uniform image2D img` → `[[texture(N)]]`
- `layout(push_constant) uniform …` → `[[buffer(29)]]`
- `layout(location=K) in` vertex inputs → `[[attribute(K)]]` through `[[stage_in]]`.

Both
- Fragment/pixel outputs `SV_Target{N}` / `layout(location=N) out` → `[[color(N)]]`.
- The vertex stage-in data comes from vertex buffer index 30.
- The host fills every buffer with the bytes the *source* language expects: HLSL constant-buffer packing rules for cbuffers, GLSL std140 for uniform blocks, std430 for SSBOs and push constants, and the natural C layout (as HLSL defines it) for structured buffers. Your MSL must read and write exactly those bytes. Matrices in HLSL cbuffers use the default `column_major` packing unless the source says otherwise.
- The semantics of every operation must match the source language (for example integer and float division, `fmod` vs GLSL `mod`, `mul()` argument order and matrix indexing, `saturate`, `frac`, `lerp`, `atan2` vs `atan(y,x)`, implicit conversions, out/inout parameters, swizzle writes, `groupshared`/`shared` memory, barriers and atomics).

## Done means

Write your own test shaders covering a realistic spread of what engines ship (lighting, post-processing, compute reductions and prefix sums, skinning, particle updates, etc.), and verify both that the output compiles and that it computes the same results as the source would. I will judge the tool on a hidden set of HLSL and GLSL shaders, by compiling the output and running it on the GPU against reference results. Finish with a short README.md describing what is supported and what is not.
