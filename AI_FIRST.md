# AI-First Design

Sanguine 3D treats the agent as a first-class operator, not a chat sidebar.

## Rule

Every human action in Blender gets an AI tool with typed inputs, scene inspection, dry-run preview, approval policy, execution, verification, and rollback. Sanguine adds generation, semantic search, moodboards, collaboration review, and batch automation beyond Blender.

## Tool contract

Each AI tool declares:

- Name
- Category
- Description
- Scene mutation flag
- Approval requirement
- Dry-run support
- Rollback support

Current catalog: 45 tools across scene, object, mesh, sculpt, curve, surface, metaball, text, Grease Pencil, armature, lattice, empty, light, camera, speaker, material, shader nodes, geometry nodes, texture paint, vertex paint, weight paint, UV, animation, rigging, constraints, physics, particles, hair, simulation, rendering, compositing, sequencer, tracking, scripting, import/export, generation, moodboard, asset search, collaboration, and automation.

## Agent loop

1. Inspect scene, selection, references, and constraints.
2. Plan steps with named tools.
3. Dry-run each mutating step and show scene diff.
4. Ask approval for spend, external sends, deletes, publishing, long renders, simulation bakes, scripts, imports, exports, and generation.
5. Execute approved steps.
6. Verify geometry, materials, animation, render, and file outputs.
7. Roll back failed steps or present repair options.

## Beyond Blender

- Prompt-to-scene and moodboard-to-scene generation
- Semantic asset search and kitbash assembly
- Automatic retopology, UV, PBR, LOD, and turntable batches
- Version compare, comments, approval, and handoff packages
- Data-driven variants and pipeline jobs
- Multi-agent lanes for modeling, painting, rigging, animation, lighting, render, and QA
