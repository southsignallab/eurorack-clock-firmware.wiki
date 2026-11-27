> [!NOTE]
> This Wiki page is generated from [docs/de/user-guide/02-panel-power-and-boot.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/de/user-guide/02-panel-power-and-boot.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->
<!-- source: docs/user-guide/02-panel-power-and-boot.md @ sha256:2dcce399ce4653c1 -->

# 2 Frontplatte, Versorgung und Start

![Nummerierte CLOCK-Frontplatte wie graviert: oben links das OLED-Fenster, oben rechts der Drehgeber (Encoder) DATA/ENTER, darunter die Taster START/PAUSE, TAP TEMPO/SHIFT und STOP/BACK, in der Mitte die Eingänge IN 1 und IN 2 und acht nummerierte Ausgangsbuchsen mit Aktivitäts-LEDs in einer 4×2-Matrix.](https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/front-panel-anatomy.svg)

| Nr. | Element | Funktion |
| ---: | --- | --- |
| 1 | OLED | Performance-Ansicht, Menüs, Editoren, Abfragen und Statusrückmeldungen |
| 2 | DATA / ENTER | Encoder mit Drückfunktion. Drehen zum Auswählen/Ändern von Werten; kurzes Drücken zum Auswählen/Bestätigen; langes Drücken (~650 ms) öffnet die Einstellungen des aktuellen Kontexts |
| 3 | START / PAUSE | Mastertransport starten/pausieren, auch während der Sequencer-Editor geöffnet ist |
| 4 | TAP TEMPO / SHIFT | Tap Tempo; Modifikator für Einstellungen/Modusauswahl; vorheriger Acht-Schritt-Ausschnitt im Sequencer-Editor |
| 5 | STOP / BACK | Aus der Performance-Ansicht stoppen und globale Phase zurücksetzen; sonst Zurück/Abbrechen |
| 6 | IN 1 | Aufbereiteter digitaler Eingang; Werksrolle SYNC (externes Timing) |
| 7 | IN 2 | Aufbereiteter digitaler Eingang; Werksrolle RESET (externer Reset/Phase) |
| 8 | 1–8 | Acht Takt-/Gate-Ausgänge |
| 9 | Aktivitäts-LEDs | Eine Anzeige je Ausgang, oberhalb und rechts der zugehörigen Buchse |

Die Frontplatte in dieser Abbildung entspricht Gravur und Ausschnitten des KiCad-Frontplattenprojekts, importiert durch `scripts/import_kicad_front_panel.py`; der Simulator, das VCV-Rack-Panel und dieses Handbuch verwenden alle denselben Import. Die Zeichnung ist eine erläuternde Abbildung für das Handbuch, keine Bohr- oder Fertigungsschablone.

CLOCK startet nach dem Einschalten immer in **STOP**. Die gespeicherte Konfiguration wird wiederhergestellt, aber ein zuvor gespeicherter PLAY-Zustand darf die Ausgänge niemals automatisch starten.

Die Startsequenz initialisiert den Scheduler in STOP und hält alle acht Gate-Quell-GPIOs LOW, bis der Start abgeschlossen ist. Da die endgültige Pinbelegung kein von der MCU gesteuertes gemeinsames `/OE` hat, wird die Firmware-Sicherheit direkt an den acht Quell-GPIOs durchgesetzt. Das verhindert, dass ein normales Einschalten in einem verkabelten Rack zu acht versehentlichen Triggern wird.

![Startbildschirm in der Mitte seiner einsekündigen Fortschrittssequenz, mit dem CLOCK-Schriftzug und dem zwei Pixel hohen Fortschrittsbalken unten.](https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/boot-500.png)

Der normale Startbildschirm dauert etwa eine Sekunde. Halten Sie den Encoder während der gesamten Startsequenz durchgehend gedrückt, gelangen Sie in das zur Übersetzungszeit ausgewählte Easter Egg; siehe [20 Versteckte Startfunktionen](20-Hidden-Boot-Features-DE).
