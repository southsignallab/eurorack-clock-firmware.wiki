> [!NOTE]
> This Wiki page is generated from [docs/de/user-guide/11-sequencer-mode.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/de/user-guide/11-sequencer-mode.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->
<!-- source: docs/user-guide/11-sequencer-mode.md @ sha256:e07fea6a8e769246 -->

# 11 Sequencer-Modus

Seit Firmware 1.2.0 speichert der Sequencer **acht Patterns (P1–P8) je Kanal**, jedes mit einer aktiven Länge von **1–128 Schritten**. Der gewählte Pattern-Speicherplatz wird dauerhaft gespeichert.

![Sequencer-2.0-Editor mit Acht-Schritt-Ausschnitt, Timing-Raster, Ausdruckssymbolen, unabhängigem Bearbeitungscursor und Wiedergabekopf.](https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/sequencer-editor.png)

`SEQUENCER` öffnet mit **EDITOR** als erstem Eintrag, gefolgt von `PATTERN`, `LENGTH`, `ROTATE`, `MODE` und `LOOP`.

Der Editor zeigt jeweils acht Schritte. Durch Drehen des Drehgebers (Encoder) bewegen Sie den Bearbeitungscursor durch das gesamte Pattern; beim Überschreiten einer Acht-Schritt-Grenze wechselt der Ausschnitt automatisch. Die Seitenanzeige am unteren Rand beschreibt immer den **Editor-Ausschnitt**, nicht die gerade wiedergegebene Seite.

Das Raster verzichtet bewusst auf Schrittnummern. Jede Beat-Grenze nach vier Schritten hat einen längeren Teilstrich und eine durchgezogene senkrechte Linie und zeigt ihre Beat-Nummer; dazwischenliegende Schrittgrenzen haben kürzere Teilstriche und gepunktete Linien. Die Gate-Zellen sind zwischen diesen Grenzen zentriert. So bleiben Gate-Pattern und Ausdruckszustand auf dem 128×64-Display lesbar.

Im Editor gilt:

- Drehen des Encoders bewegt den Bearbeitungscursor und blättert über Ausschnittgrenzen hinweg;
- Drücken des Encoders schaltet das gewählte Gate um;
- START/PAUSE steuert den Transport, ohne den Bearbeitungscursor zu bewegen;
- solange PLAY aktiv ist, folgt ein kleines Dreieck am unteren Rand dem tatsächlich wiedergegebenen Schritt, wenn dieser im sichtbaren Ausschnitt liegt;
- TAP TEMPO wechselt zum vorherigen Acht-Schritt-Ausschnitt; TAP TEMPO + Drücken des Encoders öffnet den Ausdruckseditor des gewählten Schritts;
- langes Drücken des Encoders öffnet Pattern Operations;
- STOP/BACK kehrt zu den Sequencer-Parametern zurück.

Der Ausdruck je Schritt ist sparsam und optional:

- **Probability**: `%` kennzeichnet eine ausdrückliche Überschreibung auf einem nicht gewählten Schritt; auf dem gewählten Schritt ersetzt der kompakte Zahlenwert das `%` an derselben Stelle, statt in der Kopfzeile zu erscheinen;
- **Gate / Duty**: Überschreibungen als kurzer Trigger, als relatives Tastverhältnis und als feste Gate-Länge stehen zur Verfügung; DEFAULT übernimmt die Gate-Einstellung des Kanals;
- **Tie**: Ein durchgehender waagerechter Steg verbindet die aktuelle Gate-Zelle direkt mit der nächsten deterministischen Gate-Zelle;
- **Ratchet**: 2–4 Unterschritte erscheinen als eine Reihe von Punkten; 5–8 verwenden zwei Reihen, mit vier Punkten in der ersten Reihe und den übrigen Punkten in der zweiten. Ratchet steht über Probability, sodass beide Attribute beim selben Schritt gruppiert bleiben. Probability und Ratchet lassen sich kombinieren.

Tie (Haltebogen) und Ratchet schließen sich gegenseitig aus, weil das eine durchgehendes HIGH verlangt und das andere wiederholte, begrenzte Unterereignisse. Tie ist in der Richtung RANDOM nicht verfügbar, weil ein zufälliger nächster Schritt keine deterministische Nachbarschaft festlegt.

Der untere Statusbereich zeigt gewählten Schritt/Länge, Kanalrate und nur das Piktogramm der Laufrichtung (`FORWARD`, `REVERSE`, `PINGPONG` oder `RANDOM`). `LOOP / ONCE` bleibt in den Sequencer-Einstellungen bearbeitbar und wird im Live-Editor nicht wiederholt.

Pattern Operations bieten Transformationen über das ganze Pattern, etwa Invertieren/Löschen/Füllen und Kopieren/Einfügen. Rate, Swing und Groove bleiben gemeinsame Bedienelemente des Kanal-Timings. Bei `×1` verwenden Sequencer-Schritte das bewährte Sechzehntelraster, sodass 16 Schritte einen 4/4-Takt umfassen. Mikrotiming je Schritt ist hier bewusst nicht doppelt vorhanden: Deterministische Verschiebung gehört zu Swing/Groove.
