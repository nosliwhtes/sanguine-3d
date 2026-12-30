# Architecture

## Goal

Rewrite Mixar in Blood as an AI-first native 3D creation suite. Every human Blender action gets a typed AI tool with inspection, dry-run, approval, verification, and rollback. Generation, semantic search, moodboards, collaboration, and batch automation extend Blender.

## Boundaries

- Blood owns application logic, scene state, mesh operations, paint compositing, agent planning, provider contracts, import/export, and tests.
- Platform graphics, windowing, GPU, and OS integration enter through Blood packages or explicit FFI boundaries.
- Hosted AI services stay behind provider adapters. Bring-your-own-key and local providers share the same request contracts.
- Unaudited Blood cryptography and TLS stay out of production paths.
- Brand assets stay out of this repository.

## Current core

`main.blood` carries the first tested slice:

- `Vec3` math
- `Mesh` cube generation, translation, triangle count, OBJ export
- `Scene` and `SceneObject`
- `PaintLayer` compositing
- `AgentStep` planning with approval state
- `GenerationRequest` validation
- `MoodboardItem` scoring
- `Asset` tag search
- 45-tool AI catalog covering Blender human actions and Sanguine extensions

## Next modules

1. Scene graph hierarchy, transforms, collections, selection, undo history.
2. Mesh editing operations, modifiers, UV maps, materials, textures.
3. Viewport renderer, camera, lights, gizmos, editor spaces.
4. Animation timeline, keyframes, rigging, constraints.
5. Sculpt, simulation, particles, geometry nodes.
6. Paint brushes, masks, UDIM tiles, baking, decals.
7. Agent tool registry, scene diff preview, approval, rollback.
8. Provider adapters for hosted, BYOK, and local generation.
9. Import/export for glTF, OBJ, FBX, USD, Alembic, and Blender scene interchange.
10. Parity tests against upstream Mixar behavior and Blender workflows.
