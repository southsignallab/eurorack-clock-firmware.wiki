> [!NOTE]
> This Wiki page is generated from [docs/de/user-guide/19-gate-outputs-and-leds.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/de/user-guide/19-gate-outputs-and-leds.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->
<!-- source: docs/user-guide/19-gate-outputs-and-leds.md @ sha256:6491dc5b2a126b28 -->

# 19 Gate-Ausgänge und LEDs

CLOCK hat acht digitale Gate-/Taktausgänge mit je einer Aktivitäts-LED pro Ausgang. Der Soll-Ausgangspegel beträgt nominell **0 / +5 V** über die HCT-Ausgangsstufe. Die LED folgt demselben logischen Quellereignis, ist aber selbst nicht Teil der Timing-Entscheidung.

Die acht Kanäle bleiben deterministisch, auch wenn sie zum selben musikalischen Zeitpunkt schalten. Der eingebettete Scheduler bestimmt das Gate-Timing; OLED-Darstellung, Menüs und dauerhafte Speicherung erzeugen keine musikalischen Flanken.

### Gate-Länge

Die Gate-Länge wird in Millisekunden gewählt: **1 / 2 / 5 / 10 / 20 / 50 / 100 ms**. Dies ist eine feste angeforderte HIGH-Zeit, keine Einstellung des Tastverhältnisses. Ein Puls dauert höchstens die halbe Zeit bis zum nächsten Einsatz (bei einem Ratchet den halben Ratchet-Abstand), sodass der nächste Einsatz immer erhalten bleibt. Diese Grenze wird in Beats gemessen: Das Gate endet im ersten 50-µs-Schritt, der die halbe Spanne erreicht, und eine Tempoänderung während des Pulses verschiebt sein Ende mit dem Beat. Sequencer-Gates mit Tastverhältnis (25/50/75 %) behalten ihre eigene Grenze. Timing-Anforderungen werden im Scheduler-Zeitschritt von 50 µs aufgelöst.

### LEDs und Diagnose

Die LEDs an der Frontplatte sind Aktivitätsanzeigen für OUT 1–8. Bei der Fehlersuche zeigt `GENERAL SETTINGS → DIAGNOSTICS → OUTPUTS` die acht logischen Zustände der Gate-Quellen unabhängig vom externen Patch. Das hilft, ein Konfigurations- oder Timing-Problem von Verkabelungsfehlern oder vom Verhalten nachgeschalteter Module zu unterscheiden.

CLOCK startet immer in STOP und hält die acht GPIOs der Gate-Quellen während der Initialisierung auf LOW. Die endgültige Hardware hat keine von der MCU gesteuerte gemeinsame Output-Enable-Leitung; der sichere Start wird daher direkt an den Quell-GPIOs sichergestellt.
