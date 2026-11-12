# Architecture

The native editor uses egui/eframe and wgpu. Rust owns source intake, scene
state, decoding, rendering, skinning, editing, persistence and compatibility
decisions.

The core boundaries are:

- **Assets:** streaming package indexes, full resource keys, source/provider
  identity, payload pins, compression and typed resource decoding.
- **Catalog:** persistent metadata and scoped search. Cached labels cannot
  authorize stale resource mutation; selected content is revalidated.
- **Native documents:** complete Tray wire bytes, unknown fields, portraits,
  forms and appearance, plus revision-checked draft edits.
- **Scene:** actual Sim state, game rig, outfit, skin and morph dependencies;
  explicit missing content, provider conflicts and installed-priority evidence.
- **Animation:** source rig and CLIP intake, supported components, hierarchy,
  inverse binds and GPU palettes with unsupported data retained.
- **Viewport:** depth, native coordinates, original geometry/textures and
  skinning. An original-stage D3D11On12 path shares the wgpu DX12 device/queue;
  complete native planes, input packing, pass states and presentation remain
  qualification gates. The source CAS vertex stage has specific normal/tangent
  deformation rules; generic skinning cannot substitute for those rules.
- **Source UI:** locally installed original movies, manifest placement, fonts,
  atlases and typed native host calls. A Rust Ruffle interpreter adapter is being
  integrated; unhandled calls and VM errors remain explicit.
- **Recovery:** verified project revisions and append-only, hash-checked
  editor context snapshots with torn-write fallback.

Recovered JavaScript, Python, C# and source-tool experiments remain comparison
references while their proven behavior moves into the native pipeline. They
are not runtime browser or game editors.

Game and creator content stays local. Source code must not bundle private
catalogs, asset derivatives, game binaries, Sim files or unlicensed vendor code.
Applicable upstream source licenses and notices must accompany distribution.
