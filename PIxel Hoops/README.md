# PIXEL HOOPS DS

Fast-paced **3-on-3 pixel-art street basketball** for the **Nintendo DS** (C, devkitARM + libnds).
Dual-screen layout: the **top screen** is the court (hardware-scrolled bitmap + sprites), the
**bottom screen** is a live touch controller / scoreboard / minimap.

## Build

1. Install [devkitPro](https://devkitpro.org/wiki/Getting_Started) with the **nds-dev** group
   (`dkp-pacman -S nds-dev`) and set `DEVKITARM` / `DEVKITPRO`.
2. In this folder run `make` -> **release/PixelHoopsDS.nds**. The `release` folder contains the standalone DS-compatible ROM to copy to your flashcart or homebrew loader; the build emits a DS-only ROM header (no DSi-only features) and recalculates its header CRC.

No companion game data files are needed - all game code, venue data, sprites, courts, crowds, chip-tune audio, and the Nintendo DS menu icon are included in the `.nds` ROM. Copy `release/PixelHoopsDS.nds` to the device and launch that file. Career progress, jersey customizations, and settings are optional: when FAT storage is available, the game saves them as `/pixelhoops.sav` on the flashcart/SD card.

## Run on a handheld
* **Original DS / DS Lite:** launch the `.nds` file from a compatible Slot-1 flashcart. These systems do not launch `.nds` files directly from an SD card.
* **DSi / 3DS:** use a supported homebrew setup such as TWiLight Menu++ / nds-bootstrap; copying the file to the system SD card alone is not enough.
* FAT/DLDI access is only needed to save career progress and jerseys. The game can still run when storage is unavailable.
* On DS/DS Lite flashcards, TWiLight Menu++'s default nds-bootstrap B4DS loader has lower compatibility. Follow the [flashcard setup guide](https://wiki.ds-homebrew.com/twilightmenu/installing-flashcard) for your exact card. If you install a compatible Pico Loader, highlight this ROM, press **Y**, and set **Game Loader** to `pico`; otherwise, try the per-game `Kernel` loader if your card supports it. If other homebrew also freezes, troubleshoot the flashcard/loader before the ROM.

## Controls

| Action              | Buttons        | Touchscreen                                  |
|---------------------|----------------|----------------------------------------------|
| Move                | D-Pad          | drag on the **stick** (left)                 |
| Shoot / Dunk        | A (hold, release at the top of the jump for a PERFECT release) | **SHOOT/DUNK** button (hold / release) |
| Pass                | B              | **PASS** button                              |
| Crossover (ball)    | X              | **CROSS** + direction for dash / step-back |
| Switch player (D)   | X              | **SWITCH** button                            |
| Block / Rebound     | A (defence)    | **BLOCK / JUMP**                             |
| Steal               | B (defence)    | **STEAL**                                    |
| Turbo               | Y / L / R      | **TURBO** bar (tap to latch on/off)          |
| Pause / Music       | START / SELECT |                                              |

The DS reads only one touch point, so while you are touching a button the game keeps your last stick
direction for ~0.7 s - run, then tap SHOOT. The D-Pad + touch combo has no such limit.

**Dunks:** drive toward the rim and the SHOOT button turns into a flashing **DUNK!**
(Tomahawk / Windmill / Poster Slam - each with hit-stop, screen shake, flash and crowd roar).

Player movement now uses 20.12 sub-pixel fixed-point values, faster acceleration/sprint speeds, normalized diagonals, and five-frame buffered actions. The game still advances once per display frame.
Use **CROSS** with a direction for an explosive dash; aim away from the basket for a step-back. Shoot, pass, and crossover inputs are buffered briefly through action transitions.
Open **Settings** from the main menu or pause menu (press **X** while paused) to adjust music volume independently of sound effects and change screen brightness. **SELECT** toggles background music without muting gameplay effects. Settings persist when FAT storage is available; otherwise they last until the game is closed.

## Modes
* **Career** - 9 stages: *Neighborhood* (Corner Court, Alley Run, Riverside Park) -> *City*
  (Rooftop Rumble, Harbor Pier, Downtown Dome) -> *National* (Metro Arena, Coast Coliseum, **National Finals**).
  Opponents scale from level 0 to 5; targets go 7 -> 11 -> 15 -> 21. Progress + jersey are saved to
  `/pixelhoops.sav` when a FAT card (flashcart/SD) is present.
* **Quick Match** - any venue, any level (Rookie / Pro / All-Star / Legend), first to 7 / 11 / 15 / 21.
* **Jersey** - jersey colour, trim, pattern, number, skin, hair style/tone, shoes with a 4x live preview.

## Source map
| file | contents |
|------|----------|
| `source/gfx.h`   | canvas + 5x7 font, procedural 32x32 player sprite rig (20 animation poses), 9 themed court/backdrop renderers, animated pixel crowd, palettes |
| `source/data.h`  | venues and the career ladder / opponent crews |
| `source/game.h`  | players, ball physics, shooting model, dunks, passing, steals, blocks, AI, match flow, sprite renderer |
| `source/ui.h`    | input (buttons + touch), touch HUD, menus, career, save file |
| `source/audio.h` | softened PSG sound effects + slower looping chip-tune |
| `source/main.c`  | hardware init, state machine, VBlank flush |
| `assets/pixel-hoops-icon.bmp` | 32x32 Nintendo DS menu banner icon, embedded during ROM build |
| `tools/host_test`| stub libnds + scripted scenarios to test / screenshot the game on a PC |

## Tweaking
* AI strength: `STAGES[]` in `data.h` (level 0-5, target score). Player speed / shot odds: `matchInit()` and `launchShot()` in `game.h`.
* New venue: add a `Theme` row in `data.h` (colours drive the whole renderer) and a `Stage`.
* Extra animation: add a `Pose` row in `gfx.h` (feet, hands, lean, crouch).
