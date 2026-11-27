> [!NOTE]
> This Wiki page is generated from [docs/de/SAFETY.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/de/SAFETY.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->
<!-- source: docs/SAFETY.md @ sha256:874738e79c3def61 -->

# Sicherheitshinweise

Diese Hinweise gelten für jedes CLOCK-Modul und für jede Installation und jedes Update der Firmware. Die englische Fassung steht in [`SAFETY.md`](Safety-Notes); sie ist maßgeblich.

- **Versorgen Sie CLOCK nie gleichzeitig über den Eurorack-Bus und über USB.** Schalten Sie das Eurorack-System aus, bevor Sie USB anschließen, und ziehen Sie am besten das Eurorack-Flachbandkabel von CLOCK ab.
- **Schließen Sie ein externes Reset-Signal nie an NRST an.** IN 2 (das RST-Netz) ist ein musikalischer Eingang des Moduls; der Eingang darf nie mit dem NRST-Pin des STM32-Mikrocontrollers verbunden werden.
- **Führen Sie nie einen Full-Chip-Erase aus.** Einstellungen, Presets und Highscores liegen in den internen Flash-Sektoren 1 und 2; ein Full-Chip- oder Mass-Erase löscht sie. Laden Sie Firmware über USB nur mit dem PlatformIO-Upload dieses Repositorys hoch, der `scripts/upload_preserving_persistence.py` ausführt, und flashen Sie nie eine zusammenhängende `firmware.bin`.
- **Die SWD-Verbindung ist ungeschützt.** Legen Sie nie 5 V an einen SWD-Signalpin an.

Schritt-für-Schritt-Anleitung: [Firmware installieren und aktualisieren](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/de/FIRMWARE_UPDATE.md).
