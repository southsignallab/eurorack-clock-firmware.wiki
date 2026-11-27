> [!NOTE]
> This Wiki page is generated from [docs/TIMING.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/TIMING.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->

# South Signal Lab CLOCK Timing Contract

This document defines the firmware timing boundary. It distinguishes hard real-time musical behavior from foreground work such as display rendering, persistence, and menu handling.

## Hard real-time layer

CLOCK currently uses TIM3 as a **20 kHz scheduler interrupt**. One scheduler quantum is therefore **50 µs**. Gate scheduling, pulse termination, phase progression, external-sync consumption, and external-reset semantics execute from this scheduler path rather than from the foreground application loop.

The target interrupt hierarchy is deliberately asymmetric:

<!-- generated:interrupt-priorities begin (scripts/generate_reference_tables.py) -->
| Layer | Target priority | Responsibility |
| --- | ---: | --- |
| TIM3 scheduler | 0 | gate edges, pulse termination, phase, SYNC/RST consumption |
| GPIO EXTI | 4 | conditioned SYNC/RST edge capture |
| Foreground | n/a | UI, rendering, display service, persistence scheduling |
<!-- generated:interrupt-priorities end -->

STM32 NVIC priorities use lower numbers for higher preemption priority. The scheduler therefore remains able to preempt display and input-service activity.

The current scheduler is service-tick based rather than final output-compare scheduling. Consequently the software timing quantization is 50 µs. A future compare-event scheduler may tighten that bound without changing the application timing contract.

### Timing constants

The priorities above and the constants below are generated from the code.

<!-- generated:timing-constants begin (scripts/generate_reference_tables.py) -->
| Quantity | Value | Constant in `src/config.h` |
| --- | --- | --- |
| Scheduler interrupt rate (TIM3) | 20 kHz | `kSchedulerFrequencyHz` |
| Scheduler quantum | 50 µs | `kSchedulerTickUs` |
| Ticks caught up in one interrupt, at most | 8 (400 µs) | `kMaximumSchedulerCatchUpTicks` |
| Scheduler interrupt, worst case (internal budget) | 20 µs | `kSchedulerIsrBudgetUs` |
| Foreground interrupt lock (internal budget) | 10 µs | `kInterruptLockBudgetUs` |
| Firmware share of the input timestamp jitter, at most | 30 µs | `kInputTimestampJitterBudgetUs` |
| Grid switch point after a change (provisional) | 3200 µs (64 ticks) | `kSwitchPointGuardUs`, `kSwitchPointGuardTicks` |
| Display refresh interval, at least | 30 ms | `kDisplayRefreshMinimumMs` |
| Display SPI clock request (ceiling) | 1 MHz | `kDisplaySpiFrequencyHz` |
| Encoder long press | 650 ms | `kEncoderLongPressMs` |
| TAP interval accepted | 60–60000 ms | `kTapMinimumIntervalMs`, `kTapMaximumIntervalMs` |
| Persistence quiet period after a change | 3000 ms | `kPersistenceCommitDelayMs` |
| Persistence latency from the first unsaved change, at most | 30000 ms | `kPersistenceMaximumLatencyMs` |
| Persistence retries after a failed commit | 6, first after 1000 ms, doubling | `kPersistenceRetryCount`, `kPersistenceRetryInitialMs` |
<!-- generated:timing-constants end -->

### Gate output: one register write per tick

All gate edges of one scheduler tick are staged and written with **one GPIOB `BSRR` access**, so edges that the engine places in the same tick leave the MCU pins together. Each output keeps the position of its next event and of the event after it, so the tick only compares the master position with planned positions before the write; gate length, ratchets, tie and the position of the new event after the next are planned after the write. So is the hit of the new next event: pattern, mute, probability, Sequencer 2.0 expression and tie are decided one event ahead, after the write, in a restart and in every preparation of a change. The event consumes the drawn random sample only when it fires, so a change before it decides again with the same sample, and the random sequence is the same as with a decision at the event. The base grid of that position advances by a precomputed quotient and remainder per event (`core::RationalGridCursor`), bit-identical to the closed form; the closed form seeds it in the foreground on a reschedule or a configuration change. Phase, swing, groove and the humanize limit come from a per-output timing plan that the foreground builds with the configuration (`engine::ChannelTimingPlan`); master advance and tick size come from a tempo plan (`engine::TempoPlan`), which the foreground publishes for the manual tempo and the scheduler computes for the external tempo. Planning an event, its gate length, ratchets and tie, and a restart need no 64-bit division in the scheduler interrupt. Neither does the SYNC service in the same interrupt: it compares a measured period with bounds computed when PPQN or the tempo range change, converts the period to a tempo with 32-bit divisions, and skips its edge roles in a tick without a queued input edge. A channel never appears in the set and the reset mask of the same write. (RM0368 Rev 6, 8.3.5 and 8.4.7: if both bits of one line are set, setting wins; the firmware never relies on that.) Foreground changes only ever lower gates and write at once, inside the interrupt lock that guards them.

Because one write cannot carry a fall and a rise of the same channel, a HIGH gate **ends one tick before its next rising edge** (next event or ratchet). Only when a reschedule in the same tick leaves no LOW tick does the rising edge move by one tick (50 µs). Tie continues the gate by design.

### Tick catch-up from TIM5

TIM3 and TIM5 count the same 1 MHz timer clock. Each scheduler interrupt computes the TIM5 timestamp of its TIM3 update (TIM5 minus the TIM3 counter) and advances the master timeline by the number of whole ticks since the previous update, rounded to the nearest tick. Updates that merged while interrupts were locked are therefore **caught up instead of lost**; the tempo stays exact. Events that fall into caught-up ticks fire in that interrupt, once each and in order. The count uses unsigned differences, so the TIM5 wrap at 2^32 µs is exact, and subtraction instead of division, so the work is bounded.

At most `kMaximumSchedulerCatchUpTicks` (8 ticks, 400 µs) are caught up in one interrupt; this matches the per-channel event bound of one tick. A longer stall drops the excess ticks rather than bursting events. Only a stall far beyond any interrupt lock reaches the bound, for example a Flash erase, which never runs while the engine plays.

### Load shedding under sustained overload (W-451)

Several outputs at the fastest permitted rate can need more than every tick of CPU time; the scheduler interrupt then tail-chains, and the foreground, SysTick and the EXTI capture of INPUT 1/2 get no time (F-109, calculated). Until the two-level scheduler (D-25) the scheduler protects the foreground (D-27 E2):

- **Measurement:** the interrupt takes the TIM5 time of the TIM3 update it serves (TIM5 minus the TIM3 counter, as for the tick count) and reads TIM5 again after its gate write (`ClockEngine::finishSchedulerQuantumFromIsr()`). The time from one interrupt's end to the next update belongs to the foreground and the lower-priority interrupts; entry latency and the handler prologue count as busy, an update during the previous interrupt adds nothing. Over each window of `kSchedulerLoadWindowUs` (10 ms, decided, D-27 O1) the share is compared with `kSchedulerMinimumForegroundPercent` (10 %) using 64-bit products, no division; only while the engine plays.
- **Shedding:** below the share an episode starts. Each following tick counts as held: the master position does not advance (like a dropped tick, so the time base stays consistent and falls behind the wall clock), every gate goes LOW in that tick's single gate write, ties end, and no event fires. Planned events keep their positions and play after the release, one by one.
- **Release:** the foreground reads the episode counter at the start of its pass, shows `RATE TOO FAST` (on the Performance screen as a banner) and releases the episode at the end of the same pass (`ClockEngine::releaseLoadShedding()`, one aligned 32-bit store under a short lock; it publishes no other data). The next interrupt ends the episode and starts a new window. Under lasting load the cycle repeats.
- **Counters** in every build (`ClockEngine::overloadCounters()`, written only by the interrupt, read under one short lock): ticks dropped beyond the catch-up bound, ticks held by shedding, episodes, and events or ratchet sub-events whose rising edge merged into another pulse (a rise staged earlier in the same tick, or a rise moved to the next tick and not yet written).
- **Cost:** a second TIM5 read and constant-time window accounting per interrupt; in the held tick the interrupt only lowers gates. Instruction counts per tick are in the emulation report.

### One time base

Milliseconds and microseconds derive from one source: a 64-bit extension of the 32-bit TIM5 counter. The scheduler interrupt is its only writer and folds the counter delta in every tick; readers in any context use a sequence number instead of an interrupt lock and read again if the interrupt ran in between. SysTick stops counting while a Flash operation stalls the CPU; TIM5 does not, so milliseconds no longer drift from microseconds. SysTick (`HAL_GetTick()`) remains only for HAL-internal timeouts and `HAL_Delay()`.

### Interrupt locks cover only the swap

A configuration change recomputes the next event of up to eight channels, with several 64-bit divisions each. That work runs in the foreground against a staged second configuration buffer and a short snapshot of the scheduler state; the interrupt lock covers only the swap, which exchanges the configuration pointer, installs the prepared values and divides nothing. If the scheduler moved a schedule basis meanwhile (an event of that channel, a restart, a phase correction, an external tempo or lock change), the preparation repeats; after three attempts the swap computes under the lock as before, so no change is lost. An event that the preparation placed between snapshot and swap fires in the next tick.

### Planning model: one event ahead, plans, change classes

The scheduler interrupt does not compute an event when it is due; it plays what the foreground and the previous ticks planned (D-24 E1, E2, E4, E7).

- **One event ahead.** Each output holds the position of its next event and of the event after it, and the hit decision of the next event (pattern, mute, probability with the drawn sample, Sequencer 2.0 expression, tie). A tick compares the master position with these positions, writes all edges in one `BSRR` access and only then plans gate length, the half-span cap of the gate, ratchets, tie, the event after the next and the next hit. Planning uses only precomputed plans and 32-bit divisions; `scripts/check_isr_division.py --enforce` proves that no 64-bit division is reachable from `TIM3_IRQHandler`.
- **Plans.** A per-output timing plan (`engine::ChannelTimingPlan`: nominal interval, phase and swing offset, groove delays, Custom Groove pattern, humanize limit) and a tempo plan (`engine::TempoPlan`: master advance and tick size by an exact reciprocal) are built in the foreground and never change after they are built. The running state (serial, grid cursor, remainder, planned events) belongs to the interrupt alone.
- **Publication.** A configuration with its timing plans is installed by a pointer swap under a short interrupt lock; nothing is computed or copied byte by byte under the lock. The manual tempo plan is published through a double buffer with a data memory barrier; the external tempo plan is computed and read in the scheduler interrupt itself, so it has one writer and one reader. A buffer the interrupt released is reused by the foreground only after one complete further tick (`schedulerTickCounter_`), in the manner of read-copy-update.

| Change class | Parameters | Effect |
| --- | --- | --- |
| Shaping | Swing, factory and Custom Groove (with preview), humanize, gate length, probability, mute, pattern, tie, ratchet | Grid unchanged. Applies from the next event that has not fired; that event is planned again with the new plan. A new position already in the past fires in the next tick, never twice and never on a slot the grid already processed. |
| Tempo | Internal tempo, TAP, external tempo | Only the tempo plan changes; positions in beat space stay. |
| Meter | Master beat unit, beats per bar | Applies at once for every output, like tempo; positions in beat space stay. |
| Grid | Rate, ratio, phase, reset mode, operating mode | Re-anchored at a switch point (next section). |

| Switch mode | Switch point *S* |
| --- | --- |
| EVENT | Master position at the start of the preparation plus `kSwitchPointGuardUs`; from *S* every output follows the new grid from its next event. |
| BEAT | The first master beat boundary on the global epoch at or after that point. |
| BAR | The first bar boundary (beats per bar from the global epoch) at or after that point. |

Every mode keeps the same distance: a boundary closer than the guard moves to the next one. Special cases: while stopped, paused, counting in, held by RESET or stopped by a lost external clock a change applies at once; a restart, a reset and the first sync pulse are switch points themselves and install an armed change at once; the latest change before *S* wins and keeps *S* while it is still ahead, otherwise it moves to the next switch point; a sync phase correction moves *S* with the global epoch. The mode is the user setting `SWITCH AT` in GENERAL SETTINGS › CLOCK (`ClockState::switchPointMode`, factory EVENT, persisted from schema v14, W-423). The engine takes it over in the foreground in `begin()` and `updateConfiguration()`; only the foreground preparation reads it (`switchPointQ32()`), the scheduler interrupt sees only the prepared switch point. A new setting applies to the next grid change; an armed change keeps its switch point. Time budgets of the planning ticks and their HIL items follow with W-422.

### Grid changes take effect at a switch point

A change of rate, ratio, phase, reset mode or operating mode re-anchors the grid of the affected outputs. While the master position advances, the foreground prepares the new schedules for a **switch point** that lies `kSwitchPointGuardUs` (provisionally 3.2 ms, 64 ticks) beyond the master position at the start of the preparation, and arms them. The scheduler interrupt keeps playing the old grid up to that point and installs the prepared state with pointer stores and copies only; from the first tick that reaches the switch point every output follows the new grid from its next event. The new grid has no event before the switch point, and the tick that reaches it plays only the new grid, so when no output of the change has an old event left before the switch point, the interrupt installs the change after the gate write of the tick before; the tick of the switch point then writes its edges as early as any tick. Otherwise it installs the change in that tick, before its edges. A grid change therefore takes effect up to 3.2 ms later than the moment it is made. The mechanism also supports the next master beat or the next bar on the global epoch as switch point (with the same distance); the firmware uses the next event.

- A preparation that finishes at or after its switch point is repeated for the next one; nothing is lost and nothing fires as a burst.
- The latest change wins: a change while another one is armed retracts it under the lock, builds on it and keeps its switch point while that is still ahead.
- Shaping changes (swing, groove, preview, humanize, gate length, probability, mute, pattern, Sequencer step expression) do not wait: they apply from the next event on the grid that plays, as without a waiting grid change, and are carried into the armed change. This holds for a shaping change that comes in the same update as the grid change as well. Only with a change of the operating mode, which resolves every output anew, the shaping waits for the switch point. Tempo changes apply at once and keep an armed grid change.
- While stopped, paused, counting in, held by RESET or stopped by a lost external clock every change applies at once. PAUSE, STOP, a restart, a reset and the first sync pulse install an armed change at once; a sync phase correction moves an armed switch point with the global epoch.
- An output whose first new event lies on a grid slot that the old grid already processed before the switch point skips it, as a reschedule does (F-063). Old events of earlier caught-up ticks of the switching quantum still fire before the switch.
- The configuration and plan set that the interrupt released at a switch point are reused by the foreground only after one complete further tick (`schedulerTickCounter_`); the foreground waits for that tick if needed.
- A new master meter (beat unit or beats per bar) changes tempo and bar grid together and applies at once.

Custom Groove library and preview changes and Sequencer pattern changes use the same swap: the new pattern goes into a spare buffer and a copy of the groove table outside the lock, and the lock exchanges pointers. Sequencer step expressions are swapped the same way. No pattern or table is copied under the lock (`memcpy` is a byte loop in the release image).

PLAY, STOP and RESET restart the GLOBAL schedules on the current master position. Every term of an event position is relative to the epoch, so the first event of each GLOBAL channel is that position plus an offset that only the configuration and the tempo determine. The foreground computes these offsets and step phases outside the lock; the lock adds the position, installs them and lowers all HIGH gates with one register write. A tempo or lock change in between repeats the preparation, as above. A reset from the scheduler itself (RST input, end of Pre-Count, first SYNC pulse) prepares and installs in one step.

### Fastest rate: two ticks at 999 BPM

A combination of DIV/MULT, POLY N, POLY D, note value and channel mode whose interval at the maximum tempo of 999 BPM would be shorter than **two scheduler ticks (100 µs)** cannot be selected (D-24 O1, `src/domain/rate_limits.h`). The rule depends only on the settings, never on the current tempo. One x1 event lasts one note of the value *U*: the local beat unit for CLOCK, the master beat unit for ONE CLOCK and a sixteenth note for EUCLID and SEQ. With *N′* and *D′* the numerator and denominator after DIV/MULT, a combination is allowed when `240,000,000 · D′ ≥ 2 · 50 · 999 · N′ · U`; the master beat unit of an INDEPENDENT channel cancels, because it scales the master beat and the beats per tick alike. Note values 1, 2 and 4 and every division therefore allow every combination; Divider Bank never exceeds x1.

Rejected combinations (POLY D range per DIV/MULT and POLY N; everything else is allowed):

| Note value | DIV/MULT | POLY N | Rejected POLY D |
| --- | --- | --- | --- |
| 8 (CLOCK, ONE CLOCK) | x24 | 13–16 | 1 |
| 8 | x32 | 10–16 | 1 |
| 16 (CLOCK, ONE CLOCK), EUCLID, SEQ | x12 | 13–16 | 1 |
| 16, EUCLID, SEQ | x16 | 10–16 | 1 |
| 16, EUCLID, SEQ | x24 | 7–12 / 13–16 | 1 / 1–2 |
| 16, EUCLID, SEQ | x32 | 5–9 / 10–14 / 15–16 | 1 / 1–2 / 1–3 |

That is 11 combinations for note value 8 and 46 for note value 16 and the pattern modes; `test_settings` compares the rule with two ticks of the 999 BPM tempo plan for every combination and every master beat unit.

- **Editor:** DIV/MULT and POLY N stop upwards, POLY D downwards, at the last allowed step; the other parameters never change, and an edit towards a slower rate always applies.
- **Loading:** a stored preset and the start-up state load with every rate beyond the limit lowered to the largest allowed DIV/MULT option (POLY N and D unchanged), in memory only. Nothing is written to Flash when loading; the stored data changes only when the user saves. Loading a preset makes it CURRENT, which is saved as before.
- **Safety net:** an external tempo above 999 BPM, or a combination that reaches the engine without the editor, can still ask for less than one tick; the scheduler plays such a grid at one event per tick (`max(step, tick)`, `plannedEventPositionQ32()`), never as a burst.
- **Note value and mode (W-438):** the same rule stops the settings that make an existing rate faster. The local note value of a CLOCK channel and the master note value stop towards shorter notes at the last value that keeps the channel rate or the ONE CLOCK rate within the limit; the master note value is limited in every operating mode, because the ONE CLOCK rate keeps it for a later switch, and it does not limit INDEPENDENT channels, for which it cancels. The mode selector does not accept CLOCK, EUCLID or SEQ for a channel whose stored rate would then be too fast (`isModeFunctionWithinSchedulerLimit()`); OFF, ONE CLOCK and Divider Bank are always accepted. The rate itself never changes.
- **Hint (W-440):** every stop of a rate, POLY or note-value edit (`SettingsEditor::lastAdjustStoppedAtRateLimit()`) and every refused mode shows `RATE TOO FAST` in the title row of the settings page or of MODE for `config::kRateLimitNoticeMs` (1.5 s), or until the screen or page changes. The hint is drawn by the foreground UI only and blocks no control.

### External phase correction

Each accepted sync pulse snaps the GLOBAL grid onto the pulse. A late pulse moves the GLOBAL grid later. An early pulse moves the master timeline and every FREE schedule later instead of the GLOBAL grid earlier, which is the same relative correction; schedule positions therefore never move backwards and cannot saturate at the start of the timeline.

## Encoder and external inputs

The physical encoder and the external timing inputs deliberately use different capture paths.

The PEC11R A/B contacts are wired to PB6/PB7 and decoded by **TIM4 encoder mode**. The timer counts quadrature transitions in hardware; foreground control processing converts the wrapping transition count into mechanical detents and applies detent-phase resynchronization plus the user `NORMAL / REVERSED` semantic direction. The encoder therefore does not depend on GPIO EXTI delivery or display-loop latency.

The fitted Bourns PEC11R has 24 detents and 24 pulses, one detent per quadrature cycle, so every detent shows the same A/B state. The firmware does not assume which one: the state at power-up is the rest state, and a state held for one second without a transition replaces it. Whole quadrature cycles count in both directions and the partial count is carried; it is never rounded while the shaft passes a contact state mid-turn. Only when the encoder rests (no transition for 3 ms, longer than the 2 ms contact bounce of the datasheet) in the rest state is a partial count left by a lost or merged edge rounded to the nearest detent (two edges, a tie, round to none). Releasing the encoder push switch requests an anchor that drops a partial count left by the axial push instead of rounding it; it is taken under the same condition. A release while the shaft still moves or bounces therefore cannot fix a wrong phase.

Both conditioned comparator paths remain GPIO-interrupt driven (EXTI, priority 4). Their ISR work is limited to timestamping/queuing physical INPUT 1 / INPUT 2 levels; musical role interpretation happens in the 20 kHz scheduler. Factory roles remain SYNC/RESET, but either physical path may own a supported role. RESET processing retains precedence over SYNC when both assigned roles are pending at the same scheduler boundary; edge-controlled transport commands follow, with STOP winning simultaneous START/RESTART, and an assigned RUN level applied last as the authoritative transport state.

The current baseline timestamps conditioned comparator edges through GPIO EXTI; when one path owns the SYNC role, those timestamps feed the external-period estimator. Final hardware qualification must measure capture/output jitter under representative worst-case load. PA8 remains timer Input Capture capable, so hardware capture remains an escalation option if measured EXTI timing misses the requirement.

### Short triggers: parity rule

One EXTI pending bit stands for any number of edges. The interrupt clears it, reads the pin and compares the level with the last stored level:

- **Level changed:** an odd number of edges, counted as one edge of the new direction.
- **Level unchanged:** at least two edges merged, for example a trigger that was already over when the interrupt ran. The capture queues the missing opposite edge and then the observed edge, both with the same timestamp.

Trigger roles (START, STOP, RESTART, TAP, RESET as trigger) therefore fire exactly once for a short pulse; level roles (RUN, RESET as gate) follow only the level. Several pulses within one interrupt latency still count as one, which can only happen while the CPU is blocked. An edge between clearing the pending bit and reading the pin is already part of that level but sets the bit again; the interrupt clears it and reads again (at most three times), so the next interrupt does not count it a second time. The synthesized and the observed edge share one timestamp; the tempo estimator rejects the resulting zero period, so neither can cause a tempo step.

The edge queue between the EXTI handler (producer) and the scheduler interrupt (consumer, which preempts the producer) publishes each slot with a release store of its head index and reads it after an acquire load, so the consumer never sees a slot before its contents.

### Input timestamp jitter

The timestamp is the TIM5 microsecond counter read in the EXTI handler; the scheduler interrupt (priority 0) and foreground interrupt locks can delay it. With the internal budgets of at most 20 µs for the scheduler interrupt (`kSchedulerIsrBudgetUs`) and 10 µs for an interrupt lock (`kInterruptLockBudgetUs`), see [Timing constants](#timing-constants), the firmware contributes at most **30 µs** of input timestamp jitter (`kInputTimestampJitterBudgetUs`; calculated, not yet measured; the comparator stage adds its own share). The debug build stores both budgets in CPU cycles next to the measured maxima in `gClockRuntimeCounters`. All gate outputs sit on the 50 µs scheduler grid and the tempo estimator averages, so this stays below one scheduler quantum at the outputs.

Flash erase runs only with the engine stopped (D-04) and stalls the CPU. A trigger during an erase is not lost: the pending bit holds it, and the parity rule counts it when the erase has finished. It arrives late, by up to the rest of the erase.

The scheduler interrupt changes transport only through the lock-free `playFromIsr()`/`stopFromIsr()` variants; `scripts/check_architecture.py` reports an `InterruptLock` or a call to a locking variant on any path from an interrupt entry point. Closing the Flash commit window starts a deferred START outside any lock; the engine swaps the prepared start in under its own lock, and in that same lock the window closes.

## Groove and TAP-record timing

Groove is a deterministic timing layer on the existing master timeline, not a second clock. Factory Groove presets and named Custom Grooves ultimately resolve to bounded per-step offsets. `AMOUNT` scales the stored offset and `ROTATE` changes which stored step is applied to the current event. In Independent mode the owning channel supplies the Groove; One Clock uses one shared Groove; Divider Bank bypasses Groove entirely. One Clock Humanize remains a separate deterministic per-output displacement and is not folded into stored Groove data.

Custom Groove offsets are signed and represented relative to the nominal step interval. The engine clamps effective event positions so timestamps remain monotonic and a marker cannot overtake the preceding or following event. Gate-off scheduling is still bounded against the resulting effective interval, so deep Groove cannot create a rising-edge/gate-off inversion. Straight timing, classic Swing and Groove therefore share the same scheduler invariants.

### Swing, Groove, and Humanize are distinct layers

Classic Swing is an alternating long/short displacement. Groove is a repeating deterministic per-step pattern with Amount and Rotate, including signed early/late offsets for Custom Grooves. Humanize is a separate One Clock-only deterministic per-output displacement and is never serialized into Groove data. The engine applies Swing + Groove shaping before Humanize, then bounds the effective result so event order and the scheduler-quantum safety margin are preserved.

`GROOVE → RECORD` captures the front-panel TAP TEMPO button against the live Q32 musical position. The physical button layer preserves the original press timestamp before debounce; after the press is validated, the recorder uses that high-resolution timestamp instead of the later debounced foreground time. TAP is consumed by the recorder and is not sent to Tap Tempo while the Record screen is active.

Recorder Count-In is independent from the global transport Pre-Count. It gates **capture readiness**, not the master transport configuration. `ONE SHOT` stops at the end of the selected 1–64-step pattern; `ENDLESS` wraps and replaces only steps receiving a new TAP. PLAY from the Record screen controls recorder start/stop, while PLAY+TURN is consumed as a zoom chord and must not issue a transport command. The visible playhead is derived from the same engine phase used for capture, so UI and stored offsets share one musical reference.

Host tests verify timestamp preservation, step assignment, One-Shot/Endless behavior and monotonic scheduling. Physical switch latency, contact behavior and end-to-end TAP-to-gate jitter remain HIL measurements (`HIL-GRV-004`).

## Display transports

Final hardware uses SPI. The legacy I2C transport is retained only as a host regression path and is not a production Blackpill profile; the target build compiles it, but the linker discards it.

### SPI — reference transport

SPI is the default PlatformIO/reference profile. `present()` transfers dirty pages immediately. The dedicated bus is fast enough that this remains the simplest path and it does not inherit the additional scheduling machinery required by I2C.

SPI clock (calculated, not measured): SPI1 runs from PCLK2. The DIY Blackpill build has a 25 MHz HSE; `configureSystemClock()` sets PLLM = HSE / 1 MHz = 25, PLLN 336, PLLP 4 (SYSCLK 84 MHz) and APB2 ÷1, so PCLK2 is 84 MHz (RM0368 Rev 6, 6.3.2). The PLL factors and their limits are checked at compile time in `src/hal/clock_tree.h`. `CLOCK_DISPLAY_SPI_FREQUENCY_HZ` requests 1 MHz; the fastest SPI_CR1 BR divider at or below that is ÷128 (RM0368 Rev 6, 20.5.1), so SCK runs at **656.25 kHz**. A full 1024-byte frame then takes **12.5 ms** of bit time (8192 bits), plus command bytes and the gaps between bytes; `HAL_SPI_Transmit()` has a 20 ms timeout. A failed transfer leaves its pages dirty, and the next frame sends them again. The planned SMD variant has an 8 MHz HSE; with PLLM = HSE / 1 MHz it reaches the same 84 MHz SYSCLK and PCLK2, so the figures above apply to both variants once `HSE_VALUE` matches the crystal. No 1.2.0 environment builds the SMD variant. The measurement of SCK and frame time on the scope is planned for 1.2.1.

### Legacy I2C transport — regression/reference only

I2C is no longer a supported production wiring option because PB6/PB7 are reserved for the encoder. The implementation remains regression-tested so older transport logic does not silently rot; blocking STM32Cube I2C master transmissions can keep the foreground waiting for transfer completion, so CLOCK never sends a complete 1 KiB framebuffer from one runtime `present()` call.

Instead:

1. `present()` publishes the newest 1 KiB framebuffer as the current target and performs **no runtime I2C transfer**.
2. `OledDisplay::service()` performs at most **one I2C transaction per foreground iteration**.
3. Display data transactions contain at most **24 framebuffer bytes** plus the SSD13xx control byte.
4. Dirty pages are transferred incrementally.
5. If a newer frame is published before the old one finishes, the newer frame becomes the target immediately. UI frames may therefore be skipped; musical events may not.

At 400 kHz, a 24-byte payload transaction occupies the bus for well below one millisecond before software overhead. This is a bounded foreground cost rather than a multi-page framebuffer stall. The exact physical timing remains a HIL measurement, not a host-test claim.

Controller initialization may still flush the initial blank framebuffer synchronously because this happens before the scheduler and gate-output stage are enabled.

Small OLED commands such as contrast/power changes remain synchronous single-command transactions. They are short and remain preemptible by the scheduler.

## Why no RTOS

The STM32F401 is single-core. An RTOS would provide scheduling abstraction, not simultaneous execution. The hard timing work already lives in hardware interrupts, while display work is explicitly bounded and discardable. Introducing an RTOS would add stack/RAM usage, priority interactions, and synchronization paths without solving a problem that requires a second execution core.

If physical HIL shows unacceptable I2C interference despite the bounded service path, the next escalation is a dedicated **HAL interrupt/DMA display transport**, not an RTOS. That change must preserve the same application-level `present()`/`service()` contract.

## Timing invariants

The following invariants are release requirements:

- display transport must not change generated clock frequency;
- no gate edge may be omitted because a display transfer is active;
- all gate edges of one scheduler tick are written with one `BSRR` access, and a HIGH gate ends before it rises again;
- scheduler ticks merged during an interrupt lock are caught up from TIM5 (bounded, see above), so the master tempo does not depend on foreground locks;
- milliseconds and microseconds come from the same TIM5 time base;
- foreground interrupt locks cover copying and swapping only, not schedule calculations, and copy no structure byte by byte;
- configured gate lengths remain scheduler-quantized but transport-independent; a millisecond gate ends at the latest in the first tick whose master position reaches its event plus half the span to the next event or ratchet (D-24 O2), so the limit follows tempo changes during the gate;
- TIM4 encoder transitions must continue accumulating while foreground display work is active, and foreground detent conversion must not lose a complete mechanical detent;
- conditioned SYNC/RST edges must remain capturable while OLED traffic is active, and a trigger shorter than the interrupt latency fires its role exactly once;
- interrupt code opens no interrupt lock;
- legacy I2C regression builds may lower visual frame rate or skip stale frames under load;
- persistence writes remain prohibited while the engine runs because STM32F4 Flash programming can stall instruction/data fetches; immediately before each erase the commit gate checks the engine and opens a commit window under one interrupt lock, and scheduler-initiated starts (RUN/START/RESTART, auto-start on lock) inside that window are deferred until the commit has finished;
- Groove/Swing offsets must preserve monotonic event order and cannot move a rising event beyond its neighboring event boundary;
- Groove Record must preserve the physical TAP press timestamp through debounce and must never route a recorder TAP into Tap Tempo.

## Verification layers

Host tests prove the state-machine and scheduling contract: fixed-point timing, gate lengths, SYNC/RST semantics, TIM4-style wrapping encoder accumulation/detent recovery, I2C transaction bounds, latest-frame-wins behavior, and SPI/I2C build equivalence. Physical encoder contact behavior remains a HIL concern.

Two checks on the target image cover the run time of the scheduler interrupt, which host tests cannot show. Both are report-only for now:

- `python scripts/check_isr_division.py --env <env>` walks the call graph of the built image from `TIM3_IRQHandler` and reports every reachable 64-bit division routine with its call path and every indirect call. A 64-bit division is a library call with a data-dependent run time; 32-bit `UDIV` runs in hardware and is allowed.
- `python scripts/emulate_scheduler_isr.py --env <env>` emulates the image instruction by instruction and reports, per scenario, the instructions of one complete TIM3 interrupt, the 64-bit division calls and the position of the gate write, plus the instructions of one re-anchoring of eight outputs in the foreground (`prepareGridSwitch()`) and, for each switch point mode, the tick that installs the change (with the instruction at which the install starts), the tick after it and the first event tick after it. Instructions are not cycles: on this code about two cycles per instruction were measured (F-099), so 840 instructions correspond to about 20 µs at 84 MHz. It needs the packages in `scripts/requirements-isr-emulation.txt`.

`python scripts/prototype_two_level_scheduler.py --env <env>` is a development tool for the planned split into an edge tick and a planning interrupt (D-25, W-444). It emulates a minimal scheduler tick built from `scripts/scheduler_prototype/` and simulates whether a planning level of lower priority plans every event of eight outputs before the tick needs it. It is not a gate, and no firmware environment contains the prototype. With `--table-planning` it adds a draft of planning from per-output tables built in the foreground (`scripts/scheduler_prototype/table_planner.cpp`, W-448): instructions per planned event and output kind, the table memory and the deadline simulation with three events planned ahead.

`python scripts/emulate_scheduler_overload.py --env <env>` emulates sustained overload of the release image (W-449): eight outputs at the fastest permitted rate for several beats, every TIM3 interrupt placed on the 50-us update grid with merged updates, the catch-up limit and the foreground gaps. It reports dropped ticks, whether the master position stays equal to the processed ticks, the CPU share of TIM3, and per output the fired events against the rising edges written. Calculated, not measured; not a gate.

Only HIL can establish actual edge jitter, IRQ latency, SPI electrical behavior, comparator thresholds, and the final timing distribution at the jacks. The required bench matrix is defined in [`HIL_TEST_PLAN.md`](HIL-Qualification).
