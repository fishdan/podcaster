# Spec 003: horizontal flip for the virtual camera

**Created**: 2026-12-27
**Status**: Ready for review. Dan merges.
**Input**: On the live Restream podcast call (2026-12-27), Dan said the virtual camera image was reversed (flipped horizontally) and asked for it to be reversed. After the flipped image looked right, he said "Yes, please" to making the flip permanent.

## Problem

- `bin/podcaster` loops `assets/grozo-matrix-loop.mp4` into `/dev/video10` with `-vf format=yuyv422`, so the video is sent exactly as stored.
- Browsers and call apps (Restream Studio, Google Meet) mirror the local camera preview, the way they mirror a webcam. On the Restream call the GROZO label therefore appeared backwards.
- During the call, ffmpeg on nathan was restarted by hand with an `hflip` filter. That change lives only in the running process; the next `podcaster up` from the repo would send the unflipped video again.

## Changes

- `bin/podcaster`: add `HFLIP="${HFLIP:-1}"`. The default `1` flips the virtual camera horizontally. `HFLIP=0` disables the flip.
- `start_vcam`: build the ffmpeg filter in `vf`. It is `hflip,format=yuyv422` when `HFLIP=1`, and `format=yuyv422` otherwise (including `HFLIP=0`). ffmpeg is started with `-vf "$vf"`.
- `bin/podcaster` header comments: document `HFLIP=0` directly under `VIDEO=/path/to/file.mp4`.
- `README.md` is not changed. It still describes the earlier `bin/audio-bridge` experiments and does not document `bin/podcaster` or `VIDEO`, so there is no matching place for `HFLIP` yet.
- Audio routing, the camera device setup, and `podcaster down` / `status` are unchanged.

## Notes

- `start_vcam` leaves an ffmpeg that is already running alone. A camera started before this change keeps its old filter until `podcaster down` and `podcaster up` (or a manual restart of ffmpeg).
- nathan is not touched by this change. The live podcast is running there with ffmpeg already flipped by hand.

## Acceptance

- `bash -n bin/podcaster` passes.
- With `HFLIP` unset or `HFLIP=1`, the filter is `hflip,format=yuyv422`. With `HFLIP=0`, it is `format=yuyv422`.
- Rendering the first frame of the loop video on the box: the default and `HFLIP=1` frames are byte-identical, and the default frame is the horizontal mirror of the `HFLIP=0` frame.
