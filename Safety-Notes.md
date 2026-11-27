> [!NOTE]
> This Wiki page is generated from [docs/SAFETY.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/SAFETY.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->

# Safety notes

These notes apply to every CLOCK module and to every firmware installation or update. A German version is in [`de/SAFETY.md`](Safety-Notes-DE).

- **Never power CLOCK from the Eurorack bus and USB at the same time.** Before you connect USB, switch the Eurorack system off and preferably unplug CLOCK's Eurorack ribbon cable.
- **Never connect an external reset signal to NRST.** IN 2 (the RST net) is a musical input of the module; it must never be wired to the NRST pin of the STM32 microcontroller.
- **Never run a full-chip erase.** Settings, presets and high scores live in internal Flash sectors 1 and 2; a full-chip or mass erase destroys them. Upload over USB only with the PlatformIO upload of this repository, which runs `scripts/upload_preserving_persistence.py`, and never flash a flat `firmware.bin`.
- **The SWD connection is unprotected.** Never apply 5 V to an SWD signal pin.

Step-by-step instructions: [Firmware installation and updates](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/FIRMWARE_UPDATE.md).
