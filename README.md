# XE2-Mod v3.2.0 — Fujifilm X-E2 (Firmware 4.11) SD Dual-Boot Mod

A firmware mod for the **Fujifilm X-E2** (official firmware 4.11) that runs entirely from RAM via an SD card
(`ffboot.bin` + `ffsys.bin`). It is based on the [Fujimod](https://fujimod.com/docs/manual/) project.
The focus is **film simulation emulation** that is accurate, complete and stable, running on the camera's EXR II ISP hardware.

## Safety & installation
- **No flash/NAND writes**: the mod runs from RAM only. Remove the SD card or delete the two files to return to 100% stock.
- Requires the official **X-E2 firmware 4.11** to be installed.
- Copy both `ffboot.bin` and `ffsys.bin` from [releases/v3.2.0](releases/v3.2.0) to the root of a FAT32 SD card, then power on.
- Only the **English** UI language is supported.

> [!WARNING]
> This is an unofficial mod; use at your own risk. It has not yet been fully verified on a real camera (see the future work list).

## Screenshots (emulator / host tests)

| FUJIMOD FILM row in the Shooting Menu | GRAIN / COLOR CHROME / CHROME FX BLUE rows |
|---|---|
| ![Film row](docs/images/menu-film-row.png) | ![FX rows](docs/images/menu-fx-rows.png) |

| Film picker (CLASSIC NEG, ETERNA, ETERNA BLEACH, NOSTALGIC NEG, REALA ACE icons) | Host test sheet (stock, FX off, grain, Color Chrome, CLASSIC NEG) |
|---|---|
| ![Film picker](docs/images/film-picker.png) | ![FX preview sheet](docs/images/fx-preview-sheet.png) |

> Screenshots come from the emulator and host test harness, not from a physical camera.

## Current features (v3.2.0)

### Film Simulation (13 rows = 7 stock + 6 custom)
- 6 new films: **CLASSIC NEG, ETERNA, ACROS, ETERNA BLEACH, NOSTALGIC NEG, REALA ACE**.
- Run on the **EXR II Hardware ISP**: WYSIWYG Live View, ~0 ms CPU overhead when saving, and the JPEG uses the same pipeline.
- Stock films (PROVIA/VELVIA/ASTIA…) are not processed further and match the original firmware.
- The selected film persists in MENU, Q-menu, C1–C7 and FILM SIMULATION BKT; 36×36 icons and Playback badges.

### Effects (CPU pass, default OFF)
- **GRAIN EFFECT** (strength × size), **COLOR CHROME EFFECT** and **COLOR CHROME FX BLUE** (OFF/WEAK/STRONG), each with its own menu row and icon (`[GRAIN]`, `[CC]`, `[CFB]`).
- Optimized: faster save path (bit-exact with the previous version).

### Extended COLOR / HIGHLIGHT TONE / SHADOW TONE (new in v3.2.0)
- Range extended from ±2 (5 steps) to **±4 (9 steps)** in the Shooting Menu, Q-menu and Edit/Save Custom Settings (C1–C7), for all 13 films, processed by the hardware ISP.
- Levels +4…−3 are stored in the native 3-bit fields and survive power cycles; level **−4** uses a 1-bit RAM extension and falls back to −2 after power-off.

### Other
- **Interval Timer** up to 999 (= INF).
- The mod payload performs no NVRAM/flash writes.

### Verification
Automated host tests, emulator menu screenshots, 4896×3264 JPEG captures at 0/+4/−4, and bit-exact comparison of FX modes.

## Possible future improvements

**Stability / validation**
- Real-camera tests: Q-menu with 13 films, Playback UI, C1–C7, and save-time measurement (DWT: stock / color / ACROS).
- Repeated open/close menu test (≥ 20 times); automated C1–C7 and long-run tests.
- Confirm level −4 behavior and persistence across power cycles on hardware.

**Film color accuracy**
- Build a ColorChecker + real-scene reference set for all 13 films, measure ΔE, and tune each profile.
- Two-axis MONOCHROMATIC COLOR (warm-cool, magenta-green −9…+9) for ACROS/MONO.
- Extended TONE CURVE; optional CLARITY (default OFF).
- Descriptions for the new films; unify the film list into a single source in the firmware.

**Recipes**
- D1: 8 built-in recipes + a RECIPE menu row.
- D2: read `/FUJIMOD/RECIPE.JSN` from the SD card (read-only, versioned + checksummed).
- D3: a screen to browse/select multiple recipes.

**Film effects (after color is solid)**
- Halation, light leaks, borders, negative — each OFF by default.

**Optimization**
- Compress/merge icon data (~49% of payload), grow payload 32→128 KiB, lazy-build menu tables, boot-time self-test.
- Speed up the full-FX path (Grain + CC + CFB); consider the second core after real-hardware measurement.
- Measure and improve boot time.

**Out of scope / deferred**: Aspect ratio/Surround/Desqueeze, Date stamp, Hide features, Software ND, touch screen…

## Repository layout
- `releases/v3.2.0/` — SD card files to install (`ffboot.bin`, `ffsys.bin`, README).
- `docs/images/` — screenshots.

## License
Released under the **GNU GPL v2** (see [LICENSE](LICENSE)), consistent with the upstream Fujimod project.
Fujifilm firmware is copyrighted by Fujifilm; "Fujifilm" and "X-E2" are trademarks of their owners. This project is not affiliated with Fujifilm.
