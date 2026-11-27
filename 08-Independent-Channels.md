> [!NOTE]
> This Wiki page is generated from [docs/user-guide/08-independent-channels.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/user-guide/08-independent-channels.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->

# 8 Independent channels

Independent topology gives each of the eight outputs its own generator and timing/output state. Each channel can be `CLOCK`, `EUCLID`, `SEQ`, or `OFF`; channels continue to share the same deterministic master timeline rather than becoming eight unrelated free-running clocks.

Use the channel overview to select an output, then open its settings. Generator pages define the pattern itself; the shared **TIMING** and **OUTPUT** pages define when eligible events occur and what the resulting gate does.

| Shared control | Meaning |
| --- | --- |
| `DIV/MULT / POLY N / POLY D` | Integer or exact rational relation to the master timeline. The fastest combinations stop where an event at 999 BPM would be shorter than 100 µs (see below). |
| `SWING` | 0–50% alternating timing displacement. |
| `GROOVE` | Factory/Custom deterministic microtiming with Amount and Rotate. |
| `PROB` | Chance that an eligible event emits a physical gate. |
| `GATE` | Fixed 1 / 2 / 5 / 10 / 20 / 50 / 100 ms HIGH time. |
| `PHASE` | 0–99% offset against the common timeline. |
| `RESET` | `GLOBAL` re-anchors on global reset; `FREE` keeps the local cycle relationship. |
| `MUTE` | Suppresses output without discarding the generator state. |

### Fastest rates

At the highest tempo of 999 BPM no output may be asked for an event shorter than 100 µs (two steps of the 50 µs timing service). The rate controls therefore stop at the last allowed value: DIV/MULT and POLY N do not turn further up, POLY D does not turn further down, and no other value changes. The same stop applies to the settings that make an existing rate faster: on CLOCK the local note value does not turn further towards shorter notes, and the mode selector does not accept CLOCK, EUCLID or SEQ for a channel whose current rate would then be too fast (the carousel stays open, nothing changes); lower the rate first. Every such stop shows **RATE TOO FAST** in the title row for 1.5 seconds; the controls stay usable. Only fast multiplications are affected: on EUCLID and SEQ, which count sixteenths, from x12 with POLY N 13; on CLOCK only with the local note value 8 (from x24) or 16 (from x12). Note values 1, 2 and 4 and every division allow every combination. A preset or the saved state that contains such a combination loads with DIV/MULT lowered to the fastest allowed value; the stored preset itself stays unchanged until you save.

Several outputs at or near the fastest allowed rate at the same time can still ask for more than the timing service can calculate. CLOCK then keeps the controls, the display and the inputs working: when the timing service leaves the rest of the firmware less than a tenth of the time, the outputs pause briefly (all LOW, no new pulses), **RATE TOO FAST** appears, also as a banner on the Performance screen, and playback continues where it stopped. While the load lasts this repeats, so the outputs play in short bursts and fall behind the tempo; lower the rate or switch outputs off to end it. STOP, the encoder and SYNC/RESET stay usable throughout.

The dedicated [Clock](09-Clock-Mode), [Euclid](10-Euclid-Mode), and [Sequencer](11-Sequencer-Mode) chapters describe the generator-specific pages.
