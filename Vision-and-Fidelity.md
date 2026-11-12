# Vision and fidelity

An ordinary user should recognize the in-game CAS experience immediately and
find its appearance and behavior indistinguishable in the qualified workflows.

The external application owns the room, renderer, camera, Sim, editor, poses
and animation. The game provides synchronization and compatibility verification.

The entire installed CAS interface is the fidelity reference, including its
room, UI, icons, fonts, controls and behavior. Authorized game resources are
read locally and kept out of the source repository and application package.
Temporary vector controls and a fitted background are development scaffolding;
they do not satisfy this requirement. Engine-dependent behavior needs a native
implementation with its necessity, fidelity and measured benefit documented.

Fidelity covers:

- Actual game and installed creator assets, proportions and rigs.
- Native skin tones, physique, sculpts, facial/body modifiers, genetics and forms.
- Clothing regions, hair, accessories, transparency, material layers and colors.
- Room geometry, lights, shadows, camera framing and navigation.
- Familiar controls, icons, typography, selection, swatches, outfit categories
  and direct manipulation.
- Correct pose selection, playback, pause, seeking and reset with intact clothes.
- Preserved unsupported data and clear compatibility states.

Reference captures and interactions must be compared with the actual rendered
application. A diagnostic garment, neutral body or incomplete material stack
cannot establish the appearance of an imported Sim.

The performance ambition is substantial improvement over the game, particularly
with large libraries. Improvement ratios will be reported only with actual
application measurements, a stated workload, hardware, cache state and baseline.

Live-mode workflow: select the exact Sim in gameplay, open that same Sim in
external full CAS, edit externally, review changes and explicitly Apply back to
Live without entering in-game CAS. Identity/revisions, concurrent changes,
readback, persistence and rollback must qualify while preserving outfits, CC,
occult/hybrid forms and unsupported fields. The active Apex session remains
reserved to its owning work; tests use disposable state when available.

The scope is tracked in [milestone 1](https://github.com/Herbertofury/External-CAS/milestone/1)
and [issues 1–4](https://github.com/Herbertofury/External-CAS/issues).

Standalone, CAS Sync and Live Link/Apply are distinct user-selected modes.
Launching the game, entering/exiting CAS, changing the selected Sim or
reconnecting must never replace an independent draft or apply changes. Household
switching needs prominent exact identity/target indicators and preserved per-Sim
draft/undo/conflict state, including large families and same-name Sims.

Full color-slider support for every CAS item/swatch is required, using the
owner-supplied tyjokr November 5 update as the behavior/compatibility base.
This includes original EA textures, CC, hue/saturation/brightness/opacity,
selected-swatch ranges, persistent exact native color values and safe reset and
save/reopen. The implementation and acceptance are tracked in
[issue 6](https://github.com/Herbertofury/External-CAS/issues/6).
