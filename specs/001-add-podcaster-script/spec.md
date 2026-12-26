# Spec 001: Add the podcaster script and Matrix loop video

**Feature Branch**: `001-add-podcaster-script`
**Created**: 2026-12-26
**Status**: Ready for review. Dan merges.
**Input**: Dan asked (2026-12-26) to push everything not yet pushed from della for podcaster, open a PR, and share the link.

## Problem

`bin/podcaster` and `assets/grozo-matrix-loop.mp4` were written on della on 2026-12-26 and copied to nathan (`/projects/fishdan/podcaster`), but they were never committed. Both checkouts show them as untracked. If either machine is lost, the work is lost.

## What this adds

- `bin/podcaster` (executable bash): one command to set up Grozo joining a Restream / Meet podcast.
  - `podcaster up [url]` (alias `start`): brings up the `meet_to_grok` / `grok_to_meet` virtual audio cables via `bin/audio-bridge`, makes sure the v4l2loopback virtual camera exists at `/dev/video10` ("Grozo Virtual Camera"), loops `assets/grozo-matrix-loop.mp4` into it with ffmpeg, starts a watcher that keeps Grok Bot's voice-call audio on the cables, and optionally launches Firefox on the audio bridge at `[url]`.
  - `podcaster down` (alias `stop`): stops ffmpeg and the watcher and removes the cables.
  - `podcaster status`: shows what is running.
  - Env `VIDEO=/path/to/file.mp4` overrides the loop video.
- `assets/grozo-matrix-loop.mp4`: the default virtual-camera video. 1280x720, 30 fps, 300 frames (10 s), H.264, seamless loop, about 4.2 MB.

## Not included

- `render_matrix.py`, the generator for the Matrix loop, is left out. It hardcodes this bot's box paths (`/workspace/...`) and box-only fonts (`/usr/share/fonts/truetype/sand-box/...`), so committing it as-is would not make the asset cleanly reproducible. It can be added later once its paths are made relative.

## Acceptance

- `bin/podcaster` is committed with the executable bit and passes `bash -n`.
- `assets/grozo-matrix-loop.mp4` is committed byte-identical to the copies on della and nathan (md5 `60b95fec23a3e9eda8cfc3668cada670`).
- No `.gitignore` exists in the repo, so the `.mp4` is not ignored.
