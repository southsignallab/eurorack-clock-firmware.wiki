> [!NOTE]
> This Wiki page is generated from [docs/de/user-guide/24-technical-status-and-specifications.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/de/user-guide/24-technical-status-and-specifications.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->
<!-- source: docs/user-guide/24-technical-status-and-specifications.md @ sha256:f4331f3fca6c6565 -->

# 24 Technischer Stand und Spezifikationen

Die aktuelle Firmware verwendet einen deterministischen **20-kHz-Scheduler**, der einen Zeitschritt von 50 µs ergibt. Die Darstellung der Bedienoberfläche und der I/O-Transport entscheiden nicht über das musikalische Gate-Timing. Das Display ist über SPI angeschlossen, den einzigen Display-Weg der Serienfirmware; PB6/PB7 gehören zum Drehgeber (Encoder), daher baut kein Firmware-Environment ein I2C-Displayprofil. Ein älterer I2C-Transport mit verzögerten, begrenzten Vordergrund-Transaktionen bleibt nur als Regressionspfad im Quellcode. Der physische Encoder verwendet PB6/PB7 im Encoder-Modus von TIM4 des STM32; SYNC/RST bleiben per Interrupt erfasste Eingänge.

Die dauerhafte Speicherung verwendet A/B-Datensätze im internen Flash des STM32. Große Zwischenpuffer der dauerhaften Speicherung sind statisch statt zur Laufzeit auf dem Stack angelegt, der eingebettete Serien-Code ist gegen dynamische Heap-Allokation abgesichert, und der Build enthält eine Prüfung der Stack-Frames des Serien-Codes.

Diese Schutzmaßnahmen in der Software ersetzen keine physische Validierung. Repräsentative Hardware braucht weiterhin Nachweise mit Oszilloskop bzw. Logikanalysator für Gate-Jitter und Pulsbreiten, das Verhalten bei Start und Reset, das Verhalten der Komparatoren an SYNC/RST, das Timing der EXTI-Erfassung und den Belastungstest des SPI-Displays. Die I2C-Displaytests (HIL-DISP-001, -003 und -004) sind als nicht anwendbar markiert, weil kein Firmware-Environment ein I2C-Displayprofil baut. Bis 1.5.0 werden diese Nachweise verfolgt, blockieren aber den automatisierten Release-Build nicht. Siehe [`HIL_TEST_PLAN.md`](HIL-Qualification).

### Lizenzierung

Der Firmware-Quellcode steht unter der **PolyForm Noncommercial License 1.0.0**. Der Required Notice lautet `Required Notice: Copyright © 2026 Axel Napolitano.` Siehe [`LICENSE.md`](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/LICENSE.md), [`NOTICE.txt`](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/NOTICE.txt) und [`docs/LICENSING.md`](Licensing). Das Publikationshandbuch und die Grafiken der Dokumentation stehen unter der Dokumentationslizenz, die in [`manual-source/LICENSE.md`](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/LICENSE.md) beschrieben ist. Komponenten Dritter behalten ihre Upstream-Lizenzen und -Hinweise.
