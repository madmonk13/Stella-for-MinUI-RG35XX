# Atari 2600 for MinUI (RG35xx family)

An Atari 2600 emulator pak for [MinUI](https://github.com/shauninman/MinUI), using the [Stella 2014](https://github.com/libretro/stella2014-libretro) libretro core. MinUI has never shipped a 2600 pak — this fills the gap.

## Supported devices

| Device | MinUI platform | Core build |
| -- | -- | -- |
| Anbernic RG35xx (original, 2022/2024 Actionsemi) | `rg35xx` | ARMv7 Cortex-A9 + NEON, hard-float |
| Anbernic RG35xx Plus / H / SP / 2024, RG CubeXX | `rg35xxplus` | aarch64 Cortex-A53 |

Both cores are included in the release zip. A single SD card containing both `Emus` folders works across devices — MinUI picks the right one automatically.

## Install

1. Download and unzip the release.
2. Copy the `Emus` folder to the root of your MinUI SD card (the TF2 card on two-card setups). It merges with any existing `Emus` folder.
3. Copy `Roms/Atari 2600 (A2600)` into your card's `Roms` folder and add your ROMs (`.a26` or `.bin`, zipped is fine — one game per zip).
4. Reinsert the card. The Atari 2600 category appears once at least one ROM is present.

No BIOS required.

## Controls

| RG35xx | Atari 2600 |
| -- | -- |
| D-pad | Joystick |
| A | Fire |
| SELECT | Game Select switch |
| START | Game Reset switch |

Games are started with the console's Reset switch — if a game sits at its title screen, press START.

Controls can be remapped in-game via MENU → Controls.

## Build notes

The cores were cross-compiled from unmodified [libretro/stella2014](https://github.com/libretro/stella2014-libretro) source using Zig's bundled clang (`zig cc`), targeting the same glibc era as MinUI's official Buildroot 2017.11 toolchains:

- `rg35xx`: `arm-linux-gnueabihf`, max required glibc symbol 2.16
- `rg35xxplus`: `aarch64-linux-gnu`, max required glibc symbol 2.17

The C++ runtime is statically linked, so the cores have no libstdc++ dependency on the device. To reproduce:

```sh
git clone https://github.com/libretro/stella2014-libretro.git
cd stella2014-libretro

# RG35xx original (32-bit)
make platform=unix \
  CC="zig cc  -target arm-linux-gnueabihf.2.26 -mcpu=cortex_a9+neon" \
  CXX="zig c++ -target arm-linux-gnueabihf.2.26 -mcpu=cortex_a9+neon"

# RG35xx Plus/H/SP (64-bit)
make platform=unix \
  CC="zig cc  -target aarch64-linux-gnu.2.26 -mcpu=cortex_a53" \
  CXX="zig c++ -target aarch64-linux-gnu.2.26 -mcpu=cortex_a53"
```

One gotcha worth knowing if you make your own paks: in minarch's `default.cfg`, the right-hand side of a `bind` sets both the physical button *and* the retropad id sent to the core — the left-hand label is display-only. Stella 2014 reads Fire on retropad B, so mapping it to the physical A button requires the colon syntax: `bind Fire = A:B`.

## Credits

- [Stella](https://stella-emu.github.io/) by Bradford W. Mott, Stephen Anthony, and the Stella team
- [stella2014-libretro](https://github.com/libretro/stella2014-libretro) by the libretro team
- [MinUI](https://github.com/shauninman/MinUI) by Shaun Inman

No ROMs or copyrighted BIOS files are included. Stella is licensed under the GPL; see the upstream repositories for license details.
