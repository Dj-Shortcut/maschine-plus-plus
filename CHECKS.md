# What the badges mean

[Back to Maschine++](README.md) · [Watch the demo](media/demo.mp4) · [Roadmap](ROADMAP.md)

The instrument is a working audiovisual prototype for Maschine MK3 on Apple Silicon Macs running macOS 14 or later. These results are a snapshot of **AA-01 Community 3.10.0, build 20**, checked on 28 December 2026. The app and its test suite stay in the internal project.

## Rust

**155 passed, 0 failed, 10 ignored.** The offline release test run covers behaviour such as synthesis, arpeggiation, vocoder controls and deck playback. The skipped tests include longer renders, fixture-dependent checks and an opt-in hardware test.

## MK3 displays

**120 generated pairs, 240 frames.** For each pair, the diagnostic encodes two 480 × 272 RGB565 images, decodes them and compares every pixel with the input. This checks how screen data travels through the codec. Physical display timing, USB reliability and live audio still need a session on the controller.

## Preview CI

The [preview workflow](.github/workflows/preview.yml) checks the files in this repository. It validates documentation links, badges, contribution forms and demo assets. The [live badge](https://github.com/Dj-Shortcut/maschine-plus-plus/actions/workflows/preview.yml) follows pushes to main. Pull requests also run the checks. The [first run](https://github.com/Dj-Shortcut/maschine-plus-plus/actions/runs/52262907262) passed. The private application tests above run separately.

![Local preview checks passed](media/badges/preview.svg)

The same checks also ran locally. A missing page, a modified video and an unexpected audio file each triggered a failure in a separate test copy.
