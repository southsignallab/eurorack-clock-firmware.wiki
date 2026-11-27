> [!NOTE]
> This Wiki page is generated from [docs/de/user-guide/07-transport-and-tempo.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/de/user-guide/07-transport-and-tempo.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->
<!-- source: docs/user-guide/07-transport-and-tempo.md @ sha256:e51558cc82a04f9b -->

# 7 Transport und Tempo

Der Transport hat drei Zustände: **PLAY, PAUSE, STOP**.

- START/PAUSE schaltet zwischen laufendem und pausiertem Zustand um, ohne implizit die Phase zurückzusetzen.
- STOP/BACK in der Performance-Ansicht wechselt in STOP und wendet die globale Reset-Regel an.
- Tap Tempo stellt das Mastertempo aus einer Folge von TAP-Betätigungen ein, innerhalb des unterstützten technischen Bereichs von 1–999 BPM und der konfigurierten Benutzergrenzen MIN/MAX.
- Solange ein externer Takt das Tempo bestimmt — `SOURCE = EXT` oder `SOURCE = AUTO` mit eingerastetem SYNC-Signal —, ändern weder das Drehen des Encoders in der Performance-Ansicht noch das Drücken von TAP das Tempo; das Display zeigt stattdessen kurz **EXTERNAL CLOCK**. Gesperrt sind nur Tempogesten: Menüs und Einstellungen bleiben uneingeschränkt nutzbar. Mit `SOURCE = AUTO` und ohne Signal ersetzt eine manuelle Tempoänderung ein gehaltenes Freilauftempo; ein wiederkehrendes Signal übernimmt erneut. Die Performance-Ansicht zeigt immer das Tempo, das tatsächlich wirksam ist.
- Der erste TAP startet eine neue Messfolge ohne Anzeige. Der zweite und jeder weitere TAP dieser Folge löst eine vierbildige **8×8-Animation eines schrumpfenden Punkts** in einem festen, rechtsbündigen Feld am Displayrand aus, vertikal zentriert zur Tempoanzeige. Die BPM-Ziffern bleiben zentriert und bewegen sich nicht.
- Die Tap-Tempo-Folge läuft nach einem Schlag beim konfigurierten **MIN BPM** ab. Beim werkseitigen Minimum von 20 BPM sind das 3000 ms; nach einer längeren Pause ist der nächste TAP wieder der stille erste Tap, und der darauffolgende TAP setzt die visuelle Rückmeldung fort.

CLOCK speichert die Arbeitskonfiguration dauerhaft, stellt PLAY beim Einschalten aber nie wieder her, und standardmäßig startet auch ein SYNC-Lock nach dem Einschalten den Transport nicht (siehe `AUTOSTART` in Kapitel 16). Flash-Commits werden außerdem zurückgestellt, solange die Engine läuft, damit Lösch- und Programmiervorgänge den laufenden Gate-Pfad nicht blockieren können.

Ein neuer Übergang STOP→PLAY ohne Pre-Count beginnt bei Schritt 1 und Schlag 1. SYNC-Impulse, die eintreffen, während CLOCK gestoppt oder pausiert ist, verschieben das Pattern-Raster nicht; PLAY erzeugt daher nie einen Aufhol-Burst.

### Pre-Count

`SETTINGS → GENERAL SETTINGS → CLOCK → PRE COUNT` steuert einen optionalen stillen Vorzähler. `OFF` behält das Verhalten mit sofortigem Start bei; aktive Werte reichen von **1 bis 64 Schlägen**. Ein neuer Übergang STOP→PLAY startet die Zählung beim konfigurierten Mastertempo. Während des Vorzählens rückt CLOCK nur die Zeitreferenz des Vorzählers vor: **alle acht Gate-Ausgänge bleiben LOW, und die musikalische Pattern-Position bleibt bei Phase null**. PAUSE friert eine laufende Zählung ein und PLAY setzt sie fort; STOP bricht sie ab, sodass das nächste PLAY wieder die vollständige konfigurierte Zählung startet.

Solange Pre-Count aktiv ist, hält die Performance-Ansicht den normalen Kontext rund um ein zentriertes quadratisches Popover sichtbar. Das Popover ist schwarz mit einem ein Pixel breiten weißen Rand und zeigt die verbleibende Anzahl an Schlägen ohne jede Phasenanimation. Entlang seines unteren Rands stellt je eine Zelle pro Schlag der Master-Taktart den aktuellen Schritt dar: genau der aktive Schlag ist gefüllt, alle anderen Schläge bleiben umrandet. Im 4/4-Takt lesen sich die vier festen Positionen daher als Tick–Tack–Tack–Tack, wobei die gefüllte Markierung durch den Takt wandert und im nächsten Takt zur ersten Position zurückkehrt. Erreicht die Zählung null, verschwindet das Popover, und die normale Gate-Erzeugung beginnt an der gemeinsamen Phase-null-Grenze. Bei eingerastetem externem Takt bleibt Pre-Count flankengesteuert und rechnet angenommene SYNC-Impulse über PPQN in die konfigurierte **Schlageinheit der Master-Taktart** um. Eine Viertelnote ist daher ein Zählschlag in `/4`, zwei Schläge in `/8`, vier Schläge in `/16` und ein halber Schlag in `/2`; der Scheduler rückt die Zählung zwischen angenommenen externen Flanken nicht zusätzlich vor.
