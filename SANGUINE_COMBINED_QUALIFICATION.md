# Combined Sanguine qualification (Linux x86-64)

The combined source integrates the scene-document changes from
`147cd91`, `c5fc794`, `7bf238e` and the verified Blood 0.0.28 pin from
`453a761` on top of the canonical `5f2cec3` baseline. Scene-document
implementation and tests match the original candidate bytes exactly.
The previous main, source worktrees and artifacts remain preserved.

## Native gates

Both a fresh separate 0.0.26 reference (original unpinned package
manifest) and the pinned 0.0.28 candidate passed offline type check,
lint (zero findings), all 82 native release tests and release
compilation, with verdict/object caches disabled.

- 0.0.26 native binary SHA-256:
  `c737af5fe67bf0be787524149f4507e0aa75b45e26f6f6ef3cba6d6cf86417b5`.
- 0.0.28 native binary SHA-256:
  `46b90aa982b3c8b04762bfb82efa0607d545028ab5bd54942857f3fb1f20d537`.
- 40/40 synthetic native CLI comparisons match stdout, stderr and exit
  status exactly between the two combined builds.
- The earlier 28 CLI cases retain 26 byte-identical prior behaviors;
  the demo keeps its entire original byte prefix and adds two document
  lines, while the unsupported-option usage text adds only the two new
  commands (still exit 2 with empty stdout).
- All five GLB roundtrips retain their exact original bytes; the
  6,820-byte 32-segment fixture retains SHA-256
  `4756a61eafc9bff203749d313dace788c056c92797773be5a715f41b263a7fa4`.
- Twelve new CLI cases cover canonical envelope equality at 24 and
  30000/1001 fps, empty envelope, imported clock frame sampling,
  short-range sampling, noncanonical input, unsupported version,
  zero frames, invalid parent, malformed JSON and an unsupported
  embedded-project source. Every refusal returns 2 with empty stdout.
- Combined differential receipt SHA-256:
  `a4c87fd8d832a7f956f476a19d2bd92f8405a04b8d59d0b734598db8742b7b0e`.

The earlier [pin-only qualification](BLOOD_028_QUALIFICATION.md)
documents the preceding 73-test baseline, not the combined count.

This establishes the isolated native CPU CLI and typed document-envelope
scope. It does not establish general glTF ingestion, arbitrary scene
geometry persistence, a GUI, GPU rendering, remote providers,
production installation or full Blender parity. No live project data,
credentials, binary artifacts or agent configuration accompany the
source update.
