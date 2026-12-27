# Spec 002: generic browser audio cables

**Created**: 2026-12-26
**Status**: Ready for review. Dan merges.
**Input**: On a live voice call (2026-12-26), Dan agreed to rename the virtual audio cables so they are not tied to Google Meet, because Sunday's podcast uses Restream in Firefox. He also wanted Grok Bot to pick up the virtual mic on a new voice call without a `PULSE_SOURCE` launch flag.

## Problem

- The cables were named `meet_to_grok` / `grok_to_meet` (and `meet_to_grok_mic` / `grok_to_meet_mic`). The same Firefox bridge is used for Restream Studio, Google Meet, and other browser calls, so the Meet-specific names are misleading.
- On nathan, Grok Bot's voice call did not open a recording stream. The default source had been a monitor (`nx_voice_out.monitor`), which Electron often will not open as a microphone. Grok Bot records from the default source when a call starts, so a new call needs the virtual mic to be the default.

## Changes

- Rename the cables everywhere in `bin/audio-bridge`, `bin/podcaster`, and `README.md`:
  - `meet_to_grok` -> `browser_to_grok`, `meet_to_grok_mic` -> `browser_to_grok_mic`
  - `grok_to_meet` -> `grok_to_browser`, `grok_to_meet_mic` -> `grok_to_browser_mic`
- `bin/podcaster`: `GROK_SINK=grok_to_browser`, `GROK_SOURCE=browser_to_grok_mic`. `cables_up`, `route_once`, the Firefox launch, and the user-facing messages use the new names.
- `bin/audio-bridge`: `browser` runs with `PULSE_SINK=browser_to_grok PULSE_SOURCE=grok_to_browser_mic`; `grok` runs with `PULSE_SINK=grok_to_browser PULSE_SOURCE=browser_to_grok_mic`.
- `podcaster up`: after the cables come up, save the current default source to `/tmp/podcaster-prev-default-source` (unless it is already `browser_to_grok_mic`, so a second `up` does not overwrite the saved value) and run `pactl set-default-source browser_to_grok_mic`.
- `podcaster down`: restore the saved default source if it still exists, then remove the cables. The restore happens before removal because unloading the current default source makes PulseAudio/PipeWire fall back to some other source. If the default source was changed to something else after `up`, it is left alone. The saved-value file is removed afterwards.
- `bin/audio-bridge down` only removes the new cable names. Legacy `meet_to_grok` / `grok_to_meet` modules, if still loaded from before this change, are not touched; unload them by hand or restart PipeWire.
- `specs/001-add-podcaster-script/spec.md` is left as the historical record and still uses the old names.

## Migration note

A machine that is already running the old cables (for example nathan during the current call) keeps the old names until those modules are removed. After this PR is merged and pulled, run `podcaster down` only after the old modules are gone, or unload the old `meet_to_grok` / `grok_to_meet` modules, then `podcaster up`. Firefox and Grok Bot must be pointed at the new device names.

## Acceptance

- `bash -n bin/podcaster bin/audio-bridge` passes.
- No `meet_to_grok` or `grok_to_meet` remains in `bin/` or `README.md`.
- On an isolated PulseAudio server: `audio-bridge up` creates `browser_to_grok`, `grok_to_browser`, and both `_mic` sources; `browser` and `grok` export the new `PULSE_SINK` / `PULSE_SOURCE`; setting the default source saves `speakers.monitor`, a second set keeps that saved value, and restoring before `down` puts `speakers.monitor` back.
