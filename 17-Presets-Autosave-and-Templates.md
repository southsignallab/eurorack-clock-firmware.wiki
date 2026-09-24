> [!NOTE]
> This Wiki page is generated from [docs/user-guide/17-presets-autosave-templates.md](https://github.com/napolitano/eurorack-clock-firmware/blob/0d1e051d4d27f9652cbb3e0df34538300be7120b/docs/user-guide/17-presets-autosave-templates.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->

# 17 Presets, autosave and templates

`SETTINGS → PRESETS` contains three different concepts:

- **CURRENT — AUTO SAVE** is the durable working state;
- **LOAD PRESET / SAVE PRESET** use eight named user slots;
- **TEMPLATES** are factory starting configurations rather than user slots.

Preset names can contain up to 16 characters. Saving over an occupied slot requires explicit confirmation, with **NO** selected by default.

<table>
<tr>
<td align="center"><img src="https://github.com/napolitano/eurorack-clock-firmware/raw/0d1e051d4d27f9652cbb3e0df34538300be7120b/docs/manual-source/assets/preset-name-entry.png" alt="Preset-name editor showing the horizontal character band used to enter a name with the encoder." width="256"><br><sub>Preset name entry</sub></td>
<td align="center"><img src="https://github.com/napolitano/eurorack-clock-firmware/raw/0d1e051d4d27f9652cbb3e0df34538300be7120b/docs/manual-source/assets/preset-overwrite-confirm.png" alt="Preset overwrite confirmation dialog with NO selected as the safe default." width="256"><br><sub>Occupied-slot confirmation</sub></td>
</tr>
</table>

Factory templates currently include `ALL MASTER`, `CLOCK TREE`, `DIVIDERS`, `POLYRHYTHM`, `EUCLID KIT`, and `HYBRID`. Loading a template changes CURRENT; it does not silently create or overwrite a named user preset.

<h6 align="center">From Munich with &#9829;</h6>
