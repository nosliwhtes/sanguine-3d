# Bloodshot source provenance

Upstream: https://github.com/anomalyco/bloodshot, `dev` commit `2cd52fb5b5124938091321311be55fdecbc7b859`. Copyright (c) 2026 Anomaly; MIT license in `BLOODSHOT-MIT-LICENSE.txt`. Sanguine's original and adapted glue remains GPL-3.0-or-later; preserve both notices. No upstream assets, fonts, audio, sample libraries, hosted services, model weights, shader tables or third-party simulation code copied.

| Sanguine file | Pinned upstream file | Adaptation |
|---|---|---|
| bloodshot_rgb.blood | src/core/color/rgb.blood | Keep f64 transfer implementation and upstream tests. Replace UI-only reference in the exhaustive sRGB test with independent IEC formula. Test-only convenience exports become private to satisfy Sanguine's binary lint. |
| bloodshot_time_map.blood | src/core/time_map.blood | Retain upstream implementation and namespace; add license header. Sanguine's typed StudioTiming bounds composition depth and input size. |
| bloodshot_transform3d.blood | src/geometry/mesh/transform3d.blood | Replace UI sRGB dependency with vendored transfer; supply small vector dot product; test-only helpers remain private until wired. |
| studio_geometry.blood | src/geometry/mesh/mesh3d_primitives.blood | Adapt profile-ring topology and seam/cap construction to bounded Sanguine mesh, normal/UV, checked OBJ and native typed input. |

The reference source targets Bloodshot's own toolchain (README says Blood 0.0.23); this isolated candidate passed Sanguine's installed Blood 0.0.26. Do not infer entire upstream engine compatibility from these modules. The public repository's MIT notice does not automatically license unrelated media or its separately attributed third-party material. Review each new import independently.

`studio_glb.blood` adapts the GLB header/chunk packing and accessor layout approach from upstream `src/geometry/io/glb_export.blood`. It emits only one bounded static mesh with positions, normals, flipped-V UVs, uint32 indices and a linear metallic-roughness material. Upstream full scene/image/texture/extension code and assets remain outside this candidate.
