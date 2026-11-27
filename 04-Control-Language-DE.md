> [!NOTE]
> This Wiki page is generated from [docs/de/user-guide/04-control-language.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/de/user-guide/04-control-language.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->
<!-- source: docs/user-guide/04-control-language.md @ sha256:719680d57e627e9f -->

# 4 Die Bediensprache

Die übliche Bearbeitungsgrammatik ist bewusst einheitlich:

1. drehen, um auszuwählen;
2. drücken, um zu öffnen/bearbeiten;
3. drehen, um zu ändern;
4. drücken, um zu bestätigen.

Nur der Wert, der gerade bearbeitet wird, ist invertiert. Auf die Invertierung ganzer Zeilen wird verzichtet, weil sie ein 128×64-Display mit einem Bit pro Pixel unnötig unruhig macht.

| Geste | Performance | Übersicht / Modus | Einstellungen / Editor |
| --- | --- | --- | --- |
| Drehen des Drehgebers (Encoder) | Master-BPM ändern | Auswahl verschieben | Wert verschieben/ändern |
| Kurzes Drücken des Encoders | Übersicht öffnen | Auswahl bestätigen / zurück | Öffnen / bestätigen / Schritt umschalten |
| Langes Drücken des Encoders | Einstellungen des aktuellen Kanals bzw. globale Einstellungen öffnen | Hervorgehobene Einstellungen öffnen | Kontextabhängig |
| TAP TEMPO + Drücken des Encoders | Einstellungsbaum öffnen | — | — |
| TAP TEMPO halten + Encoder drehen | — | Horizontales Moduskarussell öffnen/durchblättern | — |
| START/PAUSE | Wiedergabe / Pause | — | Sequencer-Editor: Wiedergabe / Pause |
| TAP TEMPO kurz | Tap Tempo | Modifikator | Sequencer-Editor: vorheriger 8-Schritt-Ausschnitt |
| STOP/BACK | Stopp + globaler Reset | Zurück / Abbrechen | Zurück / Abbrechen |
