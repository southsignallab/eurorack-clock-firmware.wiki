> [!NOTE]
> This Wiki page is generated from [docs/de/user-guide/17-presets-autosave-templates.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/de/user-guide/17-presets-autosave-templates.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->
<!-- source: docs/user-guide/17-presets-autosave-templates.md @ sha256:21fb723aefe730de -->

# 17 Presets, automatisches Speichern und Vorlagen

`SETTINGS → PRESETS` enthält drei verschiedene Konzepte:

- **CURRENT — AUTO SAVE** ist der dauerhafte Arbeitszustand;
- **LOAD PRESET / SAVE PRESET** verwenden acht benannte Benutzerspeicherplätze;
- **TEMPLATES** sind Startkonfigurationen ab Werk und keine Benutzerspeicherplätze.

Preset-Namen können bis zu 16 Zeichen enthalten. Das Überschreiben eines belegten Speicherplatzes erfordert eine ausdrückliche Bestätigung, wobei standardmäßig **NO** ausgewählt ist.

<table>
<tr>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/preset-name-entry.png" alt="Editor für Preset-Namen mit dem horizontalen Zeichenband, über das ein Name mit dem Drehgeber (Encoder) eingegeben wird." width="256"><br><sub>Eingabe des Preset-Namens</sub></td>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/preset-overwrite-confirm.png" alt="Bestätigungsdialog zum Überschreiben eines Presets mit NO als sicherer Vorauswahl." width="256"><br><sub>Bestätigung bei belegtem Speicherplatz</sub></td>
</tr>
</table>

Die Werksvorlagen umfassen derzeit `ALL MASTER`, `CLOCK TREE`, `DIVIDERS`, `POLYRHYTHM`, `EUCLID KIT` und `HYBRID`. Beim Drücken auf eine Vorlage erscheint die Frage `APPLY TEMPLATE?` mit vorausgewähltem **NO**, wie bei CHANGE MODE; nur **YES** ersetzt die Konfiguration, während NO und BACK unverändert zur Liste zurückkehren. Das Laden einer Vorlage ändert CURRENT; es legt nicht stillschweigend ein benanntes Benutzer-Preset an und überschreibt auch keines.

### Wann Einstellungen in den Flash gelangen

CLOCK schreibt nie in den Flash, solange der Transport auf PLAY steht, weil der STM32F401 blockiert, während ein Flash-Sektor gelöscht wird. Alles andere wird automatisch gespeichert, sobald die Wiedergabe im Zustand STOPPED oder PAUSED ist:

- gewöhnliche Änderungen (Tempo, Kanaleinstellungen, Sequencer-Patterns und Schrittausdruck) werden **3 Sekunden nach der letzten Änderung** gespeichert; solange Sie weiter bearbeiten, werden sie spätestens **30 Sekunden nach der ersten ungespeicherten Änderung** gespeichert;
- ausdrückliche Speichervorgänge (benannte Presets, Custom Grooves) werden bei der nächsten Gelegenheit geschrieben;
- alle ausstehenden Änderungen teilen sich einen Flash-Schreibvorgang.

Trifft während des kurzen Flash-Schreibvorgangs ein RUN- oder START-Signal ein, startet die Wiedergabe direkt nach dem Schreibvorgang statt währenddessen.

**SAVE ERROR** in der Performance-Ansicht bedeutet, dass ein Flash-Schreibvorgang fehlgeschlagen ist. Ihre Änderungen bleiben im Arbeitsspeicher, und CLOCK versucht es automatisch nach 1, 2, 4, 8, 16 und 32 Sekunden erneut, insgesamt sieben Versuche. Schlägt auch der letzte Versuch fehl, stellt CLOCK das Schreiben ein, damit ein abgenutzter Flash-Sektor nicht immer wieder gelöscht wird; **SAVE ERROR** erscheint dann nach jeder Bedienung an der Frontplatte erneut für 3 Sekunden. Die nächste Änderung an Ihren Einstellungen, Presets, Grooves oder Patterns startet eine neue Versuchsreihe, ebenso das Aus- und Wiedereinschalten des Moduls. Änderungen seit dem letzten erfolgreichen Schreibvorgang gehen verloren, wenn die Versorgung getrennt wird.

**UPDATE FIRMWARE** bedeutet, dass der Flash Einstellungen enthält, die eine neuere Firmware in einem Format geschrieben hat, das diese Firmware nicht kennt, typischerweise nach einem Downgrade. Das gilt für das ganze Flash-Abbild und für einen einzelnen gespeicherten Eintrag in einer neueren Version: CURRENT, ein Preset, ein Custom Groove, die Sequencer-Patterns oder der Schrittausdruck, ein Punktestand oder eine Bestenliste. CLOCK läuft weiter mit den neuesten Einstellungen, die es lesen kann, und für einen Eintrag in einer neueren Version mit den Werkswerten, schreibt aber nichts, sodass die neueren Daten für ein späteres Upgrade erhalten bleiben. Installieren Sie entweder die neuere Firmware erneut, oder bestätigen Sie **FACTORY RESET** (`INFO`), das die gespeicherten Daten durch die Werkseinstellungen ersetzt. Nur **FACTORY RESET** (`ERASE ALL DATA`) hebt die Sperre auf.

<table>
<tr>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/performance-save-error.png" alt="Performance-Ansicht mit dem Hinweis SAVE ERROR über dem Tempobereich." width="220"><br><sub>SAVE ERROR</sub></td>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/performance-update-firmware.png" alt="Performance-Ansicht mit dem Hinweis UPDATE FIRMWARE über dem Tempobereich." width="220"><br><sub>UPDATE FIRMWARE</sub></td>
</tr>
</table>
