> [!NOTE]
> This Wiki page is generated from [docs/de/user-guide/22-troubleshooting.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/de/user-guide/22-troubleshooting.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->
<!-- source: docs/user-guide/22-troubleshooting.md @ sha256:f3d9fd6c3ced7d56 -->

# 22 Fehlersuche

| Symptom | Zuerst prüfen |
| --- | --- |
| Keine Gates nach dem Einschalten | Normal, bis PLAY gedrückt wird. Prüfen Sie danach Topologie, `OFF`/Mute, Wahrscheinlichkeit und Routing. |
| Alle acht Ausgänge sind identisch | Die Werkstopologie ist One Clock. Wechseln Sie zu einer Independent-Kanalfunktion, wenn sich die Ausgänge unterscheiden sollen. |
| Das Tempo bleibt bei einem Wert stehen | Prüfen Sie `GENERAL SETTINGS → CLOCK → MIN BPM / MAX BPM`. |
| Tap Tempo wurde nicht maßgeblich | Tap ändert das interne bzw. Ersatz-BPM, behält aber SOURCE bei. Prüfen Sie bei AUTO/EXT das externe Einrasten und das Verhalten bei LOSS. |
| RESET hat einen Kanal nicht neu gestartet | Dieser Kanal verwendet möglicherweise `RESET = FREE`. |
| Der Bildschirmschoner startet nicht | Die Timer des Displayschutzes laufen nur in STOP weiter, nicht in PLAY oder PAUSE. |
| Das Speichern eines Presets verlangt eine Bestätigung | Der Speicherplatz ist belegt; NO ist die sichere Voreinstellung. |
| Externes Einrasten ist nicht verfügbar oder instabil | Prüfen Sie `DIAGNOSTICS → INPUTS`, die Zuweisung der Eingangsrollen, danach SOURCE, PPQN, EDGE, FILTER, SMOOTHING und TIMEOUT. Das physische Verhalten des Komparators bleibt ein HIL-Nachweis. |

### Sinnvolle Reihenfolge der Diagnose

Arbeiten Sie von außen nach innen: **Topologie → Transport → gewählter Kanal/Modus → MUTE/OFF/PROB → Rate → Taktquelle**. So jagen Sie nicht Timing-Parametern hinterher, wenn das eigentliche Problem schlicht darin besteht, dass kein Ereignis berechtigt ist, den Ausgang zu erreichen.

Trennen Sie beim externen Timing die Fragen: Prüfen Sie zuerst, dass eine aufbereitete Flanke ankommt, dann, dass der richtige Eingang die Rolle SYNC innehat, dann SOURCE/PPQN/EDGE, und stimmen Sie erst danach FILTER, SMOOTHING oder TIMEOUT ab.
