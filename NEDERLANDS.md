# Maschine++

[![Maschine MK3 audiovisual instrument](media/badges/mk3.svg)](DEMO.md)
[![macOS 14 or newer on Apple Silicon](media/badges/mac.svg)](ROADMAP.md#priority-review)
[![Stage: working prototype](media/badges/stage.svg)](ROADMAP.md)
[![Rust tests: 155 passed, 10 ignored](media/badges/rust.svg)](CHECKS.md#rust)
[![MK3: 120 simulated display pairs verified](media/badges/panels.svg)](CHECKS.md#mk3-displays)
[![Preview CI](https://github.com/Dj-Shortcut/maschine-plus-plus/actions/workflows/preview.yml/badge.svg?branch=main&event=push)](https://github.com/Dj-Shortcut/maschine-plus-plus/actions/workflows/preview.yml)

**Maak muziek in ChatGPT. Speel ze op je Maschine MK3.**

[Bekijk de demo met geluid · 32 seconden](media/demo.mp4) · [Geïllustreerde MK3-handleiding (EN)](docs/README.md) · [Roadmap](ROADMAP.md) · [Bijdragen](CONTRIBUTING.md)

Vanaf **00:04** hoor je *Glass Orbit*. Ik vroeg Sound in ChatGPT om vier maten house met glasachtige toetsen, lage toms en een warme bas. De WAV opent in Maschine++ als één stereospoor. Op de MK3 start ik met **PLAY** en herhaal ik het deel met **LUS**. [Bekijk de stappen](DEMO.md#from-chatgpt-to-the-mk3).

Ik begon met een oscilloscoop die muziek tekent. Daarna wilde ik die tekeningen zelf kunnen spelen. Op de Maschine MK3 kies ik een opener, laat ik DJ Jev mixen en neem ik de decks weer over. Ik kan er ook synth en Chimera op spelen, door een vocoder zingen en losse sporen bewerken.

**Wat zou jij willen doen zonder je laptop aan te raken?** Geef Maschine++ een ster op GitHub en vertel het me via **Issues → New issue**. Eén voorbeeld uit je eigen set is genoeg.

De demo gebruikt de echte schermweergaven van het prototype met gesimuleerde bediening, fictieve platen, eigen synthmuziek en het fragment uit ChatGPT. De zeven losse sporen komen uit een apart voorbeeldproject. AA-01 is de ontwikkelnaam die je op sommige schermen ziet.

## Wat zit er in de preview?

[Download de video’s en de offline handleiding](https://github.com/Dj-Shortcut/maschine-plus-plus/releases). De app en de broncode ervan blijven intern. De native Mac-app draait zonder Python, Node.js of webserver. Voor de MK3 gebruik je de achtergrondservice van Native Instruments.

[![Het instellingenmenu met de acht schermen van de MK3](media/guide/settings.png)](docs/README.md)

## Hoe we samenwerken

- De broncode van de app blijft voorlopig intern. In deze repo vind je de demo, de plannen en de gesprekken over nieuwe functies.
- Bugfixes, kleine verbeteringen aan het gebruiksgemak, vertalingen en concrete stappen voor Windows of Linux krijgen voorrang. Het prototype draait op macOS.
- Documentatie en vertalingen van deze pagina’s kun je rechtstreeks voorstellen via een pull request. Voor code bespreken we de aanpak eerst privé.
- Heb je een nuttige functie gemaakt die een andere richting uitgaat? Dan kunnen we per geval een aparte fork bespreken. Andy beslist over toegang en wat er in de hoofdversie komt.
- Hou opnames, samples, privésleutels en broncode uit openbare berichten.

Andy Arijs · Ninove
