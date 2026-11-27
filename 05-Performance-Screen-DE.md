> [!NOTE]
> This Wiki page is generated from [docs/de/user-guide/05-performance-screen.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/de/user-guide/05-performance-screen.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->
<!-- source: docs/user-guide/05-performance-screen.md @ sha256:44c5b4107d489866 -->

# 5 Die Performance-Ansicht lesen

Die Performance-Ansicht ist bewusst sparsam gestaltet. Sie hält die beim Spielen benötigten Informationen sichtbar und verlagert Konfigurationsdetails auf kontextbezogene Seiten.

![Performance-Ansicht für Independent Clock während der Wiedergabe: Master-Kennzeichen, ausgewählter Kanal und Clock-Piktogramm, 4/4-Takt, Zustand PLAY, zentrierte BPM und nur relevante, von der Voreinstellung abweichende Timing-Modifikatoren.](https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/performance-independent-clock-play.png)

Die Kopfzeile zeigt:

- **gefülltes `M`**, wenn CLOCK der aktive Master ist;
- **umrandetes `S`**, wenn CLOCK einem externen Timing folgt;
- ein Schloss-Symbol neben `S`, wenn das externe Timing eingerastet ist;
- den ausgewählten Kanal und ein kompaktes Modus-Piktogramm;
- die Taktart des Masters in der Mitte;
- den Transportzustand rechts.

Die BPM-Ziffern sind mathematisch zentriert. Ein Swing ungleich null erscheint links im Tempobereich, eine Rate ungleich `×1` rechts. Ist ein Groove aktiv, erscheint `G:<name>` unten links bei Clock/One Clock und direkt über dem Live-Pattern-Streifen bei Euclid/Sequencer. Werks-Presets zeigen ihren Preset-Namen; Custom Grooves zeigen den tatsächlich gespeicherten Benutzernamen. Voreingestellte oder wirkungslose Werte werden weggelassen, statt den Bildschirm mit überflüssigen Statusangaben zu füllen.

Clock verwendet die größere BPM-Darstellung. Euclid und Sequencer verwenden eine kleinere Tempodarstellung, weil der untere Displaybereich für die Live-Rückmeldung des Patterns reserviert ist.

### Euclid-Performance-Ansicht

![Performance-Ansicht für Independent Euclid während der Wiedergabe, mit einem Live-Schrittstreifen am unteren Rand: gefüllte Zellen sind Treffer, umrandete Zellen sind Pausen, und die Unterstreichung markiert den aktuellen Schritt.](https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/performance-independent-euclid-play.png)

Der Streifen wird aus denselben euklidischen Pattern-Daten gezeichnet, die auch der Scheduler verwendet; die Anzeige ist also keine dekorative Annäherung an den Rhythmus.

### Sequencer-Performance-Ansicht

![Performance-Ansicht für Independent Sequencer 2.0 während der Wiedergabe, mit dem aktiven 16-Schritt-Wiedergabeblock und der unteren Blockanzeige für das längere aktive Pattern.](https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/performance-independent-sequencer-play.png)

Bei Längen über 16 Schritten zeigt die Performance-Ansicht weiterhin einen kompakten 16-Schritt-Wiedergabeblock. Patterns in Sequencer 2.0 können bis zu 128 Schritte lang sein, daher kann die untere Anzeige bis zu acht Wiedergabeblöcke darstellen, unabhängig von der Anzeige des Acht-Schritt-Ausschnitts im Editor.

### STOP

![Performance-Ansicht für Independent Clock in STOP, mit gestopptem Transport und ohne Beat-Animation.](https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/performance-independent-clock-stop.png)

Mit den werkseitigen Displayeinstellungen startet Inaktivität im STOP-Modus nach 2 Minuten den konfigurierten Bildschirmschoner, dimmt das OLED nach 5 Minuten und schaltet das OLED-Panel nach 10 Minuten ab. Bedienelemente der Frontplatte sowie die Befehle START, STOP, RESTART oder RUN an einem Eingang wecken es auf; ein Takt an SYNC und RESET-Trigger tun das nicht. Bei abgeschaltetem OLED wecken der Encoder und die Menütasten es nur auf, während START/PAUSE und STOP sofort wirken (siehe Abschnitt 18).
