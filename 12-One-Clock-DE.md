> [!NOTE]
> This Wiki page is generated from [docs/de/user-guide/12-one-clock.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/de/user-guide/12-one-clock.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->
<!-- source: docs/user-guide/12-one-clock.md @ sha256:f8b84e146b5342f2 -->

# 12 One Clock

One Clock ist die Werkstopologie und der schnellste Weg, CLOCK als achtfachen Mastertakt-Verteiler zu nutzen.

![Performance-Ansicht von One Clock während der Wiedergabe mit gemeinsamem Mastertempo und Humanize-Anzeige, während alle acht physischen Ausgänge aus einer gemeinsamen Taktkonfiguration angesteuert werden.](https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/performance-one-clock-play.png)

Eine gemeinsame Konfiguration steuert alle acht Ausgänge:

- Rate und rationales Verhältnis (gezählt in Master-Beats; mit dem Master-Notenwert 8 oder 16 enden die schnellsten Kombinationen wie unter [Unabhängige Kanäle](08-Independent-Channels-DE#schnellste-raten) beschrieben, und der Master-Notenwert lässt sich nicht weiter zu kürzeren Noten drehen, solange die One-Clock-Rate dann zu schnell wäre; jeder Anschlag zeigt **RATE TOO FAST**);
- Swing;
- Groove;
- Gate-Länge;
- Phase;
- **Humanize**.

Humanize gibt es nur in One Clock. Verfügbare Amplituden sind:

```text
OFF / 250 / 500 / 1000 / 2000 µs
```

Humanize verschiebt das Timing je Ausgang geringfügig und deterministisch, während der gemeinsame Neustart/Downbeat exakt bleibt. Es soll die perfekte Gleichzeitigkeit zwischen acht Kopien aufheben, ohne die Ausgänge in voneinander unabhängige Takte zu verwandeln.

### Gemeinsame Timing-Ebenen



Alle drei verändern, **wann** eine Ausgangsflanke auftritt, lösen aber unterschiedliche musikalische Aufgaben und bleiben getrennte Bedienelemente.

| Timing-Werkzeug | Charakter | Wie wiederholt? | Geltungsbereich | Wichtigste Bedienelemente |
| --- | --- | --- | --- | --- |
| **Swing** | Regelmäßiges Lang-kurz-Gefühl | Wechselt bei jeder zweiten Unterteilung | One Clock global oder je Independent-Kanal | `SWING 0–50%` |
| **Groove** | Deterministisches rhythmisches Mikrotiming-Pattern | Wiederholt sich über das gewählte Groove-Pattern mit 1–64 Schritten | One Clock global oder je Independent-Kanal; nicht Divider Bank | Preset-/Custom-Pattern, `AMOUNT`, `ROTATE` |
| **Humanize** | Kleine deterministische Verschiebung je Ausgang um das geformte Raster | Deterministische Ereignis-/Kanalfolge statt eines gespeicherten Groove-Patterns | **Nur One Clock** | `OFF / 250 / 500 / 1000 / 2000 µs` |

Swing ist die einfachste Wahl, wenn das gewünschte Gefühl ein regelmäßig abwechselnder Shuffle ist. Groove dient einem wiederholbaren Timing-Fingerabdruck, der mehr als zwei Ereignisse umfassen kann, einschließlich früher wie später Custom-Groove-Schritte. Humanize ist wiederum etwas anderes: Es trennt sonst zusammenfallende One-Clock-Ausgänge leicht voneinander, ohne Teil des Groove-Patterns zu werden. Der gemeinsame Neustart/Downbeat bleibt exakt.

Die Ebenen lassen sich kombinieren. CLOCK formt zuerst das nominelle Ereignis mit Swing und Groove und wendet dann die begrenzte One-Clock-Humanize-Verschiebung an. Sicherheitsgrenzen verringern die wirksame Verschiebung bei Bedarf, sodass benachbarte Ereignisse in ihrer Reihenfolge bleiben und mindestens einen Scheduler-Zeitschritt auseinanderliegen.
