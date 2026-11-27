> [!NOTE]
> This Wiki page is generated from [docs/de/user-guide/09-clock-mode.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/de/user-guide/09-clock-mode.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->
<!-- source: docs/user-guide/09-clock-mode.md @ sha256:31b1196fbe3c3c48 -->

# 9 Clock-Modus

Ein Clock-Kanal kann dieselbe deterministische Groove-Ebene nutzen wie Euclid und Sequencer. Werks- oder Custom-Grooves verschieben das Timing der Ereignisse, ohne die Kanalrate oder die Master-Zeitachse zu verändern.

Clock erzeugt auf einem Ausgang einen regelmäßigen abgeleiteten Trigger bzw. Takt. Zu seinem Kanal gehören:

- ganzzahliges Teilen/Multiplizieren von `÷32` bis `×32` über die kuratierte Ratentabelle;
- Zähler und Nenner eines rationalen Verhältnisses von 1 bis 16;
- lokale Taktart;
- Swing von 0–50 %;
- Wahrscheinlichkeit (Probability) von 0–100 %;
- Gate-Länge `1 / 2 / 5 / 10 / 20 / 50 / 100 ms`;
- Phase von 0–99 %;
- Reset-Verhalten `GLOBAL / FREE`;
- Mute.

Ganzzahlige und rationale Raten verwenden festes, ganzzahliges Timing mit Übernahme des Rests. CLOCK schneidet gebrochene Intervalle nicht wiederholt ab, sodass Verhältnisse wie `2:3`, `3:2`, `4:5` oder `5:4` keine Langzeitdrift aufbauen, nur weil ein Ereignisintervall keine ganze Zahl von Scheduler-Zeitschritten ist.

`GLOBAL` bedeutet, dass ein globaler Reset den Kanal neu verankert. `FREE` erlaubt, dass seine lokale Zyklusposition diesen globalen Reset übersteht.

### Swing, Wahrscheinlichkeit, Phase und Gate-Länge

Diese Parameter gelten, sofern nicht anders angegeben, gemeinsam für Clock-, Euclid- und Sequencer-Kanäle im Independent-Modus.

**Swing** verzögert abwechselnde Unterteilungen und erhält dabei die Gesamtdauer des Paares. Ein Wert von 0 % ergibt gerades Timing; Werte bis 50 % verlängern zunehmend die eine Hälfte und verkürzen die andere.

**Wahrscheinlichkeit** (Probability) steuert, ob ein ansonsten zulässiges Ereignis ein Gate erzeugt. Sie verändert die Ausgabe von Ereignissen, nicht die Master-Zeitachse; übersprungene Ereignisse lassen den zugrunde liegenden Takt des Kanals daher nicht driften.

**Phase** versetzt einen Kanal gegenüber der gemeinsamen Zeitachse, ohne einen separaten, frei laufenden Transport zu erzeugen.

**Gate-Länge** wählt eine feste HIGH-Dauer von **1, 2, 5, 10, 20, 50 oder 100 ms**. Sie ist ein absoluter Zeitwert, kein prozentuales Tastverhältnis. Bei langsamen Raten kann die gewählte Dauer direkt ausgegeben werden; auf einem schnellen, multiplizierten Kanal beendet die Engine einen sonst zu langen Impuls bei der halben Spanne bis zur nächsten geplanten steigenden Flanke, gemessen in Beats, sodass ein Gate nie das folgende Ereignis verschlucken kann. Die Gate-Planung nutzt den 20-kHz-Timing-Dienst; Flankenanforderungen werden daher auf den 50-µs-Scheduler-Zeitschritt aufgelöst.

![Timing-Referenzdiagramm, das das ideale Raster mit Swing- und Phase-Versatz vergleicht und One Clock Humanize als kleine Verschiebung je Ausgang um die gemeinsame Referenz zeigt.](https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/timing-swing-phase.svg)

Wie sich Swing, Groove und One Clock Humanize unterscheiden, vergleicht [12 One Clock](12-One-Clock-DE).
