# Blood 0.0.28 candidate qualification (Linux x86-64)

Source baseline: `5f2cec33cef774ad030170946930f371a8806e2c` (Sanguine 3D main). This isolated worktree deliberately leaves the main checkout, untracked tool configuration, older toolchains, and deployed/installed binaries unchanged. The previous documented qualification used Blood 0.0.26. The package had no explicit toolchain or dependencies/lockfile. Read the bundled 0.0.27 and 0.0.28 migration notes first. Official cumulative `rewrite --to 0.0.28 --from 0.0.26` preview and apply both report zero source changes; `toolchain use 0.0.28` adds an explicit manifest pin. No custom source modifications or cryptographic/TLS changes.

## Actual native evidence

- Blood 0.0.26 (`#9278c48e`, store `#33f2e756`): check PASS, lint zero, 73/73 native release tests, build PASS.
- Blood 0.0.28 (`#de7e0ab5`, store `#b6a0044a`): fresh per-version store check PASS, lint zero, 73/73 native release tests, build PASS.
- Prior compiler binary output SHA256 `323c7cf740c4e63f6277abf4501676a691358a7fbcbfb917250e14f029e6ccde`, new output SHA256 `419e9a853cba99ef87fca64c8893fd16abfd9d1e8c8b7860c8afac5acdc8aa61`.
- 28/28 actual CLI differential calls match exact stdout, stderr, and exit codes across the old and new binaries: one demo, five profile-lathe OBJ exports, five static GLB exports, five GLB-to-OBJ imports, five binary roundtrips, and seven explicit invalid controls. Invalid segment counts 0/2/999999, newline in object name, empty GLB, truncated GLB and unknown option each return 2 with empty stdout. Each roundtrip matches its own GLB input byte-for-byte. The 32-segment fixture matches the existing 6,820-byte SHA256 `4756a61eafc9bff203749d313dace788c056c92797773be5a715f41b263a7fa4` in both builds.

## Reproduce in an isolated checkout

Use explicit compiler binaries, separate stores per compiler, offline mode and bounded workers. Do not run concurrently with other heavy native builds.

```sh
export BLOOD_JOBS=2 BLOOD_OFFLINE=1
mkdir -p .blood/qualification
b="$HOME/.blood/toolchains/v0.0.28/blood"
"$b" --db "$PWD/.blood/qualification/028-db" check .
"$b" --db "$PWD/.blood/qualification/028-db" lint .
"$b" --db "$PWD/.blood/qualification/028-db" test . --engine native --release
"$b" --db "$PWD/.blood/qualification/028-db" build . --release -o "$PWD/.blood/qualification/sanguine028"
```

For the old reference, repeat from the exact baseline in another checkout, choose `v0.0.26/blood`, `026-db` and `sanguine026`; never run an old compiler through a newer pinned manifest. In the verification run, the old binary preceded the pin change. The sample profile comprises four radius/height pairs (0,0), (1,0), (1,2), (0,2), name `Sanguine_Lathe`; segment fixtures 3, 8, 16, 32 and 64. GLB material contains r=128, g=64, b=32, a=255, metallic=0.25, roughness=0.4. Run both native executable versions under each option from `BLOODSHOT_INTEGRATION.md`, compare exit status and full output streams; compare every roundtrip directly to its exported binary. Candidate-local ignored `.blood/upgrade-evidence/` contains actual logs and fixture outputs from the run.

This qualifies only the existing offline native CPU CLI and test scope on Zorin. No GUI/GPU/render, general glTF reader, provider dispatch, live project data, publication, or production binary cutover. The prior canonical source and working artifacts remain the rollback reference.
