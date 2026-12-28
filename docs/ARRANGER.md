# Arranger

[Back to the guide](README.md) · [DJ Jev and manual decks](DJ.md)

The Community build starts empty. Bring your own audio, loop a passage or play over a backing track.

## Play your first loop

1. Save a WAV to **Downloads**. For a track you made in ChatGPT, download the audio there first.
2. On the MK3, press **SETTINGS**, then **5** for **Arranger**. Count the eight keys above the displays from left to right. If the screen is dimmed, select it to see what’s blocking the switch.
3. Press **FILE**. Turn the large wheel to **Downloads**, press it to enter, select the WAV and press again. Confirm if you see **PROJECT WISSELEN**. The song opens paused.
4. Start with **knob 8** low. Press **PLAY**, tap a lit pad to jump to a section, then press the wheel to repeat it. Tap another lit pad to move the loop. Press again on the wheel to release it.

![FILE at Locaties, with Downloads selected and Export on the third button](../media/guide/files.png)

![A stereo song across the two MK3 screens, with the playhead and the overview strip](../media/guide/stereo.png)

On Mac, use **⌘O** or drag the file onto the timeline. Press **Space** to play. Drag across a track to repeat a specific passage. Choose **Naar MK3** to send the project to the connected controller.

## Find your way around

On the arranger timeline, these controls are active.

| MK3 control | Action |
| --- | --- |
| **PLAY** / **STOP** | Play or pause / clear the loop and stop at zero. |
| **RESTART** / touch strip | Return to the start / seek across the song. |
| Turn the wheel | Move by a bar, or a second without tempo. Zoom in for finer steps. |
| Tilt left or right / up or down | Change section / change banks of 16 sections. |
| **1** | Open DJ Jev on an empty timeline or a single mix. With stems, cycle available projects. |
| **2** / **3** / **4** | Previous section / next section / toggle **LUS** (loop). |
| **5** / **6** | Zoom out / in. |
| **7** | Restart a single mix or reset the stem mix. |
| **8** above the screen | **TERUG** pauses the backing track and exits the timeline. |
| **PAD MODE** / **ARRANGER** | Play synth over the track / return to the timeline. Press **ARRANGER** again to exit. |

## Work with separate tracks

The three curves on the Mac for one stereo WAV show low, mid and high frequencies. They share one volume control. For independent levels, load up to 32 separate audio tracks together. Keep the leading silence on each stem so they all start at the same time.

In **FILE**, use **SELECT** to mark tracks in one folder, then press the wheel. Tilt left to go back. **FILE** closes the picker. On Mac, **⌘O** also accepts a ZIP of stems. Check **Archief → Projectinfo** to see what loaded.

![Multiple tracks on the MK3 with individual levels and a shared timeline](../media/guide/stems.png)

- **Knobs 1–7** set stem levels. Use the small arrows to change banks. **Knob 8** controls backing volume.
- Press **MUTE** or **SOLO**, then a pad from **1–7** for that bank. Tap the same mode again to return to section jumps. On a single mix, **MUTE** toggles the whole track.

## Edit sections on Mac

| Shortcut | Action |
| --- | --- |
| **←** / **→** | Seek five seconds. Hold **Shift** for a quarter second. |
| **L** / **Esc** | Toggle a section loop / clear the loop. |
| **+** / **−** / **F** | Zoom in / out / fit the whole song. |
| **M** | Add or edit a section marker at the playhead. |

Use **Wijzig → Tempo en eerste tel** to set the 4/4 grid and first beat. Playback speed stays the same. After edits, choose **MK3 → Werk project op MK3 bij**.

## Save a project or export WAVs

**Save** with **⌘S** or **SHIFT + FILE** and confirm with the wheel. The project file (`.bin`) holds the audio, tempo, first beat and sections. Controller copies go to **Music → AA-01 Community Projecten**.

**Export** with **⇧⌘E** or **FILE → 3 EXPORT** at the top level. Turn the wheel, press to choose, then press again to start. Look in **Music → AA-01 Community Exports**.

A single mix exports a 16-bit master. Multitrack projects offer a 24-bit master, separate stems or both. Export covers the full song at 44.1 kHz. Live faders, mute, solo and loops stay in the session.

In Ableton Live, place the WAVs from **Sporen** on separate tracks at zero. Turn Warp off, leave faders at 0 dB and audition the master separately.
