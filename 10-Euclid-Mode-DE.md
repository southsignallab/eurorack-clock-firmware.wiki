> [!NOTE]
> This Wiki page is generated from [docs/de/user-guide/10-euclid-mode.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/de/user-guide/10-euclid-mode.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->
<!-- source: docs/user-guide/10-euclid-mode.md @ sha256:5f6a6599a3c3a120 -->

# 10 Euclid-Modus

Ein Euclid-Kanal verteilt eine gewählte Anzahl von Treffern so gleichmäßig wie möglich über einen Zyklus.

- **STEPS** — 1–64
- **HITS** — 0–STEPS
- **ROTATE** — zyklische Rotation von 0 bis STEPS−1

Das gemeinsame Kanal-Timing — Rate, Swing, Groove, Wahrscheinlichkeit, Gate-Länge, Phase, Reset-Verhalten und Mute — bleibt außerhalb der Euclid-Algorithmusseite.

Bei `×1` schreitet Euclid auf einem **Sechzehntelraster** fort. Im 4/4-Takt umfassen 16 Schritte daher genau einen Takt. Die Kanalrate skaliert dieses Schrittraster; `×1` bedeutet nicht einen Euclid-Schritt pro Viertelnote.

Ein einfaches Pattern mit 16 Schritten und 4 Treffern ergibt vier gleichmäßig verteilte Treffer. Die Rotation verschiebt das Pattern gegenüber der gemeinsamen Zeitachse, ohne die Trefferzahl zu verändern.
