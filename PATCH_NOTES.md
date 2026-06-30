# MQ2XAssist Patch Notes

## FlopEQ Test Build - 2026-06-30

### Stability & Safety
* Added safe access helpers for the extended target list.
* Added slot bounds validation before writing to an XTarget slot.
* Added null checks while scanning, finding, and cleaning XTarget slots.
* Prevented direct calls to the original EQ `/xtarget` command if that command is unavailable.
* Added local player and local PC guards during pulse handling.
* Made `${XAssist}` return safely if the datatype is not initialized.
* Cleaned plugin initialization and shutdown ordering for the `XAssist` datatype.

### Command Handling
* `/xtarget id #id #slot` now reports invalid slot numbers instead of silently writing outside the valid XTarget range.
* Unknown or passthrough `/xtarget` usage now falls back through a guarded original-command wrapper.

### Build & Packaging
* Added build wiring for the current local MQ source tree.
* Verified Release x64 build.
* Deployed the test DLL to `E:\MQ Builds\test-release\release\plugins`.

