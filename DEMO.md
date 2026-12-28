# Inside the 32-second demo

[Play or download the video](media/demo.mp4) · [Illustrated MK3 guide](docs/README.md) · [Back to Maschine++](README.md)

## From ChatGPT to the MK3

At **00:04**, listen for the glassy notes answering the low toms. Here’s the short version of the prompt behind *Glass Orbit*.

> Make four bars of melodic house in D minor at 120 BPM. Let a glass pluck answer low, pitched toms over a warm bassline. Leave half a beat of space at the end.

1. **ChatGPT** · I generated the music with Sound and saved the stereo WAV.
2. **Maschine++** · In the arranger, press **FILE**, turn the wheel to Downloads and press it to open the folder. Select the WAV and press the wheel again. On Mac, use **⌘O**.
3. **MK3** · The file opens paused. Press **PLAY**, then the fourth button above the left screen, **LUS**, to loop the current section. On Mac, use **Space** and **L**.

The three traces in the Mac window show low, mid and high frequencies of the same recording. The arranger can also mix individual instruments if you supply separate stems. DJ Jev chooses records for a set. Music generation happens in ChatGPT.

## Scene guide

| Time | Picture | What to notice |
| --- | --- | --- |
| 00–04 s | The two MK3 displays | The left trace plots the stereo signal. The right draws a 3D form. |
| 04–08 s | The prompt | The cursor follows the audio from Sound. |
| 08–10 s | Glass Orbit.wav | The Mac arranger shows the same file as one track. |
| 10–12 s | The MK3 displays | The highlighted **LUS** button shows the loop is on. |
| 12–14 s | Four covers | Each record has its own pad. You choose the first one. |
| 14–20 s | DJ Jev | The playhead holds still while the incoming waveform moves into place. The coloured strip shows the handoff. |
| 20–24 s | Manual decks | The focus changes between the two controller screens. |
| 24–28 s | A separate project | Seven example tracks share a timeline. Each can be exported as a WAV. |
| 28–32 s | The displays return | What would you change on your own MK3? |

## Behind the scenes

The prototype’s importer read the WAV and its Mac and MK3 renderers drew the screens offline. The controls are simulated. The records are fictional. The DJ sequence illustrates the interface, so judging transition timing still takes a live mix.

Outside the eight seconds of *Glass Orbit*, the soundtrack uses the project’s Rust oscillator bank with a separate sequence, filtering, delay and reverb. There are no personal recordings or commercial tracks in the clip.

The interface is in Dutch. *Kies je opener* means “Choose your opening record”, *Laad* means “Load”, and *Lus* means “Loop”.
