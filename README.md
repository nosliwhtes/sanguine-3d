# Sanguine 3D

AI-first Blood rewrite of Mixar, the AI-powered 3D suite built as a Blender offshoot. The agent gets typed tools for every human Blender action, plus generation, semantic search, moodboards, collaboration, and batch automation.

Upstream reference: https://github.com/Mixar-AI/mixar-app at commit `da59e586c774177367de76fb8e7be98b68382999`.

Status: initial Blood core. This repository starts the rewrite with tested Blood modules for scene objects, mesh generation, OBJ export, layered paint compositing, agent planning, a 45-tool AI catalog, generation request validation, moodboard scoring, and asset search. Full Blender parity, viewport UI, sculpting, animation, simulation, rendering, hosted backend replacement, and provider integrations remain active work lanes.

## Run

```sh
blood check .
blood lint .
blood test . --release
blood run . --release
```

Expected demo output starts with:

```text
sanguine-3d scene=Sanguine 3D Demo objects=1 triangles=12
```

## Rewrite lanes

- Core scene engine: scene graph, mesh, materials, animation, file IO.
- Agent lane: chat planning, tool execution, approval gates, BYOK provider adapters.
- Painting lane: layer stack, masks, node materials, baking, UDIM, decals, export.
- Generation lane: text-to-3D, image-to-3D, retopology, UV unwrap, provider contracts.
- Discovery lane: moodboards, scene generation prompts, asset embedding search.
- QA lane: parity matrix, license and trademark compliance, security review, differential tests.

## License and trademarks

This rewrite uses GPL-3.0-or-later. Upstream Mixar source uses GPL-3.0-or-later for Mixar-original code and GPL-2.0-or-later for Blender-derived files, with per-file SPDX records. Mixar brand assets and trademarks stay with their owners. This repository carries no Mixar logos, icons, or wordmarks.

## Bloodshot studio candidate

See [BLOODSHOT_INTEGRATION.md](BLOODSHOT_INTEGRATION.md) for native color management, deterministic timeline/tree sampling, camera transforms, bounded procedural lathe/OBJ export and CPU scene preflight. The candidate includes selected MIT-licensed Bloodshot source with the pinned provenance and notice in `third_party/`. The native static GLB exporter now emits validated geometry and a simple PBR material. GUI, GPU renderer, general glTF/GLB import and full feature parity remain future integration gates.
