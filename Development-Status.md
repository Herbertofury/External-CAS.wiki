# Development status

Updated 12 November 2026. This page describes active implementation rather than
a finished release.

## Verified native components

- Recovered the richer unpublished rendering, body/skin, pose and draft work;
  preserved ignored source and divergent recovery branches separately.
- Native Windows UI and wgpu viewport run without a browser or Node runtime.
- Rust DBPF, CASP, GEOM, RIG, CLIP, LRLE, RLE2/RLES and Tray paths have been
  exercised against explicit real installed resources and retained references.
- Actual CC hair, accessories, clothing and shoes render in the native viewport.
- The earlier installed pose case produces six distinct GPU poses through
  Rust-owned decoding, hierarchy and skin palettes. Unsupported controls,
  events and IK remain retained and reported.
- Native household copies preserve original bytes, portraits, wrappers and
  unknown fields. Existing outfit-slot draft changes support undo/redo and
  independently saved revisions.
- The actual app has completed a private edit, recovery save, close and restore
  check with the same selected geometry, pose, camera and tab. Changed texture
  dependencies block stale restoration. Future session schemas are preserved.
- Actual imported appearance data and installed numeric resource priorities
  now feed native rig, outfit, TONE and morph dependency planning.
- Native BGEO, DMAP and BOND deformation components match retained source-tool
  arrays across explicit real installed resources. Combined full-Sim morphology
  and modifier tuning remain separate open gates.

## Current work

- Exact room, camera, lighting and UI parity with game CAS.
- Full imported-Sim assembly and the real physique/sculpt/modifier deformation
  and skin/material stack.
- Complete creation and editing, broader body/age/species/form coverage,
  animation fidelity and native game round trips.
- Actual populated-application performance qualification, packaging,
  clean-environment testing and release preparation.

The persistent metadata cache and scoped indexed search are integrated. Actual
source thumbnails, swatch grouping and installed GFX/font reuse are in progress.
Component throughput is not a substitute for measured UI behavior.

Private source packages, Sim files, derivatives, screenshots and local pin
manifests are excluded from the public project. Reproducible source commands
and sanitized evidence accompany qualified source checkpoints.

The first native source checkpoint is now on public main through
[PR 5](https://github.com/Herbertofury/External-CAS/pull/5), with a subsequent
Windows metadata-fixture correction in
[PR 7](https://github.com/Herbertofury/External-CAS/pull/7). Hosted Windows source
checks passed for both PR heads. These are development source checkpoints,
not a finished application or qualified installer.

Local work has additionally exercised all four native GPU color controls on
real CC, exact per-swatch metadata decoding, surgical native color saves and
close/reopen with matching packed values/target/geometry. Full color/material
and game round-trip qualification remain open in
[issue 6](https://github.com/Herbertofury/External-CAS/issues/6).
