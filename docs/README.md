# Maschine++ on the MK3

[DJ Jev and decks](DJ.md) · [Arranger and export](ARRANGER.md) · [Synth, voice and Perform](PERFORM.md)

**Start with SETTINGS.** The eight buttons above the screens open eight different views. Count from the far left across both displays. Turn the wheel to read the tips, press it to open the highlighted view, or press **SETTINGS** again to go back.

![MK3 settings with DJ Jev highlighted and the green dot on the active arranger](../media/guide/settings.png)

The green dot marks the active view. The highlighted tile shows what you are about to open. Turning the wheel to Vocoder leaves the mic off until you open it. A dimmed tile explains what needs to finish first.

| Button | View | First thing to try |
| --- | --- | --- |
| 1 | [DJ Jev](DJ.md#pick-an-opener) | Fill the four bottom pads and tap one to choose your opener. |
| 2 | [Decks](DJ.md#mix-by-hand) | Select A or B with the group buttons. Turn knob 4 to blend. |
| 3 | [Platenbak](DJ.md#find-your-records) | Turn the wheel to browse your record sleeves. |
| 4 | [Bestand](ARRANGER.md#play-your-first-loop) | Open your files. From the arranger, you can also save or export. |
| 5 | [Arranger](ARRANGER.md) | Open a WAV and loop a section with button 4. |
| 6 | [Synth](PERFORM.md#play-your-first-shape) | Hold a pad, then use BROWSER to explore sounds. |
| 7 | [Vocoder](PERFORM.md#sing-hands-free) | Sing into MIC IN and press VOLG to follow your pitch. |
| 8 | [Perform](PERFORM.md#perform-with-your-own-tracks) | Use groups A–D to change the figure. |

## Connect the controller

This guide describes the internal Community prototype. **AA-01** is the name you will still see on some screens. The preview download contains the guide and demos only.

1. Connect the MK3 by USB to an Apple Silicon Mac running macOS 14 or later. Leave the Native Instruments background service running. Close Maschine, Controller Editor and any other Studio session using the controller.
2. In the Mac app, choose **MK3 → Verbind met MK3**. Start with knob 8 low. For the vocoder or a performance with your own tracks, use the MK3 audio device at **48 kHz**.
3. Press **SETTINGS** and try **6** for Synth. You can play immediately without importing a song. For Jev, first choose a music folder on the Mac.

The app runs natively. You do not need Python, Node.js or a web server to play. Building it internally uses Rust, third-party libraries and the Apple command line tools.

## Read the hardware

**Buttons** sit above the displays and follow the labels along their top edge. **Knobs** sit below and adjust the values above them. In this guide, **wheel** means the large push encoder. Pad **1** is bottom left. The numbers run left to right, then up one row.

| What you see | Meaning |
| --- | --- |
| Laad · Bewaar · Sluit | Load · Save · Close |
| Vorige · Volgende · Terug | Previous · Next · Back |
| Lus · Delen · Sporen | Loop · Sections · Tracks |
| Knop · Wiel · Toets | Knob · Wheel · Button |
| Aan · Uit · Volg | On · Off · Follow |
| Laag · Midden · Hoog | Low · Mid · High |

## If something seems stuck

- **One deck should keep playing.** In manual mode use **GROUP A** or **GROUP B**, check the highlight and press **STOP**. In automatic Jev mode STOP ends the set.
- **No sound from a loaded song.** A fresh import opens paused. Check PLAY, mute, knob 8 and the output device before increasing the speaker level.
- **No export option.** In DJ mode FILE loads music. Return to the arranger, open FILE and go back to **Locaties** for **EXPORT**.
- **The view stays dim.** Finish recording with REC, wait for loading to finish or pause playback as indicated on screen.

Illustrations use the prototype’s screen renderers with simulated controls and example projects. The interface is in Dutch.
