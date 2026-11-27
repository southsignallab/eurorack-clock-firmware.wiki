> [!NOTE]
> This Wiki page is generated from [docs/de/user-guide/01-start-here.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/de/user-guide/01-start-here.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->
<!-- source: docs/user-guide/01-start-here.md @ sha256:63a73a1ebdbd0881 -->

# 1 Hier beginnen

CLOCK ist ein Eurorack-Mastertaktgeber, Rhythmusgenerator und Gate-Sequencer mit 10 HP und acht Ausgängen. Alle Ausgänge teilen sich eine deterministische Master-Zeitachse, doch Sie können diese Zeitachse auf drei verschiedene Arten nutzen:

- **One Clock** — eine gemeinsame Taktkonfiguration steuert alle acht Ausgänge. Das ist die Werkstopologie.
- **Independent** — jeder Ausgang läuft unabhängig als Clock, Euclid, Sequencer oder Off.
- **Divider Bank** — eine gemeinsame Quelle erzeugt acht feste Teilungen aus einer wählbaren Familie.

![Diagramm der drei Ausgangstopologien von CLOCK: One Clock, Independent und Divider Bank.](https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/operating-modes.svg)

Die wichtige Designentscheidung ist, dass Independent **nicht** acht voneinander unabhängige, frei laufende Takte bedeutet. Clock-, Euclid- und Sequencer-Kanäle bleiben an dieselbe Master-Zeitachse gebunden, sodass Ratenänderungen, Resets und gemischte rhythmische Funktionen musikalisch zueinander in Beziehung bleiben können.

### Produktgrenze

CLOCK ist bewusst ein achtkanaliges **digitales Instrument für Timing, Gates und Trigger**. Hardware Rev 1 (die erste Hardwaregeneration; ihre aktuelle Platinenrevision ist Rev D) stellt zwei mit LM393 aufbereitete digitale Komparatoreingänge an den physischen Netzen SYNC/PA8 und RST/PA9 bereit. Die Firmware kann (seit 1.1.0) ihre musikalischen Rollen global zuweisen, macht sie dadurch aber nicht zu allgemeinen Parameter-CV-Eingängen; analoge CV-/Modulationsausgänge und eine allgemeine Modulationsmatrix bleiben außerhalb des Umfangs.

Diese Grenze schützt sowohl die Signalqualität als auch die Nachbaubarkeit im Selbstbau. Ein hochwertiger achtkanaliger analoger Modulationsausgangspfad würde eine achtkanalige Lösung der 16-Bit-DAC-Klasse und zusätzlich zwei Ausgangsstufen mit Vierfach-Operationsverstärkern erfordern; eine 12-Bit-Umsetzung der MCP-Klasse gilt für diese Produktausrichtung nicht als akzeptabler Qualitätskompromiss. Das Projekt schätzt derzeit rund 30–40 EUR zusätzliche BOM-Kosten, noch vor dem zusätzlichen Aufwand für Fine-Pitch-SMD-Bestückung, Leiterplatte, Kalibrierung, Validierung und Dokumentation. Allgemeine Parameter-CV-Eingänge würden außerdem zusätzliche analoge Eingangsstufen, Leitungsführung und Ein-/Ausgänge an der Frontplatte erfordern.

Das ist daher **keine fehlende V1-Funktion**. CLOCK konzentriert sich auf das, was acht digitale Ereignisausgänge gut können: kohärente Takte, euklidische Rhythmen, Gate-Sequenzen, Verhältnisse, Phase, Wahrscheinlichkeit, Reset-Semantik und robuste Synchronisation. Spätere Firmware kann tiefere interne Beziehungen zwischen Ereignissen hinzufügen, ohne ein analoges Modulationssubsystem zu benötigen.

Zur eingefrorenen Grenze für V1 und die Zeit nach 1.0 siehe [`ROADMAP.md`](Roadmap).
