> [!NOTE]
> This Wiki page is generated from [docs/V1_FORWARD_COMPATIBILITY.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/V1_FORWARD_COMPATIBILITY.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->

# V1 Forward-Compatibility Audit

**Baseline:** `0.19.0-beta.1`  
**Purpose:** prove that the V1 feature freeze does not trap later 1.x work behind avoidable persistence or real-time architecture mistakes.

This audit does **not** implement post-1.0 features. It records the constraints that Swing/Groove 2.0, Sequencer 2.0, Euclid Auto-Fill, Ratchets, structured random, and channel interaction must respect when they are implemented later.

## Result

The current V1 runtime is suitable for release qualification, with one important persistence constraint: **post-1.0 per-step metadata must not be added by simply expanding the repeated ClockState record.** Firmware 1.1.0 uses schema v12 for Pre-Count, Stage-1 Groove assignments, the two configurable external-input roles, and Custom Groove slot references, but this does not change the constraint. There is a clean migration path, but the V1 logical layout does not contain enough repeated-record headroom for that approach.

No V1 feature must be added to solve this now. The correct action before 1.0 is to freeze and test the current layout, document the migration boundary, and require a new schema/layout design when the first storage-heavy 1.x feature is implemented.

## Persistent-image map

The V1 logical image was 8,192 bytes inside each power-loss-safe 16-KiB physical A/B Flash slot; 1.2.0 uses the 12-KiB ceiling. The current map, generated from `src/hal/persistent_layout.h`, and the schema history are kept in [`ARCHITECTURE.md`](Architecture#logical-image-map). The boundaries are centralized in that header and guarded by compile-time non-overlap assertions.

## Exact V1 state budget

Current development schema v14 (schema v13, which is v12 plus the one-byte SYNC `AUTOSTART` setting, plus the one-byte grid-change switch point) uses:

- serialized `ClockState` payload: **296 bytes**;
- CURRENT record: **308 bytes**;
- one named preset record: **324 bytes**;
- CURRENT + eight presets: **2,900 bytes**.

The next fixed region begins at byte 3,072, so only **172 bytes** remain between the current preset area and the legacy-score compatibility region.

Every byte added naively to the serialized ClockState payload is repeated once in CURRENT and once in each of eight presets. It therefore consumes **9 logical-image bytes**. The maximum safe in-place payload growth before colliding with the next region is only:

```text
floor(172 / 9) = 19 bytes
```

This is now a tested V1 contract (`kMaximumInPlaceStatePayloadGrowthBytes == 19`; 20 before schema v14). It corrects the misleading assumption that all unused bytes in the 8-KiB image are available to grow the state record.

## Consequence for post-1.0 Sequencer/Groove work

Eight channels × 64 Sequencer steps = **512 steps**. Even one extra byte of metadata per step would require 512 bytes for one state and 4,608 bytes when repeated across CURRENT + eight presets. Step Probability, gate length/tie, trigger conditions, and custom Groove data therefore require extension records or another explicit layout redesign - not incremental growth of the repeated schema-v12 ClockState payload.

Accepted future approaches include:

1. a redesigned compact fixed layout with explicitly packed, compiler-independent fields;
2. extension records referenced by the base state;
3. sparse/override storage where default step metadata consumes no record space;
4. a controlled logical-image increase up to the 12-KiB policy ceiling if target RAM/Flash measurements prove it safe.

The design must preserve migration from the supported pre-V1 formats, the v7 release-prep format, stable 1.0.x schema v8, and the current schema-v12 development format. Raw C++ structs and compiler bitfields remain prohibited for durable storage.

## 1.1 custom-groove slot target

The frozen **1.1.0 release scope is 10 named Custom Groove slots**, with rename, overwrite and delete support and explicit `YES / NO` confirmation before destructive overwrite/delete operations. The earlier **up-to-99-slot** goal remains a later storage target, not a 1.1.0 release requirement and not permission to enlarge `ClockState`.

The Stage-2 implementation deliberately does **not** enlarge the 8-KiB logical image. It uses the otherwise free range **3136-4095** for **10 fixed 96-byte Custom Groove records**. Each record holds a 16-character name, one 1-64-step signed microtiming pattern, metadata and its own CRC. This preserves the four historical 16-byte score records at 3072-3135 and leaves the existing Top-100 region starting at 4096 untouched. The ten-slot count is therefore both the implementation limit of this storage revision and the explicit 1.1.0 release scope; it does not cancel the longer-term 99-slot storage research target.

The current persistence policy leaves at most **4,096 additional logical bytes** between the V1 8-KiB image and the 12-KiB architectural ceiling. If all 99 Custom slots were stored entirely in that extension, the absolute mathematical ceiling would be about **41 bytes per slot before any shared directory/header overhead** (`4096 / 99`). A realistic fixed-slot design therefore needs a record at or below roughly 40 bytes, or a compact variable/sparse representation. The final feasibility depends on the still-open Custom-groove grid length, marker resolution, name encoding and record-integrity metadata.

Accordingly, 99 slots are **architecturally plausible but not yet release-proven**. Before the 99-slot target can be approved, the storage design must:

- define a substantially more compact Custom-groove representation or deliberately enlarge the logical image;
- keep groove payloads outside the repeated CURRENT/eight-preset `ClockState` records;
- preserve migration from schema v11 through schema v10, schema v9 and supported 1.0.x records;
- prove the enlarged logical-image/BSS cost with a real STM32F401 ELF and the existing memory gate;
- keep overwrite/delete power-loss-safe under the A/B commit contract;
- preserve the now-implemented rename/delete/`NO`-cancellation/interrupted-commit regressions when the storage format changes.

If the final groove representation cannot satisfy that budget safely, the slot count must be reduced or the storage architecture changed deliberately; it must not be achieved by weakening the persistence or memory gates.

### Implementation status (released in 1.2.0)

Sequencer 2.0 implements option 4, released in 1.2.0: the source layout accepts/promotes prior 8-KiB generations to a 12-KiB logical image and places a 2-KiB global 8×8 pattern bank at offset 8192. It does **not** enlarge schema-v12 `ClockState`; legacy 64-bit channel sequences are copied into each channel's P1 slot on first initialization. The active P1-P8 slot is persisted per channel, the production engine consumes the selected 1-128-step pattern directly, and the production UI exposes pattern selection, length, rotation, direction, loop mode and an 8-step viewport editor. Sparse four-byte per-step expression records occupy the following extension area for Probability/Gate/Tie/Ratchet overrides while leaving the final 512 bytes reserved for later Song Mode data.

The audit gate below was not waived. The host aggregate passes 95/95/90 coverage, migration/CRC/interrupted-commit contracts are tested, and the 12-KiB configuration passed the target memory proof before release: The release ELF passes the 90 % memory gate of `scripts/platformio_memory_gate.py`: Flash 117 088 of 229 376 B, RAM 37 836 of 65 536 B (environment `release_default`, 1.2.0).

## RAM consequence of increasing the logical image

`PersistentStorage` deliberately owns one complete staging image in BSS so Flash commits do not create multi-kilobyte stack frames. V1 therefore reserves **8 KiB static RAM** for persistence staging.

Raising the logical image directly from 8 KiB to the 12-KiB policy ceiling with the same implementation would reserve another **4 KiB of BSS**. On the STM32F401CCU6's 64-KiB SRAM this is material. The increase to 12 KiB in 1.2.0 was approved only after a real target ELF passed the existing 90% memory gate; any further increase needs the same proof plus an explicit headroom review.

## Real-time architecture boundary

The current host ABI reports `sizeof(ChannelConfig) == 40` bytes. `ClockEngine::updateChannel()` copies one complete `ChannelConfig` while interrupts are masked. This is acceptable for V1 but becomes the wrong mechanism if hundreds of bytes of per-step metadata are inserted into `ChannelConfig` later.

Post-1.0 storage-heavy rhythm data must therefore remain outside the small hot-path channel configuration and use bounded targeted updates or a prepared/double-buffered snapshot strategy. The scheduler remains allocation-free and bounded.

`ClockEngine::fireChannelEvent()` is also intentionally **not** refactored during the V1 freeze. Before Ratchets, Conditions, per-step Probability/Gate metadata, or cross-channel event processing are added, the implementation should introduce a staged event-decision pipeline rather than accumulating feature-specific branches in that function.

## Record header contract (D-26)

Older firmware keeps a record written by newer firmware only if it recognizes the record as newer ([`ARCHITECTURE.md`](Architecture#slot-validation-and-commits)); a record it does not recognize looks empty and is overwritten by the next save. The recognition reads nothing but the header, so the header of every record type is a contract for every later schema or format version:

1. **CURRENT and presets** keep magic `C` `U` / `P` `R` followed by the two decimal digits of the schema, the schema byte at offset 4 equal to those digits, the kind byte at offset 5 (0 CURRENT, 1 preset), the little-endian payload size at offsets 6-7, the preset name in bytes 8-23 and the CRC-32 directly after the payload, over every byte before it. The payload of a newer schema stays within the limit of every older firmware that recognizes newer records: its own payload plus its in-place growth reserve (`kMaximumInPlaceStatePayloadGrowthBytes` in `src/services/persistent_state_service.h`), 296 + 19 = **315 bytes** for schema v14.
2. **Every other record type**, and every future one, keeps its four magic bytes, the version byte at offset 4 and the position and range of its CRC-32.
3. **Versions only grow.** A newer record has a larger schema or version byte; a number is never reset or reused.
4. **A different header needs a new slot format.** If a header has to change, or the payload of CURRENT and presets has to exceed the limit, the change introduces a new slot format, which older firmware locks as a whole. The uploader and the linker script change only together with the slot logic and its Pytest cases.
5. **Every schema or format change brings a host test** in which the decoder of the previous version, frozen as a copy in the test, recognizes the new record as newer and does not take it as its own ([`CONTRIBUTING.md`](Contributing#persistence-changes)).

Sizes and offsets as written by the code (schema v14); the constants are checked at compile time against `hal::persistent_layout::record_header` in `src/hal/persistent_layout.h`, and `test_host_firmware` checks the written bytes (`testEveryRecordKeepsTheHeaderContract`):

| Record | Image offset | Size (B) | Magic, bytes 0-3 | Version byte 4 | Other fixed header fields | CRC-32 at, over |
|---|---|---:|---|---|---|---|
| CURRENT | 0 | 308 | `C` `U` `1` `4` | schema 14 | kind 0 at 5, payload size 296 at 6-7, payload 8-303 | 304, bytes 0-303 |
| preset *n* (0-7) | 308 + 324 *n* | 324 | `P` `R` `1` `4` | schema 14 | kind 1 at 5, payload size 296 at 6-7, name 8-23, payload 24-319 | 320, bytes 0-319 |
| historical score *n* (0-3) | 3072 + 16 *n* | 16 | game byte, `R` `H` `S` | 1 | - | 12, bytes 0-11 |
| Custom Groove slot *n* (0-9) | 3136 + 96 *n* | 96 | `C` `G` `R` `V` | 1 | - | 92, bytes 0-91 |
| leaderboard *n* (0-3) | 4096 + 812 *n* | 812 | `A` `R`, game byte, `1` | 1 | - | 808, bytes 0-807 |
| Sequencer pattern bank | 8192 | 2048 | `S` `Q` `2` `P` | 2 | geometry 5-7 | 8, bytes 16-2047 |
| Sequencer step store | 10240 | 1536 | `S` `2` `Q` `S` | 1 | record count 5-6, steps 7 | 8, bytes 16-1535 |

The previous-version tests exist where a previous version of the record exists: CURRENT and presets against a frozen schema-v13 decoder, the Sequencer pattern bank against a frozen format-1 decoder (`testPreviousSchemaDecoderKeepsTheCurrentRecord`, `testPreviousSchemaDecoderKeepsAPresetRecord`, `testPreviousFormatDecoderKeepsTheSequencerPatternBank`). The other record types are still at version 1. The schema-v13 decoder applies the newer-record search with the v13 constants (payload 295 bytes, growth reserve 20 bytes); no v13 build shipped that search, which arrived with schema v14. Firmware without the search treats any record it cannot decode as empty.

## Public-contract decisions frozen for V1

- Hardware Rev 1 (the first hardware generation; its current board revision is Rev D) remains gate/trigger focused; no analog CV subsystem is required for 1.0.
- Persistent schema v12 is the 1.1.0 write format; schema v14 is the 1.2.0 write format (schema v13 was written only by 1.2.0 development builds). The supported migration sources and how long each decoder stays are listed in [`ARCHITECTURE.md`](Architecture#schema-versions-and-decoder-lifetime).
- Boot always enters STOP regardless of stored transport history.
- CURRENT and eight named presets remain the user-facing persistence model.
- No future 1.x feature may silently invalidate V1 presets; migration or explicit compatibility handling is required.
- Hardware, simulator, and any future VCV Rack port should consume the same musical core rather than fork timing semantics.

## V1 guardrails enforced by this audit

- one centralized persistent logical-layout header;
- compile-time region-order and non-overlap checks;
- explicit tested constants for V1 state/preset footprint and in-place growth ceiling;
- documentation that distinguishes physical Flash headroom from actually usable schema-v12 repeated-record headroom;
- a downgrade lock for a record of a newer version, which works only while every later version keeps the [record header contract](#record-header-contract-d-26);
- a release roadmap that forbids new musical features during V1 qualification.

## Open qualification work - not architecture blockers

The following remain physical qualification work and are not inferred from host tests:

- final PCB and comparator validation;
- oscilloscope/logic-analyzer timing and gate-width measurements;
- worst-case eight-channel timing under display activity;
- SPI-vs-I2C HIL comparison;
- SYNC/RST behavior with representative real Eurorack signal sources;
- real target ELF Flash/RAM measurement before any persistence-capacity change;
- decision on timer Input Capture only if HIL demonstrates that the existing EXTI path does not meet the V1 timing requirement.
