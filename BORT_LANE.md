# Agent, paint, editor and provider contracts

Baseline: public Sanguine 3D commit f19e607e7096f902de96e38fcfd510d5e63191e0. This original GPL-3.0-or-later lane uses Blood 0.0.26. No upstream Mixar source or brand assets copied. No inference calls, payments, credentials, geometry downloads, network adapters, real scenes or Tahu data. The current 45-tool catalog describes intended scope, not 45 executable tools.

## Implemented in agent_lane.blood

- Typed `LaneTool` commands: `PaintOpacity`, `PaintVisibility`, `EditorSpace` and `Rollback`. Local `LaneState` revision and receipt log. Stable identity, verified actor supplied by trusted host, viewer rejection, value ranges and exact target match. Pure preview exposes before/after; commit recalculates and binds all command fields and values, advances once, returns same receipt on exact replay, rejects reused intent with different payload. Rollback records inverse only for latest same-owner non-rollback action. No arbitrary code execution, file writes or network side effects. Local native proof only; durable host store, OS auth, command schema, atomic integration with core scene graph, multi-step DAG execution and verified external effect adapters remain gates. Bounded 256 layers / 4,096 receipts. Keep revision ordering and authenticated principal outside model-controlled input.
- Checked straight-alpha integer RGBA source-over. Exact channel/opacity/mask range 0..255; round nearest and reject malformed even when hidden. Binary base mask compatibility translates to 0/255, new lane supports continuous mask coverage. The original compositor had a concrete defect: semitransparent red over clear returned red=128 instead of straight red=255. Both existing `Rgba.over` and `composite` now route through checked `lane_composite`, returning `Option<Rgba>` instead of silently accepting invalid inputs. This deliberate unreleased API change requires callers to handle None. `lane_composite` intentionally remains byte-space (legacy compatible contract); the separate explicit linear-light path is `studio_paint_linear_srgb` in studio.blood, pinned with lane_composite by agent_lane_tests.blood. Pixel/layer control prototype only; brush-stroke rasterization, texture memory, tiling, UDIMs, blending modes, color-space conversion, node graph, baking and GPU editing remain unimplemented.
- Typed `ProviderSpec` for text/image generation, selected adapter ID and Local/Hosted/BYOK mode. Require exact full request binding (including ordered asset IDs, adapter, prompt, budget and options) to a host-produced grant before dispatch. Local must carry no credential or paid budget; remote requires network and sufficient explicit budget grant. BYOK holds host vault alias only. Validates duplicate asset IDs and mode shape, never reads key material nor accepts paths/URLs. `ProviderArtifact` validates typed bounded metadata, identity, required flags; host must independently decode actual file, verify hash, provenance, mesh topology/materials/UV and license. Dispatch and retry reconciliation require durable one-time request ledger and provider idempotency; no actual model or generation performed. Use audited host crypto/TLS and OS vault.
- Local moodboard and asset search: one stable reference per item, no double-weight from repeated tags, capped weight, rejects duplicate identity, filters eligible assets, deterministic input order. Does not implement semantic embeddings, external search, rights inference or asset import.
- Editor-space enum Layers/Properties/Assets/Chat, revisioned workspace intent. It does not render native editor UI.

## Contracts to integrate next

| Actor | Local interface | Required production boundary |
| --- | --- | --- |
| Agent / human | LaneCommand -> LaneDecision -> LaneResult | Bind global scene revision and principal once; one atomic state and receipt commit; typed tool registry and approval manager; actual scene edits/inspection |
| Painter | LanePaint -> PixelResult | Tile/stroke raster adapter with non-destructive layer DAG, masks/undo; linear-light color pipeline; GPU upload |
| Generation | ProviderSpec + ProviderGrant -> preflight; ProviderArtifact metadata | Trusted vault, audited network adapter, pricing/quotas, durable exact request ID, parse/validate actual output, user-approved imports |
| Discovery | LaneAsset / BoardReference | Verified local asset manifest and license flags, external search only through authorized providers, review before source import |
| Editor | EditorSpace | Platform windowing/viewport actions and scene selection scoped to editor instance |

Do not claim all Blender actions or Mixar feature parity merely because the catalog names them. Hermes owns scene, Antigravity owns independent QA, Muse owns integration/publication. Avoid branch overlap by importing the attached patch, not copying a conflicting main wholesale. Upstream Mixar source inventory and any derivative license obligations remain separate review. Public release owner must include full GPL license text and correct per-file notices before distribution.

## Reproduction

```sh
blood check .
blood lint .
blood test . --release
blood run . --release
```

Baseline 8/8 release tests. Lane adds 27 tests, total 35/35 passed, including 512 exact alpha boundary cases within two tests. Native demo entry prints commit=true, straight_alpha=true, pixel_r=255, pixel_a=128, provider_contract=true, network=false, artifact_metadata=true, board_score=7, assets=1. No full app, GUI, actual generated artifact or provider call claimed.
