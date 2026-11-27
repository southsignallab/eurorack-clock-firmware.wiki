> [!NOTE]
> This Wiki page is generated from [docs/user-guide/17-presets-autosave-templates.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/user-guide/17-presets-autosave-templates.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->

# 17 Presets, autosave and templates

`SETTINGS → PRESETS` contains three different concepts:

- **CURRENT — AUTO SAVE** is the durable working state;
- **LOAD PRESET / SAVE PRESET** use eight named user slots;
- **TEMPLATES** are factory starting configurations rather than user slots.

Preset names can contain up to 16 characters. Saving over an occupied slot requires explicit confirmation, with **NO** selected by default.

<table>
<tr>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/preset-name-entry.png" alt="Preset-name editor showing the horizontal character band used to enter a name with the encoder." width="256"><br><sub>Preset name entry</sub></td>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/preset-overwrite-confirm.png" alt="Preset overwrite confirmation dialog with NO selected as the safe default." width="256"><br><sub>Occupied-slot confirmation</sub></td>
</tr>
</table>

Factory templates currently include `ALL MASTER`, `CLOCK TREE`, `DIVIDERS`, `POLYRHYTHM`, `EUCLID KIT`, and `HYBRID`. Pushing a template asks `APPLY TEMPLATE?` with **NO** preselected, as CHANGE MODE does; only **YES** replaces the configuration, while NO and BACK return to the list unchanged. Loading a template changes CURRENT; it does not silently create or overwrite a named user preset.

### When settings reach Flash

CLOCK never writes Flash while transport is PLAY, because the STM32F401 stalls while a Flash sector is erased. Everything else is saved automatically once playback is STOPPED or PAUSED:

- ordinary edits (tempo, channel settings, Sequencer patterns and step expression) are saved **3 seconds after the last change**; while you keep editing, they are saved at the latest **30 seconds after the first unsaved change**;
- explicit saves (named presets, Custom Grooves) are written at the next opportunity;
- all pending changes share one Flash write.

If a RUN or START signal arrives during the short Flash write, playback starts right after the write instead of during it.

**SAVE ERROR** on the Performance screen means a Flash write failed. Your changes stay in memory and CLOCK retries automatically after 1, 2, 4, 8, 16 and 32 seconds, seven attempts in all. If the last retry fails too, CLOCK stops writing so that a worn Flash sector is not erased again and again; **SAVE ERROR** then appears again for 3 seconds after every front-panel action. The next change to your settings, presets, grooves or patterns starts a new series of attempts, and so does switching the module off and on. Changes made since the last successful write are lost when power is removed.

**UPDATE FIRMWARE** means the Flash holds settings written by a newer firmware in a format this firmware does not know, typically after a downgrade. This applies to the whole Flash image and to a single stored item of a newer version: CURRENT, a preset, a Custom Groove, the Sequencer patterns or step expressions, a high score or a leaderboard. CLOCK still runs with the newest settings it can read, and with factory values for an item of a newer version, but writes nothing, so the newer data stays intact for a later upgrade. Either install the newer firmware again or confirm **FACTORY RESET** (`INFO`), which replaces the stored data with factory settings. Only **FACTORY RESET** (`ERASE ALL DATA`) lifts the lock.

<table>
<tr>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/performance-save-error.png" alt="Performance screen with the SAVE ERROR notice across the tempo area." width="220"><br><sub>SAVE ERROR</sub></td>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/performance-update-firmware.png" alt="Performance screen with the UPDATE FIRMWARE notice across the tempo area." width="220"><br><sub>UPDATE FIRMWARE</sub></td>
</tr>
</table>
