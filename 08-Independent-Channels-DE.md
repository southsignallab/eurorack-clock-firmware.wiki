> [!NOTE]
> This Wiki page is generated from [docs/de/user-guide/08-independent-channels.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/de/user-guide/08-independent-channels.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->
<!-- source: docs/user-guide/08-independent-channels.md @ sha256:149310e30d0c637d -->

# 8 Unabhängige Kanäle

Die Independent-Topologie gibt jedem der acht Ausgänge einen eigenen Generator und einen eigenen Timing- und Ausgangszustand. Jeder Kanal kann `CLOCK`, `EUCLID`, `SEQ` oder `OFF` sein; die Kanäle teilen sich weiterhin dieselbe deterministische Master-Zeitachse, statt zu acht voneinander unabhängigen, frei laufenden Takten zu werden.

Wählen Sie in der Kanalübersicht einen Ausgang aus und öffnen Sie dann seine Einstellungen. Die Generatorseiten legen das Pattern selbst fest; die gemeinsamen Seiten **TIMING** und **OUTPUT** legen fest, wann zulässige Ereignisse auftreten und was das resultierende Gate tut.

| Gemeinsamer Parameter | Bedeutung |
| --- | --- |
| `DIV/MULT / POLY N / POLY D` | Ganzzahlige oder exakt rationale Beziehung zur Master-Zeitachse. Die schnellsten Kombinationen enden dort, wo ein Ereignis bei 999 BPM kürzer als 100 µs wäre (siehe unten). |
| `SWING` | Abwechselnde Timing-Verschiebung von 0–50 %. |
| `GROOVE` | Deterministisches Mikrotiming (Factory/Custom) mit Amount und Rotate. |
| `PROB` | Wahrscheinlichkeit, dass ein zulässiges Ereignis ein physisches Gate ausgibt. |
| `GATE` | Feste HIGH-Zeit von 1 / 2 / 5 / 10 / 20 / 50 / 100 ms. |
| `PHASE` | Versatz von 0–99 % gegenüber der gemeinsamen Zeitachse. |
| `RESET` | `GLOBAL` richtet sich beim globalen Reset neu aus; `FREE` behält die lokale Zyklusbeziehung bei. |
| `MUTE` | Unterdrückt die Ausgabe, ohne den Generatorzustand zu verwerfen. |

### Schnellste Raten

Beim höchsten Tempo von 999 BPM darf kein Ausgang ein Ereignis kürzer als 100 µs verlangen (zwei Schritte des 50-µs-Timing-Dienstes). Die Rate-Parameter enden deshalb beim letzten zulässigen Wert: DIV/MULT und POLY N lassen sich nicht weiter hoch, POLY D nicht weiter herunter drehen, und kein anderer Wert ändert sich. Derselbe Anschlag gilt für die Einstellungen, die eine bestehende Rate schneller machen: bei CLOCK lässt sich der lokale Notenwert nicht weiter zu kürzeren Noten drehen, und die Modusauswahl nimmt CLOCK, EUCLID oder SEQ für einen Kanal nicht an, dessen aktuelle Rate dann zu schnell wäre (das Karussell bleibt offen, nichts ändert sich); senken Sie zuerst die Rate. Jeder solche Anschlag zeigt 1,5 Sekunden lang **RATE TOO FAST** in der Titelzeile; die Bedienung bleibt möglich. Betroffen sind nur schnelle Multiplikationen: bei EUCLID und SEQ, die in Sechzehnteln zählen, ab x12 mit POLY N 13; bei CLOCK nur mit dem lokalen Notenwert 8 (ab x24) oder 16 (ab x12). Die Notenwerte 1, 2 und 4 und jede Teilung erlauben jede Kombination. Ein Preset oder der gespeicherte Zustand mit einer solchen Kombination lädt mit DIV/MULT auf den schnellsten zulässigen Wert gesenkt; das gespeicherte Preset selbst bleibt unverändert, bis Sie speichern.

Mehrere Ausgänge gleichzeitig an oder nahe der schnellsten zulässigen Rate können trotzdem mehr verlangen, als der Timing-Dienst berechnen kann. CLOCK hält dann Bedienung, Anzeige und Eingänge am Laufen: Lässt der Timing-Dienst dem Rest der Firmware weniger als ein Zehntel der Zeit, pausieren die Ausgänge kurz (alle LOW, keine neuen Pulse), **RATE TOO FAST** erscheint, auch als Banner auf dem Performance-Bildschirm, und die Wiedergabe läuft dort weiter, wo sie angehalten hat. Solange die Last anhält, wiederholt sich das; die Ausgänge spielen dann in kurzen Abschnitten und bleiben hinter dem Tempo zurück. Senken Sie die Rate oder schalten Sie Ausgänge ab, um das zu beenden. STOP, Encoder und SYNC/RESET bleiben die ganze Zeit bedienbar.

Die eigenen Kapitel zu [Clock](09-Clock-Mode-DE), [Euclid](10-Euclid-Mode-DE) und [Sequencer](11-Sequencer-Mode-DE) beschreiben die generatorspezifischen Seiten.
