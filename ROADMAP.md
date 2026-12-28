# Roadmap

[Watch the preview](media/demo.mp4) · [Propose a change](CONTRIBUTING.md)

A performance should keep going when you switch screens. That is the first question I ask about any change. This is a working list, with no release dates attached.

## Priority review

Small, tested changes in these areas can go straight to a merge decision. Windows and Linux can advance one working piece at a time.

| Area | A useful first contribution | What would convince me |
| --- | --- | --- |
| Bug fixes | Reproduce an unexpected stop, missed pad or lost selection. | Repeat the same steps before and after the fix. Check that the other deck keeps playing. |
| Quality of life | Make the focused deck easier to spot, or restore the last crate and scroll position. | Show the button sequence before and after. Keep existing shortcuts usable. |
| Translations | Improve one label, help review Dutch or propose a new language. | Give the exact screen, original and suggested wording. Check the fit on a 480 × 272 display. |
| Windows | Find the MK3 and read a pad press and release on a specific Windows setup. | Document the hardware, driver setup and repeatable test. Then look at displays and audio routing. |
| Linux | Test controller discovery and pad input on one named distribution. | Document the distribution, access requirements and reconnect behaviour. Then check display output and audio. |

**Platform status** · The prototype runs on macOS. Both ports are open for contributors. Neither has a release build here.

## Questions for musicians

- **From ChatGPT to the MK3** · You’ve just generated a track. Would you keep the whole take, loop four bars or put different versions on the pads? Which gesture would you want first?
- **DJ Jev** · When an incoming track has a pickup before beat one, how would you want to preview and correct the entry?
- **Live voice** · What would you like to change with one hand while the other holds a microphone?
- **Arranger** · Which edit still makes you reach for the mouse?

Bring one real situation to **Issues → New issue**. Describe the musical result and the gesture you would use.

## Possible research with Lean

A first candidate is the rule for an ordinary Stop press in manual two-deck mode. If deck A has focus and deck B is playing, stopping A should leave B playing. The same should hold with A and B reversed. A deliberate global stop is a separate command.

If this turns out to be a useful case, we could model the state change in Lean and test the same examples against the implementation. A proof about that model would still leave audio continuity and physical button handling to live tests. This is an idea for a future experiment. Contributors can use ordinary tests.
