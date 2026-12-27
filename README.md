# podcaster

Goal: let Grok Bot take part in a Google Meet by voice, by piping audio between
Grok Bot and a browser. OBS is there to record or stream the call.

## Status (2026-12-25)

Done:
- OBS Studio 32.1.0 installed (Ubuntu repo), plus `pulseaudio-utils`.
- Grok Bot 1.15.1 installed from the .deb at https://grok.com/bot/get. It added
  its own apt repo (`/etc/apt/sources.list.d/grok-bot.sources`).
- `bin/audio-bridge` written and tested with tones in both directions.

Not done yet:
- Signing in to Grok Bot and Google Meet.
- Any test with a real Grok voice call or a live Meet.
- Any OBS setup.

## Next steps

Run these in a terminal on the machine's own desktop, not over SSH.

1. Start Grok Bot and sign in:

       ~/dev/podcaster/bin/audio-bridge grok

2. Try the simple route first: give Grok Bot a Meet link and ask it to join.
   Its code mentions Google Meet, Zoom and Teams, and the product page says it
   works in meetings. If that works, the audio bridge may not be needed.
3. Otherwise use the bridge. Close Firefox if it is open, then run:

       ~/dev/podcaster/bin/audio-bridge browser firefox https://meet.google.com

4. In Meet, choose `grok_to_browser_mic` as the microphone.
5. Start a voice call in Grok Bot. If it offers a microphone choice, pick
   `browser_to_grok_mic`.
6. Join the meeting yourself from another device. This browser is Grok's seat,
   and its audio does not reach this machine's speakers.
7. Tell the other people in the call that an AI is listening.

Fallback if neither route works: a small program using the Grok voice API over
the same cables. Needs an xAI API key (none is set up).
Docs: https://docs.x.ai/developers/model-capabilities/audio/speech-to-speech

## Open questions

- Does the account's plan include Grok Bot voice calls? The app contains
  voice-call code, but it has not been tried.
- Does Grok Bot accept a Meet link directly?

## Audio bridge

    browser speaker -> browser_to_grok -> browser_to_grok_mic -> Grok microphone
    Grok speaker    -> grok_to_browser -> grok_to_browser_mic -> browser microphone

- `bin/audio-bridge up | down | status` manages the cables. The `browser` and
  `grok` commands create them if missing. They disappear on reboot.
- To record in OBS, capture `browser_to_grok.monitor` and `grok_to_browser.monitor`.
- One early test had sound on Grok's mic when it should have been silent. It did
  not recur in five more runs, so it was probably leftover audio from the test
  before. If Grok seems to hear itself, look here first.
