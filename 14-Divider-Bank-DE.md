> [!NOTE]
> This Wiki page is generated from [docs/de/user-guide/14-divider-bank.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/de/user-guide/14-divider-bank.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->
<!-- source: docs/user-guide/14-divider-bank.md @ sha256:e5787c9ff737aab4 -->

# 14 Divider Bank

Divider Bank ist absichtlich einfach: Wählen Sie eine Teilerfamilie und eine gemeinsame Gate-Länge und verkabeln Sie dann die acht Ausgänge.

![Performance-Ansicht der Divider Bank in der Familie PRIME mit acht kompakten Ausgangsfeldern unter der zentrierten BPM-Anzeige, mit ×1 gefolgt von den gewählten festen Primzahlteilungen.](https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/performance-divider-bank-play.png)

| Familie | OUT 1–8 |
| --- | --- |
| `POW2` | ×1, ÷2, ÷4, ÷8, ÷16, ÷32, ÷64, ÷128 |
| `INTEGER` | ×1, ÷2, ÷3, ÷4, ÷5, ÷6, ÷7, ÷8 |
| `PRIME` | ×1, ÷2, ÷3, ÷5, ÷7, ÷11, ÷13, ÷17 |

In dieser Topologie gibt es keine vorgetäuschten Einstellungen je Kanal, weil die Ausgänge absichtlich aus einer gemeinsamen Teilerquelle abgeleitet werden.
