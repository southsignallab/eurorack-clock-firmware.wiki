> [!NOTE]
> This Wiki page is generated from [docs/de/user-guide/23-firmware-installation-and-updates.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/de/user-guide/23-firmware-installation-and-updates.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->
<!-- source: docs/user-guide/23-firmware-installation-and-updates.md @ sha256:536f48c633e63136 -->

# 23 Firmware-Installation und Firmware-Updates

CLOCK unterstützt zwei Wege zum Programmieren der Firmware: **ST-LINK / SWD** für die Erstinstallation, die Wiederherstellung und das Debugging sowie **USB DFU über PlatformIO** für routinemäßige Updates.

> [!CAUTION]
> **Schalten Sie das Eurorack-System aus, bevor Sie USB anschließen, und ziehen Sie möglichst das Eurorack-Flachbandkabel von CLOCK ab. Versorgen Sie CLOCK nie gleichzeitig über USB und den Eurorack-Bus.** Nach einem USB-Update kann das Modul direkt über USB gestartet und Display und Bedienelemente können getestet werden, während das Eurorack-Kabel abgezogen bleibt.

Für ein routinemäßiges Update rufen Sie mit BOOT0/RESET den DFU-Bootloader im Systemspeicher des STM32 auf und führen das passende Release-Environment aus, zum Beispiel:

```bash
pio run -e release_default -t upload
```

Das Upload-Hilfsprogramm des Projekts schreibt den Anwendungsbereich und den Bereich der Vektortabelle getrennt und bewahrt die Flash-Sektoren 1 und 2, die Einstellungen, Presets und Arcade-Highscores enthalten. Ersetzen Sie den unterstützten Update-Weg nicht durch eine flache, zusammenhängende `firmware.bin`.

Die vollständige Schritt-für-Schritt-Anleitung, einschließlich ST-LINK-Verdrahtung, STM32CubeProgrammer, alternativer Easter-Egg-Varianten, Links zur Installation von PlatformIO, Tests nur über USB nach dem Update und Fehlersuche, wird in [`FIRMWARE_UPDATE.md`](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/de/FIRMWARE_UPDATE.md) gepflegt.
