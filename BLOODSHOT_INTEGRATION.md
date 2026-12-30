# Sanguine studio integration candidate

Baseline `83ed07df391e352e8cab8340be5ccacea1c74bac`. This isolated candidate carries the independently recovered Antigravity narrow-repair proof (48/48 tests), then links selected MIT Bloodshot source modules from `2cd52fb5b5124938091321311be55fdecbc7b859` into the application. No main-branch promotion or Tahu changes. `third_party/BLOODSHOT-PROVENANCE.md` documents each upstream file and adaptation.

## Executable additions

- Rational frame clock (integer nanoseconds, 1–240 fps, including fractional 30000/1001; endpoint and overflow bounds), typed clip speed/offset/reverse/loop/clamp and unwrapped shutter sampling. Pure scene evaluation from frame index, no running simulation, external I/O or mutable clock.
- Stable-ID topologically ordered object hierarchy, validated keyframes, affine parent transforms, inherited visibility, scene geometry/index gate and checked camera basis. Any frame may be queried independently. The legacy scene representation remains intact.
- Explicit linear-light sRGB paint, unassociated RGBA 8-bit IO with f64 premultiplied accumulation. The previous byte-space alpha contract remains compatible; new color-managed path is explicit. `lane_composite` stays intentionally byte-space for that legacy contract (see agent_lane.blood comment); `studio_paint_linear_srgb` is the only linear-light path, and agent_lane_tests.blood pins both outputs plus their deliberate difference. Tests check white/black 188, inverted 187, red/blue 188/187, straight red over clear and faint multilayer coverage. No GPU texture or ICC/OCIO display pipeline yet.
- Profile lathe, capped axis handling, analytic normals, UV seam, bounded indices, finite unit normals, rejecting degenerate mesh and injected OBJ names. Native command accepts typed JSON and returns actual OBJ position/texture/normal/triangle records; rejected input emits no OBJ. No hidden filesystem write.
- CPU frame-sequence preflight with bounded aggregate work, first rejected frame and peak visible triangle count. This is scene/time/geometry QA, not image-quality measurement or a render.

## Native use

```sh
blood check .
blood lint .
blood test . --engine native --release
blood build . --release -o sanguine3d
./sanguine3d
printf '%s\n' '{"name":"Sanguine_Lathe","segments":32,"profile":[{"radius":0.0,"height":0.0},{"radius":1.0,"height":0.0},{"radius":1.0,"height":2.0},{"radius":0.0,"height":2.0}]}' | ./sanguine3d --studio-lathe-obj > lathe.obj
```

The native demo runs Sanguine's original agent lane, color-managed paint, sampled scene, camera, lathe and CPU frame preflight. Agent-facing CLI geometry is deliberately narrow; no provider dispatch, arbitrary file paths or shell execution. `--studio-lathe-obj` is an offline pure computation, not a scene mutation. The 45-item AI tool catalog remains a specification, not 45 fully integrated actions.

## Next integration gates

1. Reconcile recovered repair proof against independent adverse cases; verify no regressions or speculative paid-dispatch claims. Preserve license and provenance.
2. Adopt upstream Bloodshot `Mesh3D` topology/UV/normal representation and GLB/GLTF codecs through a bounded local scene adapter with exact import/export parity; current isolated lathe/OBJ only.
3. Evaluate pinned `src/scene`, material, PBR and renderer host packages on the current Blood toolchain. Use existing GPU/FFI dependencies only after verified compatibility; no installation or downloading media in this candidate.
4. Design a native viewport and editor as the Sanguine human/agent front end, with typed scene diff preview, revision, principal, bounded exact commit and rollback across geometry and paint. Use one authoritative scene graph instead of competing mutable render and editor states.
5. After real scene render integration, add independent pixel/temporal/geometry checks, actual material/camera/shading, frame hash/random-order parity, deterministic motion blur, glTF/GLB roundtrip and UI/agent parity. Simulation, sculpt/rigging, PBR/texture/bake and compositor are still pending. No audio or movie work. Do not claim Blender or Bloodshot parity from this scoped native slice.

## Second slice: binary glTF 2.0

The same validated procedural mesh now exports self-contained GLB with linear PBR base color, metallic/roughness, alpha mode, UV V-flip, normals and uint32 indices via `--studio-lathe-glb`. Input remains typed bounded JSON (add `material` with 0–255 `r/g/b/a` plus `metallic` and `roughness` in [0,1]). No external URIs/images, arbitrary file paths, hosted services or mesh import. Native deterministic-byte tests and an independent binary parser verified header, chunks, accessor/count/range/alignment, positions/min/max, finite normals, UVs, indices and material values for a 132-vertex/128-triangle GLB.

```sh
printf '%s\n' '{"name":"Sanguine_Lathe","segments":32,"profile":[{"radius":0.0,"height":0.0},{"radius":1.0,"height":0.0},{"radius":1.0,"height":2.0},{"radius":0.0,"height":2.0}],"material":{"r":128,"g":64,"b":32,"a":255,"metallic":0.25,"roughness":0.4}}' | ./sanguine3d --studio-lathe-glb > lathe.glb
```

This adds static geometry interchange in Sanguine; a general GLB/glTF reader, multi-mesh scene export, embedded textures, extensions, full PBR rendering and third-party importer parity remain open.

## Third slice: native canonical GLB import and lossless round-trip

Two stdin/stdout commands read only the exact self-contained single-mesh
manifest produced by Sanguine's current exporter:

```sh
./sanguine3d --studio-import-glb-obj < lathe.glb > lathe-imported.obj
./sanguine3d --studio-roundtrip-glb < lathe.glb > lathe-replayed.glb
cmp lathe.glb lathe-replayed.glb
```

Validate the 16 MiB file and 64 KiB manifest limits, header/chunk lengths,
counts, binary geometry bounds, finite unit normals, UVs, indices and
quantized PBR channels. Regenerate and compare the complete manifest to
reject unsupported semantics, alternate layouts, duplicate/unknown fields,
false bounds and external references rather than silently dropping them.
No URI dereferencing, external textures, extensions, material maps or
arbitrary file access. This deliberately rejects valid noncanonical glTF;
general import remains a separate gate. OBJ preserves geometry, not PBR;
GLB-to-GLB preserves the current static self-produced format.

Native release: 71/71 tests, lint 0, native build. Independent CLI oracle:
47/47 cases, including 20 additional meshes/materials, exact GLB byte
replay, 132 positions/normals/UVs and 128 face indices checked against
binary streams, and 25 rejected malformed/unsupported inputs without
partial stdout. The original 6,820-byte fixture SHA256
4756a61eafc9bff203749d313dace788c056c92797773be5a715f41b263a7fa4
replayed exactly. No GPU renderer or independent external-viewer parity
claimed.
