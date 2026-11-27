> [!NOTE]
> This Wiki page is generated from [docs/de/user-guide/15-settings-map.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/de/user-guide/15-settings-map.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->
<!-- source: docs/user-guide/15-settings-map.md @ sha256:ddf0a3df49a68ee7 -->

# 15 Übersicht der Einstellungen

Halten Sie in der Performance-Ansicht **TAP TEMPO** gedrückt und drücken Sie den Drehgeber (Encoder), um den Wurzelbaum der Einstellungen zu öffnen. Die oberste Ebene ist nach Geltungsbereich gegliedert, nicht nach Implementierungsdetails.

<p align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/settings-root.png" alt="Oberstes Einstellungsmenü von CLOCK." width="360"></p>

| Eintrag der obersten Ebene | Enthält / bewirkt |
| --- | --- |
| **GENERAL SETTINGS** | Globale Seiten CLOCK, INPUTS, SCREENSAVER, DIAGNOSTICS und HARDWARE. |
| **CHANNEL SETTINGS** | Den aktuell gewählten Independent-Kanal oder die aktive Topologie One Clock / Divider Bank. |
| **PRESETS** | CURRENT-Wiederherstellung, Preset laden/speichern und Werksvorlagen. |
| **SUPPORT CLOCK** | Ko-fi-Ziel zur Unterstützung der laufenden Entwicklung von CLOCK. |
| **INFO** | Produkt- und Versionsinformationen, Lizenzen, Update-QR-Code und abgesicherter Factory Reset. |
| **HI-SCORES** | `CLEAR` für die Highscores des Startspiels; nur sichtbar, solange sich ein Punktestand zurücksetzen lässt (Kapitel 20). |
| **PHASE RESET** | Sofortiger, nicht zerstörender globaler Reset der musikalischen Phase. |

### GENERAL SETTINGS

GENERAL SETTINGS enthält Werte, die für das ganze Gerät gelten, nicht für einen einzelnen Ausgangskanal. `CLOCK` bedeutet hier die **Konfiguration des Mastertakts**, nicht den Independent-Kanalmodus namens CLOCK.

<p align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/settings-general.png" alt="Menü General Settings mit Clock, Inputs, Screensaver, Diagnostics und Hardware." width="360"></p>

| Seite | Geltungsbereich |
| --- | --- |
| **CLOCK** | Master-BPM, Benutzer-BPM-Grenzen, Master-Taktart, globaler Pre-Count, Umschaltpunkt von Rasteränderungen. |
| **INPUTS** | Rollenzuweisung für INPUT 1/2 sowie gemeinsame Konfiguration für externen Takt und Reset. |
| **SCREENSAVER** | Timer für Bildschirmschoner und für den nur bei STOP wirksamen Displayschutz. |
| **DIAGNOSTICS** | Laufende Zustände der aufbereiteten Eingänge und Ausgangszustände der acht Gate-Treiber. |
| **HARDWARE** | Drehrichtung des Encoders und vollständige 0°-/180°-Ausrichtung des Framebuffers. |

### CLOCK — Tempo, Taktart und Pre-Count

<p align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/settings-master.png" alt="Master-CLOCK-Einstellungsseite mit BPM-Grenzen, Taktart und Pre-Count." width="360"></p>

| Einstellung | Bedeutung |
| --- | --- |
| **TEMPO** | Interne bzw. Ersatz-Tempo-Referenz in BPM, bezogen auf Viertelnoten. |
| **MIN BPM / MAX BPM** | Grenzen für Benutzer- und Tap-Tempo-Eingaben: 1…999 mit `MIN ≤ MAX`; Werksbereich 20…999. Diese Grenzen beschneiden einen gültigen gemessenen externen Takt nicht. |
| **METER BEATS** | 1…16 Beats pro Takt. Wird vom Takt-/Beat-Zähler und von den Beat-Zellen des Pre-Count verwendet. |
| **METER UNIT** | 2 / 4 / 8 / 16. Wählt den Notenwert, den ein Master-Beat darstellt. |
| **PRE COUNT** | OFF oder 1…64 stumme Beats vor einem neuen STOP→PLAY. Alle Gates bleiben LOW und die Pattern-Phase bleibt null, bis die Zählung abgeschlossen ist. |
| **SWITCH AT** | EVENT (Werk) / BEAT / BAR. Wann eine Änderung von Rate, Verhältnis, Phase, Reset-Modus oder Modus bei laufendem Transport wirkt: beim nächsten Ereignis jedes Ausgangs, beim nächsten Master-Beat oder beim nächsten Takt. |

Die BPM-Zahl bleibt die Referenz in Viertelnoten. `METER UNIT` wählt den Notenwert, den ein Master-Beat darstellt, und `METER BEATS` wählt, wie viele dieser Beats einen Takt bilden. Bei 120 BPM bedeutet das zum Beispiel:

| Taktart | Master-Beat | Taktdauer |
| --- | --- | --- |
| `4/4` | Viertelnoten-Beat mit 500 ms | 2,0 s |
| `3/4` | Viertelnoten-Beat mit 500 ms | 1,5 s |
| `6/8` | Achtelnoten-Beat mit 250 ms | 1,5 s |
| `2/2` | Halbnoten-Beat mit 1000 ms | 2,0 s |

`SWITCH AT` hält rhythmische Änderungen auf dem gewählten Raster. Mit EVENT folgt jeder betroffene Ausgang der neuen Einstellung ab seinem nächsten Ereignis, frühestens etwa 3,2 ms nach der Änderung; mit BEAT oder BAR schalten alle betroffenen Ausgänge gemeinsam an der ersten Master-Beat- bzw. Taktgrenze nach diesem Punkt um, gezählt ab dem letzten Start oder Reset. Änderungen von Swing, Groove, Humanize, Gate-Länge, Wahrscheinlichkeit, Mute, Pattern und Tempo warten nicht. Bei gestopptem oder pausiertem Transport wirkt eine Änderung sofort. Die Einstellung ist global und wird mit dem Zustand und in Presets gespeichert.

Dieselbe Definition der Taktart steuert den Takt-/Beat-Zähler und den Pre-Count. Bei externem SYNC bleibt PPQN die Zahl der Impulse pro **Viertelnote**; CLOCK rechnet angenommene Impulse in die eingestellte Master-Beat-Einheit um.

### CHANNEL SETTINGS

Der Independent-Modus trennt die Pattern-Erzeugung vom gemeinsamen Timing- und Ausgangsverhalten. Die wichtigsten Bedienelemente sind `DIV/MULT`, `POLY N`, `POLY D`, Swing, Groove, Wahrscheinlichkeit, Gate-Länge, Phase, Reset und Mute. Die Gate-Länge ist ein absoluter Zeitwert und kein Tastverhältnis; ein sonst zu langer Impuls wird vor dem nächsten steigenden Ereignis verkürzt, sodass er den folgenden Einsatz nicht verschlucken kann.

One Clock bietet die gemeinsamen Seiten **TIMING** (Rate, Swing, Groove, Humanize) und **OUTPUT** (Gate, Phase). Divider Bank bietet die Teilerfamilie und eine gemeinsame Gate-Länge.


### SUPPORT CLOCK

`SUPPORT CLOCK` ist eine Informationsseite mit dem aktuellen Ziel für die Projektunterstützung. Sie verändert weder das Verhalten der Firmware noch die Lizenzierung.

<p align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/settings-support.png" alt="Seite Support CLOCK mit dem Ko-fi-Eintrag." width="360"></p>

- **KO-FI** — `ko-fi.com/southsignallab`

Das Handbuch zur Veröffentlichung enthält außerdem den Ko-fi-QR-Code. Die maßgeblichen Repository-Links werden in [`docs/SUPPORT.md`](Support-CLOCK) gepflegt.

### INFO und schreibgeschützter Überlauf

`SETTINGS → INFO` fasst Identität, Wartungsinformationen und die bewusst tief verborgene Aktion zum Zurücksetzen auf Werkseinstellungen zusammen:

- **NAME** — Produktidentität CLOCK
- **VERSION** — aktuell laufende Firmware-Version
- **AUTHOR** — Urheberangabe des Projekts; bewusst nicht als primärer Inhalt der Bedienoberfläche behandelt
- **LICENSES** — Lizenzkennungen von Firmware, Framework, Core, HAL und CMSIS sowie die Displayschrift mit ihrer Lizenz (`FONT`, `FONT LIC`)
- **UPDATES** — bildschirmfüllender QR-Code für die Firmware-Update-Adresse `https://southsignallab.com/clock/firmware`, die zu den Firmware-Releases führt

Lange schreibgeschützte Werte folgen einer eigenen Überlaufregel, getrennt von bearbeitbaren Einstellungswerten. Passt ein Wert nicht in seine Zeile, kürzt CLOCK nur diesen Informationswert mit `...`; Drücken der Zeile öffnet den vollständigen Wert. Bearbeitbare Werte behalten ihr normales Bearbeitungs- und Bestätigungsverhalten. Die Lizenzseite ist das maßgebliche Beispiel: `CORE LIC` kann eine gekürzte Zeile `BSD-3-Cl...` anzeigen, während die vollständige Kennung `BSD-3-Clause` in der Vollansicht erhalten bleibt.

<table>
<tr>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/settings-info.png" alt="Seite INFO mit Produkt-, Firmware- und kompakten Identitätsangaben." width="220"><br><sub>INFO</sub></td>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/settings-licenses.png" alt="Lizenzseite mit Zeilen zu den Lizenzen von Firmware und mitgeliefertem Framework/Core, einschließlich der gekürzten Zeile CORE LIC." width="220"><br><sub>Lizenzkennungen und Überlauf</sub></td>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/settings-updates.png" alt="Seite Updates mit dem bildschirmfüllenden QR-Code für die Adresse der Firmware-Updates des Projekts." width="220"><br><sub>Updates</sub></td>
</tr>
</table>

`PHASE RESET` ist nicht zerstörend: Es wendet den globalen musikalischen Reset sofort an, ohne anzuhalten, um gespeicherte Konfigurationen zu löschen oder zu ersetzen.

**FACTORY RESET** dagegen ist der letzte Eintrag in INFO, damit er nicht als gewöhnliches Bedienelement für den Live-Betrieb bereitsteht. Die Auswahl öffnet einen eigenen Bestätigungsbildschirm, auf dem standardmäßig **NO** gewählt ist. Bestätigen mit **YES** stoppt den Transport, löscht CURRENT, alle acht benannten Presets, alle Custom Grooves, beide Bänke für Sequencer-Patterns und Schrittausdruck, alte Punktestände und alle Top-100-Bestenlisten und stellt dann die dokumentierte Werkskonfiguration wieder her. Außerdem hebt es eine **UPDATE FIRMWARE**-Sperre auf.
