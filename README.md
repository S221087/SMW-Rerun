# SMW Rerun

A light remix of Super Mario World (SNES, US version) by **[Saryx22](https://github.com/Saryx22)**. The original levels and English text stay as they are; a few things are added on top.

**Compatible with original SNES hardware, the SNES Classic Mini and all current emulators.**

This repository contains only a BPS patch. It does not contain the game. You need your own copy of the original ROM.

## What's different

- **Parallax backgrounds** – level backgrounds scroll in layers.
- **Yoshi coins count** – the five Yoshi coins of a level are shown in the status bar, and collected coins are saved. On the overworld, a coin icon marks every level where you have all five.
- **Completion star** – a save file with every Yoshi coin gets an extra star on the file select screen. It appears to the right of the exit count; the star on the left is the original one for finding all 96 exits.
- **SA-1 enhanced** – the game runs on the SA-1 chip. No slowdowns.

| | | |
|---|---|---|
| ![File select: all 96 exits plus the Yoshi coin star](screenshots/file_select_star.png) | ![Level with collected Yoshi coins in the status bar](screenshots/level_hud.png) | ![Overworld: coin icon for a level with all five Yoshi coins](screenshots/overworld_coin.png) |

## How to apply

1. Get a clean, unmodified `Super Mario World (U) [!]` ROM.
   - SHA-1 without the 512-byte copier header: `6B47BB75D16514B6A476AA0C73A683A2A4C18765`
2. Download [Floating IPS (Flips)](https://github.com/Alcaro/Flips).
3. In Flips choose "Apply Patch", select `SMW Rerun.bps`, then your clean ROM.
4. Play the result.

The patch works with both headered (`.smc`) and headerless (`.sfc`) clean ROMs.

## Compatibility

**Runs on original SNES hardware, on the SNES Classic Mini and on all current emulators.**

The game uses the SA-1 chip, which the patch already includes. On a real console you need a flash cart with SA-1 support, for example an FXPAK Pro.

## Credits

- Super Mario World © Nintendo. This is an unofficial fan project.
- Built with [Lunar Magic](https://fusoya.eludevisibility.org/lm/) and the SA-1 Pack.
- Hack by [Saryx22](https://github.com/Saryx22).

Making Mario run through Dinosaur Land again takes a lot of mushrooms, countless coins and an unreasonable amount of coffee.

[☕ Give the developer a 1-UP](https://ko-fi.com/saryx22)
