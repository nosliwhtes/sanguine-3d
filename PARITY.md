# Parity Matrix

Upstream: Mixar-AI/mixar-app `da59e586c774177367de76fb8e7be98b68382999`.

| Area | Upstream surface | Blood rewrite state |
| --- | --- | --- |
| Blender base | Blender 5.3 fork, sculpting, animation, simulation, rendering, scripting | Core scene and mesh slice started |
| Agent chat | Mixie plans and executes scene tasks | AI-first 45-tool catalog, planning, approval, dry-run, rollback contracts started |
| Layer painting | Stacked layers, masks, node materials, baking, UDIM, decals, export | Layer compositing started |
| Generation | Text-to-3D, image-to-3D, retopology, auto UV | Request validation started |
| Moodboards | Reference boards, scene generation, lookdev | Moodboard scoring started |
| Asset search | Neural embedding search | Tag search started |
| BYOK | OpenAI, Anthropic, other provider keys | Provider kind contract started |
| Editor spaces | Layers, Properties, Assets, Chat | Planned |
| Hosted backend | Closed-source Mixar service | Provider adapter replacement planned |
| File IO | Blender scene and asset workflows | OBJ export started |

## Gates

- Blood check passes.
- Blood lint passes with zero findings.
- Blood release tests pass.
- Each parity row needs a checked deliverable, test evidence, and license review before anyone marks the row done.
