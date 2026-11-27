> [!NOTE]
> This Wiki page is generated from [docs/de/user-guide/13-grooves-and-record.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/de/user-guide/13-grooves-and-record.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->
<!-- source: docs/user-guide/13-grooves-and-record.md @ sha256:49bdc4281de3741b -->

# 13 Grooves und Custom Groove Record

Groove ist deterministisches Mikrotiming, das auf dieselbe Master-Zeitachse wirkt wie Clock, Euclid und Sequencer. Es ist getrennt von One Clock **Humanize**, einer begrenzten deterministischen Verschiebung je Ausgang. Divider Bank bleibt bewusst ohne Groove.

### Werks-Grooves

`TIMING → GROOVE` bietet `OFF`, `SWING 54`, `SWING 58`, `SWING 62`, `SWING 66` und `POCKET A / B / C`. `CUSTOM` folgt am Ende der Liste nur, solange mindestens ein Custom-Groove-Speicherplatz einen Groove enthält; es verwendet dann den bereits für den Kanal gewählten Platz oder, wenn dieser leer ist, den ersten gespeicherten Groove. **AMOUNT** skaliert das gewählte Pattern von gerade (`0%`) bis zu seiner gespeicherten Form (`100%`), während **ROTATE** verändert, wo dieses Pattern gegenüber der Kanal-Zeitachse beginnt. One Clock besitzt einen globalen Groove; Independent speichert Groove je Kanal und wendet ihn gleichermaßen auf das Ereignis-Timing von Clock, Euclid und Sequencer an.

### Custom-Groove-Editor

`GROOVE → EDITOR` öffnet den grafischen 128×64-Custom-Groove-Editor. Ein Groove kann **1–64 Schritte** enthalten. Durchgezogene Beat-Hilfslinien und gepunktete Schritt-Hilfslinien zeigen das nominelle Raster; Rautenmarken zeigen die tatsächliche Timing-Position jedes Schritts. Die gewählte Raute ist gefüllt. Marken können nach früh oder spät wandern, sind aber begrenzt, sodass Ereignisse monoton bleiben und benachbarte Schritte nicht überholen können.

<p align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/groove-editor-custom.png" alt="Custom-Groove-Editor mit Beat- und Schritt-Hilfslinien sowie rautenförmigen Mikrotiming-Marken." width="360"><br><sub>Custom-Groove-Editor — das Raster ist die nominelle Zeit; die Rauten sind die gespeicherten Mikrotiming-Positionen.</sub></p>

Bedienung im Editor:

- **TAP TEMPO** — nächste Marke wählen;
- **Drehen des Encoders** — gewählte Marke fein verschieben;
- **TAP TEMPO + Drehen** — Marke grob verschieben;
- **START + Drehen** — Schnellzoom von `FIT` auf ein Fenster von höchstens 32 Schritten (unterhalb der Pattern-Länge), dann in Stufen von 4 Schritten bis hinunter auf 4 Schritte, ohne einen Transportbefehl auszulösen;
- **langes Drücken des Encoders** — Groove-Editor-Menü öffnen;
- **BACK** — sofort verlassen, wenn nichts geändert ist, oder `DISCARD CHANGES?` öffnen, wenn sich der Entwurf geändert hat.

Änderungen sind bei laufendem Transport sofort hörbar, bleiben aber bis zum Speichern vorläufig. BACK/DISCARD stellt den Groove-Zustand vor dem Öffnen wieder her. Neue Custom Grooves erhalten einen bearbeitbaren, generierten Standardnamen aus zwei Wörtern, damit der Speichervorgang nie mit einer leeren Bezeichnung beginnt.

### TAP Record

`GROOVE → RECORD` ist ein zweiter Eingabemodus für **denselben Custom-Groove-Entwurf**. Er verwendet dasselbe Raster und dieselben aufgenommenen Rautenmarken, dazu einen wandernden Wiedergabekopf, den die tatsächliche Phase der Engine antreibt. Ein aufgenommener Groove lässt sich daher sofort im `EDITOR` von Hand nachbearbeiten und wird in genau demselben Custom-Groove-Format gespeichert.

<p align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/groove-record-live.png" alt="Custom-Groove-Recorder mit aufgenommenen Rautenmarken und dem laufenden Wiedergabekopf." width="360"><br><sub>Groove Record — TAP-Ereignisse werden zu vorzeichenbehafteten Mikrotiming-Versätzen auf dem laufenden Raster.</sub></p>

Bedienung im Recorder:

- **START** — Aufnahme starten/stoppen; beim Stoppen springt der Recorder an den Anfang zurück;
- **TAP TEMPO** — ein Timing-Ereignis aufnehmen; solange der Recorder aktiv ist, löst die Taste kein Tap Tempo aus;
- **START + Drehen** — Schnellzoom;
- **langes Drücken des Encoders** — Record-Menü öffnen;
- **BACK** — verlassen bzw. Verwerfen bestätigen, nach denselben Regeln für den gemeinsamen Entwurf wie im Editor.

Das Record-Menü bietet **MODE** (`ONE SHOT / ENDLESS`), Recorder-**COUNT IN** (`OFF / 1–64`, Standard `4`), **LENGTH** (`1–64`), **ZOOM**, **SAVE**, `EDITOR >` und **CLEAR**. `ONE SHOT` stoppt am Ende eines Pattern-Durchlaufs. `ENDLESS` springt an den Anfang und läuft weiter; überschrieben werden nur Schritte, die ein neues TAP erhalten, sodass sich ein vorhandener Groove über wiederholte Durchläufe verfeinern lässt.

Das Aufnahmeraster ist das Raster des Kanals, der den Groove spielt. Beginnt die Aufnahme mitten in einem Schritt, etwa während der Takt bereits läuft, setzt die Erfassung beim nächsten Schritt dieses Kanals ein und nummeriert die Schritte wie bei der Wiedergabe, sodass ein aufgenommener Groove genau dort wiedergegeben wird, wo er getappt wurde.

Die TAP-Erfassung an der Frontplatte bewahrt den hochaufgelösten Zeitstempel des physischen Tastendrucks über die Tastenentprellung hinweg, bevor sie ihn in einen vorzeichenbehafteten Versatz je Schritt umrechnet. Host-Tests prüfen diese Softwarezusage; die absolute Latenz bzw. der Jitter des physischen Schalters bleibt eine HIL-Messung.

### Einen Groove nach Gefühl aufnehmen — Schritt für Schritt

1. Öffnen Sie `TIMING → GROOVE → RECORD`. RECORD und EDITOR arbeiten auf demselben vorläufigen Custom-Groove-Entwurf.
2. Drücken Sie den Encoder lange und stellen Sie **LENGTH** (`1–64`), Recorder-**COUNT IN** (`OFF / 1–64`, Standard `4`) und **MODE** (`ONE SHOT / ENDLESS`) ein. Wählen Sie bei Bedarf einen passenden **ZOOM**.
3. Drücken Sie **START**. Ist der Recorder-Count-In eingeschaltet, läuft er zuerst; die Erfassung beginnt erst, wenn dieser lokale Zähler null erreicht.
4. Tappen Sie den Rhythmus auf **TAP TEMPO**. Jeder Druck nimmt ein hochaufgelöstes Timing-Ereignis gegenüber der laufenden Q32-Position der Engine auf. Tap Tempo ist abgeschaltet, solange der Recorder aktiv ist.
5. Drücken Sie erneut **START**, um zu stoppen. Der Recorder springt an den Anfang zurück, und der aufgenommene Entwurf bleibt verfügbar.
6. Wählen Sie `EDITOR >` für die genaue Nachbearbeitung der Marken und dann **SAVE** auf einen benannten Custom-Groove-Speicherplatz, wenn das Ergebnis fertig ist.

`ENDLESS` lässt unberührte Schritte bewusst unverändert: Spätere Durchläufe ersetzen nur Schritte, die ein neues TAP erhalten. `ONE SHOT` stoppt automatisch nach einem Pattern-Zyklus.

### Custom-Groove-Bibliothek

Der Speicherumfang, mit 1.1.0 festgeschrieben und in 1.2.0 unverändert, beträgt **10 benannte Custom-Groove-Plätze**. Die normale Groove-Seite bietet `LOAD >`; gespeicherte Grooves lassen sich außerdem mit ausdrücklichen, sicheren Bestätigungen überschreiben, umbenennen oder löschen. Die Performance-Ansicht zeigt den gespeicherten Namen statt einer allgemeinen Bezeichnung `CUSTOM`. Die frühere Idee mit 99 Plätzen bleibt ein späteres Speicherziel und ist nicht Teil der Zusagen des Release 1.1.0.
