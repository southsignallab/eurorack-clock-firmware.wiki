> [!NOTE]
> This Wiki page is generated from [docs/de/user-guide/20-hidden-boot-features.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/de/user-guide/20-hidden-boot-features.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->
<!-- source: docs/user-guide/20-hidden-boot-features.md @ sha256:a1323dcacc34f967 -->

# 20 Versteckte Startfunktionen

Halten Sie den Drehgeber (Encoder) vom Einschalten an ununterbrochen gedrückt, bis der Startbildschirm abgeschlossen ist, um das zur Übersetzungszeit ausgewählte Easter Egg aufzurufen. `CLOCK_EASTER_EGG` wählt eine von fünf Implementierungen; der ausgelieferte bzw. Standard-Build wählt **BEATKNECHT**.

Die vier Spiele mit Rangliste — **Pixel Raid, Formula 1, Breakout und Egg Journey** — teilen denselben Präsentationsablauf: spielspezifisches Intro, Spielverlauf, optionale Eingabe von drei Initialen bei einer qualifizierenden Punktzahl und eine scrollbare Top 100. Ein langes Halten des Encoders kehrt in den normalen Ablauf der Firmware zurück.

<table>
<tr>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/pixel-raid-intro.png" alt="Retro-Intro von Pixel Raid mit seinem spielspezifischen Pixelmotiv und Laufschrift." width="220"><br><sub>Pixel Raid — Arcade-Shooter mit Rangliste</sub></td>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/formula-1-intro.png" alt="Retro-Intro von Formula 1 mit seinem spielspezifischen Pixelmotiv und Laufschrift." width="220"><br><sub>Formula 1 — Rennspiel mit Rangliste</sub></td>
</tr>
<tr>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/breakout-intro.png" alt="Retro-Intro von Breakout mit seinem spielspezifischen Pixelmotiv und Laufschrift." width="220"><br><sub>Breakout — Mauersteinspiel mit Rangliste</sub></td>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/egg-journey-intro.png" alt="Retro-Intro von Egg Journey mit seinem spielspezifischen Pixelmotiv und Laufschrift." width="220"><br><sub>Egg Journey — Mond-Runner mit Rangliste</sub></td>
</tr>
<tr>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/beatknecht-intro.png" alt="Retro-Intro von BEATKNECHT, angezeigt bevor das achtkanalige Rhythmuswerkzeug startet." width="220"><br><sub>BEATKNECHT — achtkanaliges Rhythmuswerkzeug</sub></td>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/arcade-top-100.png" alt="Gemeinsame scrollbare Top-100-Darstellung der vier Arcade-Spiele mit Rangliste." width="220"><br><sub>Top 100 — gemeinsame Rangliste</sub></td>
</tr>
</table>

- **Pixel Raid** — der Encoder bewegt die Kanone; TAP TEMPO feuert. Der Durchgang endet, wenn das letzte Leben verloren ist oder die Invasoren die Linie der Kanone erreichen.
- **Formula 1** — der Encoder lenkt durch wechselnde Streckenführung und Verkehr; drei Unfälle beenden den Durchgang.
- **Breakout** — der Encoder bewegt den Schläger; TAP TEMPO schießt den wartenden Ball ab; der Durchgang hat drei Leben, gewertet werden Steine bzw. geräumte Spielfelder.
- **Egg Journey** — der Encoder verschiebt das Ei innerhalb der scrollenden Mondlandschaft; TAP TEMPO springt; Krater und Asteroiden kosten eines von drei Leben.
- **BEATKNECHT** — kein Spiel mit Rangliste. **START/PAUSE** startet und pausiert den Rhythmus, **STOP/BACK** stoppt ihn und setzt das Pattern auf Schritt 1 zurück, TAP TEMPO schaltet durch kuratierte, eintaktige Rhythmusstile, und der Encoder ändert das BPM. Die Schritte folgen exakt dem eingestellten Tempo; sie driften nicht, wenn die Schrittlänge keine ganze Zahl von Millisekunden ist. OUT 1–8 geben absichtlich die acht angezeigten Gate-Patterns aus. Pause setzt jedes Gate auf LOW und bewahrt dabei das verbleibende Schrittintervall; START setzt an genau diesem Punkt fort. STOP schaltet zusätzlich alle Gate-Quell-GPIOs stumm, bis PLAY erneut gedrückt wird. Ein langes Drücken des Encoders öffnet die Bestätigung **EXIT GAME? / NO / YES**, statt das Spiel sofort zu verlassen. NO kehrt in exakt den vorherigen Transportzustand zurück; lief der Rhythmus, setzt er an der bewahrten Phase fort. YES stoppt den Rhythmus, setzt alle Gates auf LOW, hält die Gate-Ausgabe stummgeschaltet und kehrt zur normalen Clock-Firmware zurück.

Nachdem ein Easter Egg mit Rangliste mindestens einmal gestartet wurde, erhält die oberste Ebene der Einstellungen den Eintrag **HI-SCORES / CLEAR**. Vorher ist der Eintrag ausgeblendet, und für BEATKNECHT wird er nicht angezeigt. Das Löschen verwendet eine abgesicherte Bestätigung **NO / YES**, stoppt den Transport, bevor der Flash beschrieben wird, löscht die vollständige Top 100 des ausgewählten Spiels mit Rangliste und lässt den Menüeintrag für spätere Rücksetzungen verfügbar.

<table>
<tr>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/formula-1-crash.png" alt="Unfallbild von Formula 1 mit dem sichtbaren Kollisionsblitz, der während der Erholung gezeigt wird." width="220"><br><sub>Formula 1 — Erholung nach einem Unfall</sub></td>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/breakout-modifier.png" alt="Actionbild von Breakout mit vergrößertem Schläger und einem fallenden Geschwindigkeitsmodifikator." width="220"><br><sub>Breakout — Modifikator</sub></td>
</tr>
<tr>
<td align="center"><img src="https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/egg-journey.png" alt="Spielbild von Egg Journey mit dem springenden Ei, Mondgelände und einem herannahenden Asteroiden." width="220"><br><sub>Egg Journey — Spielverlauf</sub></td>
<td align="center"><sub><b>Verwaltung der Rangliste</b><br>Nachdem ein Easter Egg mit Rangliste einmal gestartet wurde, bieten die Einstellungen die abgesicherte Aktion HI-SCORES / CLEAR an.</sub></td>
</tr>
</table>

Pixel Raid, Formula 1, Breakout und Egg Journey halten alle Gate-Quell-GPIOs stummgeschaltet. BEATKNECHT ist die bewusste Ausnahme: Sein Intro wird mit PLAY gestartet, es lässt Gate-HIGH-Anforderungen nur zu, solange der Transport im Zustand PLAYING ist, steuert die Rhythmus-Gates an, setzt bei PAUSE alle Kanäle auf LOW und setzt bei STOP oder bestätigtem Verlassen alle Kanäle auf LOW und schaltet zusätzlich die Gate-Ausgabe stumm. Auch das Öffnen der Bestätigung zum Verlassen schaltet die Gates stumm; ein Abbruch stellt den vorherigen Zustand PLAY/PAUSE/STOP wieder her. Die normale Firmware setzt im Zustand STOP fort.
