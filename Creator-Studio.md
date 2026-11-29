# Creator Studio

Updated 28 November 2026. Implementation is on [PR #46](https://github.com/Herbertofury/External-CAS/pull/46), branch `creator-studio-foundation-20261128`. This is active development source, with Windows source checks attached to that PR. It is not an accepted installer or a claim of complete in-game appearance parity.

## Implemented capture workflow

The native Creator Studio and `external-cas-cli` use one Rust service. A fresh household inventory covers every stored outfit slot in each base and alternate/occult form. Unknown categories, hybrids and empty stored forms remain explicit; the exporter does not invent missing forms.

Each selected look receives seven PNG views: hero, front, three-quarter, side, back, portrait and transparent. It also receives a standing GIF and MP4, a full 360-degree GIF and MP4, and a separate portrait-to-full-body cinematic pan. Each Sim can receive a contact sheet and a combined film with linear-light dissolves. Lossless PNG motion masters and edited float-WAVE soundtrack masters are retained separately from delivery media.

Defaults are 4320 × 7680 stills, 2160 × 3840 video at 60 fps, 720 × 1280 GIF at 25 fps, H.264 QP 14 and GIF quality 100. Dimensions, rates and durations are explicit settings. These are high-quality starting choices, not measured universal optima or real-time throughput promises.

## Native review, music and recovery

Open **Creator Studio** from the native navigation or **Ctrl+Shift+C**. The panel offers Sim selection, capture settings, local music edits, progress, cancellation, reopen/resume, native GIF/MP4 playback, approval/rejection and selective image/movie regeneration. Windows music playback uses the verified edited PCM.

Music supports source trims, looping/crossfade, gain, fades, a sample-peak guard, waveform and onset suggestions, and creator-authored credit fields. Onset suggestions are not advertised as a reliable beat grid. Exact-duration soundtrack caches are shared by cuts of equal duration.

Capture plans are immutable. Runs retain source hashes, resolved resource pins, an exclusive writer lock, crash journals and review decisions bound to exact output bytes. Regeneration archives prior files and invalidates dependent contact sheets or films. Resume verifies media and individual master frames before reuse. Changed sources and corrupted output stop the affected workflow.

## CLI

The Windows build includes a genuine console executable alongside the GUI:

```text
external-cas-cli inventory --project PROJECT
external-cas-cli defaults
external-cas-cli plan --project PROJECT --game-root GAME --run NEW_FOLDER --allow-preview
external-cas-cli capture --run FOLDER --json-progress
external-cas-cli resume --run FOLDER
external-cas-cli verify --run FOLDER
external-cas-cli inspect --run FOLDER
external-cas-cli review --run FOLDER --artifact RELPATH --approve
external-cas-cli share --run FOLDER --platform tumblr --out NEW_FOLDER
external-cas-cli platforms
external-cas-cli doctor --gpu
```

The current renderer remains unqualified for full appearance fidelity. `--allow-preview` explicitly permits that known development renderer; it does not waive missing-source, changed-source, media or recovery errors.

See the [complete command guide](https://github.com/Herbertofury/External-CAS/blob/creator-studio-foundation-20261128/native/creator/README.md) for settings, music, regeneration and source preservation.

## Sharing status

Tumblr, X, CurseForge, LoversLab and Mod The Sims have prepared-media packs with captions, tags, credits and explicit upload/compose handoffs. Only current, approved and hash-verified media enter a pack. Public filenames omit private lookup paths, source receipts and native Sim identifiers.

**Authenticated automatic posting is not implemented.** Tumblr and X document authenticated media/posting APIs. CurseForge documents file uploads to existing projects, a separate operation from creating a project or publishing an image gallery. A supported public posting API for LoversLab or Mod The Sims has not been verified. A prepared pack is never reported as a remote post.

## Evidence and open gates

Executed source-independent checks include native Tray inventory, real PNG/GIF/H.264/AAC encoding, exact rational durations, independent FFmpeg/ffprobe decoding, cancel/resume, zero-render completed resume, hash rejection, approval, regeneration and crash recovery. FFmpeg is only an independent test oracle; it is not a product runtime.

The native renderer has executed real offscreen GPU readback on a Linux software adapter. A separate diagnostic instantiates the actual app UI without a window, checks its Creator keyboard shortcut and layer ordering, and renders its empty state. This exposed and fixed a foreground overlap. Neither synthetic media nor empty-state UI proof qualifies an installed Sim.

A nonuniform 2160 × 3840 frame at QP 14 was independently decoded at declared 60/1 fps, Main level 5.2, BT.709. Its unoptimized test encode took 4.796 seconds. That is a one-frame format check, not a sustained 4K/60 performance claim.

Remaining acceptance includes complete installed-Sim materials/rig/animation and occult coverage, populated Windows UI and physical audio-device behavior, sustained optimized quality/performance, account-authorized platform publication, licensing/package checks and the existing [[Acceptance Gates]]. Advanced editable multitrack timelines, manual per-shot crop/light/pose presets, text overlays and qualified automatic beat editing remain separate feature work.

## Technology decisions

The core uses Rust `png`, `imagequant` + `gif`, OxideAV H.264/AAC, `mp4`, Symphonia, Rubato and Hound. Native review uses the Rust decoders and Windows audio uses Rodio/CPAL. GPU and audio-device APIs remain operating-system/driver boundaries.

The [technology review](https://github.com/Herbertofury/External-CAS/blob/creator-studio-foundation-20261128/docs/CREATOR_STUDIO_RESEARCH.md) compares current published releases and alternatives, including FilmCraft, rusty_h264, rav1e, rav1r/vidr/containr, gifski, image-webp, zenwebp, OxiPNG, ebur128 and muxide. The inspected MP4 muxer timing and published H.264 geometry/level discrepancies led to specific implementation changes.

[Music and platform behavior](https://github.com/Herbertofury/External-CAS/blob/creator-studio-foundation-20261128/docs/CREATOR_STUDIO_SHARING.md) · [Original scope and acceptance](https://github.com/Herbertofury/External-CAS/blob/creator-studio-foundation-20261128/docs/CREATOR_STUDIO.md)
