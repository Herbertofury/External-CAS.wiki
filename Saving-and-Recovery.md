# Saving and recovery

Original Tray families are imported as separate, exclusive project copies.
Native bytes, wrappers, portraits and fields the editor does not understand
remain preserved.

Existing outfit-slot edits require the expected draft revision, Sim/outfit/slot
identity, old CASP ID and matching body type. The selected source and viewed
mesh/texture dependencies are revalidated before applying the change.

A verified recovery project is created before an edit appears in the editor.
Undo and redo also preserve recovery revisions. Saving a new project revision
keeps the earlier project intact and separates original source hashes from
edited-current hashes.

Session snapshots preserve the verified project/recovery location, selected
provider and observed content pins, rig, clip, tick, camera and tab. They are
append-only, use completion markers and hashes, and fall back from incomplete
newer writes. Unknown future schemas remain intact and block downgrade writes.

Windows file contents are flushed. Directory-entry and power-loss behavior
remain part of final recovery qualification.

Native game acceptance, general item eligibility, regenerated portraits and
new household creation are still open gates. A verified external draft is not
presented as an already game-qualified household.
