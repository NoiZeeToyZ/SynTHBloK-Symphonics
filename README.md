# SYMPHONICS

A free VCV Rack 2 module by **NoiZee ToyZ**, part of **[SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK)**.

> **To use it, install SynTHBloK.** This repo shows the module's code, pictures and history. The module itself ships
> in SynTHBloK 2.4.3, the one free plugin with all 31 NoiZee ToyZ modules, so it never shows up twice in your rack.
> In VCV Rack: **Library**, search **SynTHBloK**, **Add**. Or download it from the [SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases).

<img src="images/Symphonics.png" height="380" alt="SYMPHONICS in VCV Rack">

Four string voices (contrabass, cello, viola and violin) that play your chords, each with its own line. It makes no sound by itself: it sends notes to a synth.

## First patch

It pairs well with [POLY](https://github.com/NoiZeeToyZ/SynTHBloK/blob/master/docs/modules/Poly.md).

1. Patch a 1/16 clock into **CLOCK**.
2. Patch **PITCH** to POLY's **VOCT**, **GATE** to its **GATE**, and **EXPR** to its **VCA** input.
3. Patch a chord's root note into **ROOT** (1 volt per octave) and set the kind of chord at **CHORD**.

It needs the clock to play. With nothing in CHORD, the chord is minor. With nothing in ROOT, it holds its own D minor chord. A song module such as COMPOSER can move it through four chords.

## Controls

| Control | What it does |
|---|---|
| **ADAGIO** | Long notes that swell slowly |
| **SPICCATO** | Short, driving notes over a held bass |
| **STABS** | Hard hits |
| **SPREAD** | How high the violin sits |
| **MOTION** | How far the middle voices move from chord to chord |
| **CHAOS** | More unusual bass notes and bigger jumps |

The screen shows the chord, the note each voice plays, and a score that lights up as they play.

## Jacks

| Jack | What it does |
|---|---|
| **CLOCK** | 1/16 notes |
| **RESET** | Back to the start of the bar |
| **STYLE** | 0 to 10 V: adagio, spiccato, stabs |
| **ROOT** | The chord's root note, 1 volt per octave |
| **CHORD** | 0 to 10 V in eight steps: minor, major, m7, 7, maj7, sus2, sus4, power |
| **PITCH** | Four channels, in this order: contrabass, cello, viola, violin |
| **GATE** | Four channels, one per voice |
| **EXPR** | Four channels, 0 to 10 V: how hard each voice is bowed |
| **BASS**, **CELLO**, **VIOLA**, **VIOLIN** | Each voice's notes by itself, 1 volt per octave |
| **B.GATE**, **C.GATE**, **VA.GATE**, **V.GATE** | Each voice's gate |
| **B.EXPR**, **C.EXPR**, **VA.EXPR**, **V.EXPR** | How hard each voice is bowed, 0 to 10 V |

Use **PITCH**, **GATE** and **EXPR** to play all four on one polyphonic synth, or the rows below to give each voice its own synth.

## In this repo

Module: **SYMPHONICS**. Code as in SynTHBloK 2.4.3:

- [`src/BoldFont.hpp`](src/BoldFont.hpp)
- [`src/FxEditScreen.hpp`](src/FxEditScreen.hpp)
- [`src/FxTypes.hpp`](src/FxTypes.hpp)
- [`src/JackLed.hpp`](src/JackLed.hpp)
- [`src/JackRings.hpp`](src/JackRings.hpp)
- [`src/Matrix8_ui.hpp`](src/Matrix8_ui.hpp)
- [`src/NztGrayKnob.hpp`](src/NztGrayKnob.hpp)
- [`src/NztLook.hpp`](src/NztLook.hpp)
- [`src/NztSoftKey.hpp`](src/NztSoftKey.hpp)
- [`src/NztTitleFont.hpp`](src/NztTitleFont.hpp)
- [`src/NztWordKey.hpp`](src/NztWordKey.hpp)
- [`src/OledUi.hpp`](src/OledUi.hpp)
- [`src/PolishTheme.hpp`](src/PolishTheme.hpp)
- [`src/SharedSlot.hpp`](src/SharedSlot.hpp)
- [`src/SongLink.hpp`](src/SongLink.hpp)
- [`src/Symphonics_dsp.hpp`](src/Symphonics_dsp.hpp)
- [`src/SynTHBloKSymphonics.cpp`](src/SynTHBloKSymphonics.cpp)
- [`src/UserHold.hpp`](src/UserHold.hpp)
- [`src/plugin.hpp`](src/plugin.hpp)

To build it, build the whole plugin: [NoiZeeToyZ/SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK) (`make`, `make dist`, `make install`).

## History

- [This repo's history](https://github.com/NoiZeeToyZ/SynTHBloK-Symphonics/commits): updates from SynTHBloK
- [Every change to `src/SynTHBloKSymphonics.cpp` in SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK/commits/master/src/SynTHBloKSymphonics.cpp)
- [All SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases)

## Licence

GPL-3.0-or-later (see `LICENSE.txt`). The SynTHBloK and NoiZee ToyZ names and logos are not covered by the licence.

[NoiZee ToyZ on GitHub](https://github.com/NoiZeeToyZ) · [noizeetoyz.liquidnick.com](https://noizeetoyz.liquidnick.com)
