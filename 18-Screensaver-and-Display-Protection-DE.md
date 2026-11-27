> [!NOTE]
> This Wiki page is generated from [docs/de/user-guide/18-screensaver-display-protection.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/de/user-guide/18-screensaver-display-protection.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->
<!-- source: docs/user-guide/18-screensaver-display-protection.md @ sha256:85de61f039bba2b2 -->

# 18 Bildschirmschoner und Displayschutz

`SETTINGS → GENERAL SETTINGS → HARDWARE` enthält die beiden dauerhaft gespeicherten Installationseinstellungen:

- **ENCODER DIR** — `NORMAL / REVERSED`. `REVERSED` kehrt die für Sie sichtbare Drehrichtung nach der Quadraturdekodierung um; die Wiederherstellung der Rastung, die Prellbehandlung und die Fast-Turn-Pufferung bleiben unverändert.
- **ORIENTATION** — `0 DEG / 180 DEG`. Die Firmware dreht den gesamten 128×64-Übertragungs-Framebuffer, bevor sie ihn an das OLED sendet, sodass Startbildschirm, Einstellungen, Bildschirmschoner und Easter Eggs lesbar bleiben, wenn das Modul kopfüber eingebaut ist. Der Controller selbst bleibt in der bewährten Scan-Ausrichtung `A1/C8`; das vermeidet die gespiegelte Textdarstellung, die bei einer Drehung per Controller-Remap auf austauschbaren SSD1306/SSD1315-Modulen beobachtet wurde.

<p align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/settings-hardware.png" alt="Einstellungsseite HARDWARE mit der Drehrichtung des Drehgebers (Encoder) und der Displayausrichtung." width="220"><br><sub>Gerätebezogene Hardwareeinstellungen</sub></p>

Beide Einstellungen wirken sofort und bleiben beim Aus- und Wiedereinschalten erhalten. Sie sind gerätebezogen: Das Laden eines benannten Presets oder das Anwenden einer Werksvorlage ändert sie nicht. Die Werkseinstellungen sind `NORMAL` und `0 DEG`.

### Hardwarediagnose

Öffnen Sie `SETTINGS → GENERAL SETTINGS → DIAGNOSTICS` für eine Live-Ansicht der digitalen Signale. `INPUTS` zeigt die beiden aufbereiteten Komparatorpegel als mittig angeordnete Anzeigen `INPUT 1` und `INPUT 2`, unabhängig von den ihnen aktuell zugewiesenen musikalischen Rollen. `OUTPUTS` zeigt die Kanäle 1–8 als 4×2-Raster rechteckiger Anzeigen. Ein inaktives Signal erscheint als umrandetes Rechteck; ein aktives Signal wird gefüllt dargestellt, mit invertierter Beschriftung.

Die Eingangsseite meldet die digitalen Komparatorpegel, die die MCU sieht; die Ausgangsseite meldet die digitalen Quellpegel, die die Firmware tatsächlich auf die acht GPIOs der Gate-Ausgänge schreibt. Die aktuelle Hardware bietet an diesen Punkten keine ADC-Spannungsmessung, daher zeigt die Diagnose bewusst keine abgeleiteten Spannungswerte an.

Der Displayschutz ist nur aktiv, solange der Transport auf STOP steht; die Zeiten laufen ab dem STOP oder ab der letzten Aktivität, je nachdem, was später war. Die Werkszeiten sind:

- Bildschirmschoner nach 2 Minuten;
- Abdunkeln nach 5 Minuten;
- OLED aus nach 10 Minuten.

Die eingestellte Reihenfolge ist auf `START <= DIM <= OFF` beschränkt. `OFF` schaltet die Animation ab, nicht aber die späteren Schutzstufen Abdunkeln und Panel-Abschaltung.

Als Aktivität, die die Timer neu startet, gilt:

- jedes Bedienelement an der Frontplatte: Drehen und Drücken des Drehgebers, START/PAUSE, TAP TEMPO, STOP/BACK;
- ein START-, STOP-, RESTART- oder RUN-Befehl an einem Eingang, dem diese Rolle zugewiesen ist.

Ein Takt an SYNC, ein RESET-Trigger, TAP an einem Eingang und ein auf `OFF` gestellter Eingang zählen nicht; so funktioniert der Displayschutz auch in STOP, während ein Mastertakt weiterläuft.

Solange das OLED ausgeschaltet ist, weckt ein Bedienelement es nur auf, mit Ausnahme der Transporttasten:

- Drehen oder Drücken des Drehgebers, TAP TEMPO und BACK in einem Menü wecken das Display und bewirken sonst nichts; auch das Loslassen dieses Tastendrucks wird ignoriert;
- START/PAUSE und STOP wirken sofort und wecken das Display;
- ein START- oder STOP-Befehl an einem Eingang weckt das Display und wird ausgeführt.

Während der Bildschirmschoner-Animation und solange das Display abgedunkelt ist, wirkt jedes Bedienelement wie gewohnt.

Vier zusätzliche Darstellungsmodi stehen zur Verfügung: **MAKE MUSIC** baut `MAKE·MUSIC·NOT·WAR` Zeichen für Zeichen auf und setzt sich Zeile für Zeile fort; **LABYRINTH** erzeugt und zeichnet wiederholt ein zufälliges perfektes Labyrinth; **STARFIELD** scrollt drei Parallax-Tiefenebenen; und **FIREWORKS** startet eine Pixelrakete von wechselnden Positionen, bevor sie im oberen Bildschirmbereich zerplatzt.

![Einstellungsseite für den Bildschirmschoner mit der gewählten Animation und den Zeitwerten für Start, Abdunkeln und OLED-Abschaltung im STOP-Modus.](https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/settings-screensaver.png)

<table>
<tr>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/screensaver-clock.png" alt="Bildschirmschoner CLOCK mit acht unabhängig phasenverschobenen digitalen Spuren im Oszilloskop-Stil." width="220"><br><sub>CLOCK — acht phasenverschobene digitale Spuren</sub></td>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/screensaver-plug.png" alt="Bildschirmschoner PLUG mit einer gedämpft gezupften Saite zwischen festen Endpunkten." width="220"><br><sub>PLUG — gedämpft gezupfte Saite</sub></td>
</tr>
<tr>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/screensaver-heartbeat.png" alt="Bildschirmschoner HEARTBEAT mit dem animierten Herzschlag." width="220"><br><sub>HEARTBEAT — animierter Puls</sub></td>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/screensaver-acid.png" alt="Bildschirmschoner ACID mit dem rotierenden, von der Schwerkraft getriebenen springenden Smiley." width="220"><br><sub>ACID — Physik eines springenden Smileys</sub></td>
</tr>
<tr>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/screensaver-spectrum.png" alt="Bildschirmschoner SPECTRUM mit synthetischen segmentierten Spektrumbalken und Spitzenwertmarken." width="220"><br><sub>SPECTRUM — 16-Band-Spektrum mit Spitzenwerten</sub></td>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/screensaver-field.png" alt="Bildschirmschoner FIELD mit dichten, bewegten monochromen Konturlinien eines Skalarfelds." width="220"><br><sub>FIELD — bewegtes Metaball-Feld</sub></td>
</tr>
<tr>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/screensaver-blox.png" alt="Bildschirmschoner BLOX mit fallenden, aus Dreiecken aufgebauten Körpern, die sich auf dem Display ansammeln." width="220"><br><sub>BLOX — fallende geometrische Körper</sub></td>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/screensaver-matrix.png" alt="Bildschirmschoner MATRIX mit eigenem monochromem, prozedural erzeugtem digitalem Regen." width="220"><br><sub>MATRIX — prozeduraler digitaler Regen</sub></td>
</tr>
<tr>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/screensaver-cube-cover.png" alt="Bildschirmschoner CUBE COVER, der das OLED mit kleinen Würfelkacheln füllt." width="220"><br><sub>CUBE COVER — gekachelte Würfelfüllung</sub></td>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/screensaver-fractal.png" alt="Bildschirmschoner FRACTAL, der nach und nach einen ausgewählten Ausschnitt eines Barnsley-Farns aufdeckt." width="220"><br><sub>FRACTAL — schrittweise aufgedeckter Farn</sub></td>
</tr>
<tr>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/screensaver-orbit.png" alt="Bildschirmschoner ORBIT mit der spärlichen animierten Orbitaldarstellung." width="220"><br><sub>ORBIT — spärliche Orbitalbewegung</sub></td>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/screensaver-make-music.png" alt="Bildschirmschoner MAKE MUSIC, der den Textstrom MAKE MUSIC NOT WAR mit Mittelpunkten als Trennzeichen nach und nach aufbaut." width="220"><br><sub>MAKE MUSIC — schrittweise aufgebauter Textstrom</sub></td>
</tr>
<tr>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/screensaver-labyrinth.png" alt="Bildschirmschoner LABYRINTH mit einem erzeugten perfekten Labyrinth." width="220"><br><sub>LABYRINTH — erzeugtes Labyrinth</sub></td>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/screensaver-starfield.png" alt="Bildschirmschoner STARFIELD mit drei Ebenen von Parallax-Sternen." width="220"><br><sub>STARFIELD — Parallaxe in drei Tiefen</sub></td>
</tr>
<tr>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/screensaver-fireworks.png" alt="Bildschirmschoner FIREWORKS mit einer Pixelexplosion im oberen Bildschirmbereich." width="220"><br><sub>FIREWORKS — Pixelrakete und Explosion</sub></td>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/power-off.png" alt="Displayschutzzustand OLED OFF mit leerem Panel." width="220"><br><sub>OLED OFF — letzte Stufe des Displayschutzes</sub></td>
</tr>
</table>
