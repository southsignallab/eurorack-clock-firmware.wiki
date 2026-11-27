> [!NOTE]
> This Wiki page is generated from [docs/de/user-guide/06-select-channels-and-functions.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/de/user-guide/06-select-channels-and-functions.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->
<!-- source: docs/user-guide/06-select-channels-and-functions.md @ sha256:4aa281bc795054d8 -->

# 6 Kanäle auswählen und Funktionen ändern

In der Independent-Topologie öffnet ein kurzes Drücken des Drehgebers (Encoder) die Übersicht der acht Kanäle. Alle Kanäle bleiben in einem 2×4-Raster sichtbar; jede Kachel enthält nur ihre Nummer und ihr Modus-Piktogramm. Die ausgewählte Kachel ist vollständig invertiert.

![Kanalübersicht in Independent, die alle acht Kanäle gleichzeitig in einem 2×4-Raster zeigt; der ausgewählte Kanal ist vollständig invertiert.](https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/channel-overview-independent.png)

Drehen Sie den Encoder, um die Hervorhebung zu verschieben. Kurzes Drücken übernimmt den hervorgehobenen Kanal und kehrt zur Performance-Ansicht zurück. Langes Drücken öffnet direkt die Einstellungen dieses Kanals.

One Clock und Divider Bank sind globale Topologien, daher täuscht ihre Übersicht bewusst keine acht unabhängigen Kanalkacheln vor.

<table>
<tr>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/channel-overview-one-clock.png" alt="Globale Übersicht von One Clock mit dem großen One-Clock-Piktogramm und dem Modusnamen." width="256"><br><sub><b>One Clock:</b> eine gemeinsame Konfiguration steuert alle Ausgänge.</sub></td>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/channel-overview-divider-bank.png" alt="Globale Übersicht von Divider Bank mit dem großen Divider-Bank-Piktogramm und dem Modusnamen." width="256"><br><sub><b>Divider Bank:</b> eine Quelle speist die acht festen Teilerausgänge.</sub></td>
</tr>
</table>

Kurzes Drücken kehrt aus einer globalen Übersicht zurück. Langes Drücken öffnet die Einstellungen dieser Topologie.

Halten Sie **TAP TEMPO** und drehen Sie den Encoder. CLOCK öffnet ein horizontales Moduskarussell. Die ausgewählte Funktion bleibt zentriert und ist das einzige Element, das auf invertiertem Hintergrund gezeichnet wird; ihre unmittelbaren Nachbarn bleiben ungerahmt, mit einem Piktogramm und der Beschriftung darunter. Durch Drehen bewegt sich das Band, statt dass eine Hervorhebung durch ein festes 2×3-Kachelraster wandert.

Die aktuelle Reihenfolge des Katalogs ist **One Clock → Divider Bank → Clock → Euclid → Sequencer → Off**. Darstellung und Navigation verwenden diesen Katalog direkt, sodass künftige Kanalmodi hinzugefügt werden können, ohne ein weiteres festes Palettenlayout zu erfinden.

One Clock und Divider Bank ändern die globale Ausgangstopologie. Clock, Euclid, Sequencer und Off wählen die Independent-Topologie für den hervorgehobenen Kanal.

<table>
<tr>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/mode-select-one-clock.png" alt="Horizontales Moduskarussell mit One Clock zentriert und ausgewählt." width="220"><br><sub>One Clock zentriert</sub></td>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/mode-select-euclid.png" alt="Horizontales Moduskarussell mit Euclid zentriert und ausgewählt." width="220"><br><sub>Euclid zentriert</sub></td>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/mode-select-divider-bank.png" alt="Horizontales Moduskarussell mit Divider Bank zentriert und ausgewählt." width="220"><br><sub>Divider Bank zentriert</sub></td>
</tr>
</table>

Das Loslassen von TAP TEMPO verändert die laufende Konfiguration nicht stillschweigend. Weicht die hervorgehobene Funktion von der aktiven Funktion ab, öffnet CLOCK `CHANGE MODE?`, wobei standardmäßig **NO** ausgewählt ist.

![Bestätigungsdialog für den Moduswechsel mit CHANGE MODE? und NO als sicherer Voreinstellung ausgewählt.](https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/mode-change-confirm-no.png)

Nach der Bestätigung öffnet CLOCK das sinnvollste Ziel: Euclid führt zu den Algorithmuseinstellungen, Sequencer zu seinem Editor, One Clock zu den gemeinsamen Einstellungen, Divider Bank zu den Einstellungen der Teilerfamilie, während Clock und Off zur Performance-Ansicht zurückkehren.
