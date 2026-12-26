# Adrenaline CRT Filters (PS Vita)

A fork of [isage/Adrenaline](https://github.com/isage/Adrenaline) that adds CRT screen filters for PSP and PS1 games.

## Filters

Select them in the Adrenaline menu under **Settings > Graphics Filtering**.

| Filter | What it does | Cost |
|---|---|---|
| **CRT Lite** | Scanlines with simple horizontal smoothing. Needs **Smooth Graphics** enabled. | Low |
| **CRT Full** | Scanlines with cubic horizontal filtering. | Medium |
| **Hyllian Lite** | Two-pass port of CRT-Hyllian: cubic filter with anti-ringing, color-dependent beam, gamma and magenta/green mask. | High |

## Known issues

- Based on the Adrenaline **8.1.0 development** branch, so expect possible instability.
- Hyllian Lite may still show some screen tearing.
- Minimizing to the Vita home screen may stutter with the heavier filters.
- Minor visual artifacts may appear when resuming with CRT filters.
- PS1 scanlines in all CRT filters are tuned for **Screen Scale Y = 1.265** (PS1). Other values may look uneven.
- Tested on a single OLED PS Vita.

## Install

You need a PS Vita that already runs Adrenaline 8. **Back up** `ux0:app/PSPEMUCFW/sce_module` first.

1. Download the `.vpk` from the Releases page or from the latest successful build in **Actions**.
2. Open the `.vpk` as a zip file.
3. Copy **all files** inside `sce_module` to `ux0:app/PSPEMUCFW/sce_module`.
4. Reboot the Vita.

Do not install the VPK over an existing setup, as this may remove the PSP firmware files. An official Adrenaline update will replace these filters.

## Shader sources

The Cg sources are in [`shaders/`](../shaders). The compiled binaries are embedded in `user/includes/`. They were compiled on the Vita with `libshacccg.suprx`, so editing a `.cg` file does not change the build until it is compiled again.

## Credits and license

- [Adrenaline](https://github.com/isage/Adrenaline) by TheFloW, isage and contributors (GPL-3.0).
- [CRT-Hyllian](https://github.com/libretro/slang-shaders) by Hyllian (MIT, notice kept in the shader sources).
- Filters developed with AI assistance (Claude).

For the original project documentation, see [readme.md](../readme.md).
