XE2-Mod v3.2.0 (Fujifilm X-E2 Firmware 4.11 SD Dual-Boot Mod)
=================================================================

1. SAFETY & INSTALLATION
------------------------
- ZERO flash/NAND writes: XE2-Mod runs strictly from SD RAM via ffsys.bin + ffboot.bin.
- Requires official Fujifilm X-E2 Firmware 4.11 installed on your camera.
- Copy BOTH files from this folder to the root of a FAT32 SD card:
    - ffboot.bin
    - ffsys.bin
- Power on the camera normally (or remove the files / swap SD card anytime to revert to 100% stock).

2. WHAT'S NEW IN v3.2.0 (Expanded +-4 Color, Highlight & Shadow Tone)
--------------------------------------------------------------------
- Expanded COLOR, HIGHLIGHT TONE, and SHADOW TONE from +-2 (5 steps) to +-4 (9 steps):
  * Choices in Shooting Menu, Q-Menu, and Edit/Save Custom Settings (C1..C7):
    +4, +3, +2, +1, 0, -1, -2, -3, -4
  * Uses Fuji PUA glyphs (+4/+3/-3/-4) in Shooting Menu and stock 40x48 GVFF icons in Q-Menu.
  * Runs 100% on the EXR II Hardware ISP (0 ms CPU save overhead, real-time Live View
    preview, works across all 13 Film Simulations: 7 stock + 6 custom).
- Persistence Note:
  * Levels +4.. -3 are stored directly in Fujifilm's native 3-bit settings fields and
    persist across full power off/on.
  * Level -4 uses a 1-bit RAM extension while the camera is powered on (across all menus,
    Q-Menu, C1..C7, Live View, and captures) and gracefully restores to -2 after power-off
    (instead of wrapping).

3. INHERITED FROM v3.1.0 - v3.1.2
---------------------------------
- 6 Custom Film Simulations (CLASSIC NEG, ETERNA, ACROS, ETERNA BLEACH, NOSTALGIC NEG,
  REALA ACE) running in EXR II ISP hardware (~0 ms overhead when FX OFF).
- Accurate Playback badges.
- Monochrome [GRAIN], [CC], [CFB] Shooting Menu icons.
- Interval Timer [999=INF].

