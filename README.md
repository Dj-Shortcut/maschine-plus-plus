# Maschine++

[![Maschine MK3 audiovisual instrument](media/badges/mk3.svg)](#inside-the-prototype)
[![macOS 14 or newer on Apple Silicon](media/badges/mac.svg)](ROADMAP.md#priority-review)
[![Stage: working prototype](media/badges/stage.svg)](ROADMAP.md)
[![Rust tests: 155 passed, 10 ignored](media/badges/rust.svg)](CHECKS.md#rust)
[![MK3: 120 simulated display pairs verified](media/badges/panels.svg)](CHECKS.md#mk3-displays)
[![Preview CI](https://github.com/Dj-Shortcut/maschine-plus-plus/actions/workflows/preview.yml/badge.svg?branch=main&event=push)](https://github.com/Dj-Shortcut/maschine-plus-plus/actions/workflows/preview.yml)

**Make music in ChatGPT. Play it on your Maschine MK3.**

[![Maschine++ on macOS. The left MK3 display plots the stereo signal. The right draws a moving 3D figure. Watch the 32-second demo.](media/cover.jpg)](media/demo.mp4)

[Watch the demo with sound · 32 s](media/demo.mp4) · [Illustrated MK3 guide](docs/README.md) · [Scene guide](DEMO.md) · [Roadmap](ROADMAP.md) · [How to contribute](CONTRIBUTING.md) · [Nederlands](NEDERLANDS.md)

At **00:04** you hear *Glass Orbit*, an eight-second groove I made with Sound in ChatGPT. Follow that same WAV from the Maschine++ arranger to the loop controls on the MK3. [See the prompt and the controls](DEMO.md#from-chatgpt-to-the-mk3).

I started by drawing sound on an oscilloscope. Then I wanted to play the drawing. Now I can pick an opening record on a pad, hand the mix to DJ Jev, take the decks back and sing through a vocoder, all from the same controller.

**Star Maschine++ on GitHub.** Then [open an issue](https://github.com/Dj-Shortcut/maschine-plus-plus/issues/new/choose) and tell me one thing you wish you could do without reaching for the laptop. If someone already asked for it, add your own use case to that thread.

> **Preview release** · [Download the demos and offline guide](https://github.com/Dj-Shortcut/maschine-plus-plus/releases). The application source stays internal. This preview contains no installer.

## Explore the controls

[DJ Jev and manual decks](docs/DJ.md) · [Arranger and WAV export](docs/ARRANGER.md) · [Synth, Chimera, vocoder and Perform](docs/PERFORM.md)

[![Press SETTINGS to choose one of eight MK3 views. Open the illustrated guide.](media/guide/settings.png)](docs/README.md)

## Inside the prototype

| On the MK3 | What happens |
| --- | --- |
| Music from ChatGPT | Open a downloaded WAV in the arranger, play it and loop a section. Your own recordings work too. |
| Perform | One screen plots left against right. The other animates a sculpture driven by the performance. |
| Platenbak & DJ Jev | Browse covers, fill up to four pads and tap the opener. Jev chooses what comes next. |
| Decks | Work two decks by hand, change tempo and move the mix between them. |
| Synth, Chimera & vocoder | Play the synth, shape vocal sounds and use a microphone with pitch correction. |
| Arranger | Work with your own stems, then export a master or separate WAV files. |

The current build runs on Apple Silicon Macs with macOS 14 or later and a Maschine MK3. The app runs without Python, Node.js or a web server. The controller uses the Native Instruments background service. Bring your own music and samples. Some screens still say **AA-01**, the development name.

**First in line for review** are bug fixes, small quality-of-life changes, translations and concrete steps towards Windows and Linux. A good idea can also take a different direction. See [how separate forks work](CONTRIBUTING.md#separate-forks).

An independent project by **Andy Arijs** in Ninove, Belgium. Unaffiliated with Native Instruments or OpenAI.
