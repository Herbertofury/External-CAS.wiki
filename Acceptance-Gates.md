# Acceptance gates

A release requires all gates below to pass on the exact packaged build.

- [ ] Native standalone CAS room, rendering, editing and posing.
- [ ] Visual and interaction comparisons establish in-game CAS fidelity.
- [ ] Actual installed UI resources, icons, typography, room and full control
  behavior qualify; necessary native ports document fidelity and measured benefit.
- [ ] Actual asset discovery, real Sim import and complete rendered appearance.
- [ ] Creation and editing preserve appearance, outfits, colors, genetics,
  forms and all unsupported state.
- [ ] Full tyjokr-based color sliders across all CAS items/swatches, including
  original EA/CC textures, actual per-swatch ranges and alpha/material behavior;
  packed native values, untouched lanes, reset/presets and save/reopen qualify.
- [ ] Fast browse, search, filters, previews and selection on representative
  large libraries, including missing and broken content.
- [ ] Correct rigs, materials, clothing and deformation during posing and
  animation; select, play, pause, seek and reset verified.
- [ ] Save, close and reopen reproduce the same full result.
- [ ] Genuine Tray-compatible authoring and editing, backups, validation,
  conflict detection and recovery verified with readback and reload.
- [ ] Separate CAS and Live synchronization qualify in disposable profiles,
  with stale/concurrent-state handling and review before applying changes.
- [ ] Select a Sim in Live → edit the same Sim in external full CAS → explicitly
  Apply back to Live without entering in-game CAS. Exact identity, revisions,
  idempotence, readback, reload and rollback qualify, preserving CC and occult/hybrid state.
- [ ] A versioned compatibility suite is rerun for installed game updates.
- [ ] Standalone editing survives game launch/selection/reconnect; explicit
  mode and household switching preserve every Sim's drafts/undo/conflicts and
  never route stale asynchronous results to a different target.
- [ ] Multiple real Sims, body types, outfits, skin tones, hair, accessories
  and creator content tested.
- [ ] Failed writes, cancellation, crashes, long sessions, missing data,
  concurrent changes and recovery exercised with originals protected.
- [ ] Actual Windows startup, input-to-visible, scrolling, loading, frame time
  and memory measured; expensive work stays off the UI thread.
- [ ] Reproducible Windows build, usable package, clean-environment launch,
  upgrade/recovery, checksums, notices and setup instructions verified.
- [ ] Full audit supports the release, merge and publication claims.

Component checks and partial workflows are recorded in [[Development Status]].
The full-product gates remain open until direct evidence proves them.
