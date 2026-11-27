> [!NOTE]
> This Wiki page is generated from [docs/DEVELOPMENT.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/DEVELOPMENT.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->

# South Signal Lab CLOCK Development and Release Workflow

For workstation setup and day-one workflows in VSCodium, see [`DEVELOPER_README.md`](Developer-Setup).

## Coding standard

All project-owned source code, comments, identifiers, Doxygen documentation, and developer documentation use **US English**.

### Naming

| Element | Convention | Example |
| --- | --- | --- |
| Namespace | lowercase | `clockfw::engine` |
| Class / struct | PascalCase | `ClockEngine` |
| Enum class | PascalCase | `ChannelMode` |
| Enum value | PascalCase | `ChannelMode::Euclid` |
| Function / method | lowerCamelCase | `updateChannel()` |
| Local / parameter | lowerCamelCase | `channelIndex` |
| Constant | `k` + PascalCase | `kSchedulerFrequencyHz` |
| Private member | lowerCamelCase + `_` | `gateOutputs_` |
| Boolean | positive/question-like meaning where practical | `rescheduleChannel`, `gateHigh` |

Avoid abbreviations unless they are established domain/UI terms such as BPM, PPQN, GPIO, CLK, EUC, or SEQ.

### File headers

Every project-owned C++ source/header contains a Doxygen file header with at least:

```cpp
/**
 * @file example.cpp
 * @brief One-sentence responsibility of the file.
 * @author Axel Napolitano
 * @copyright 2026 Axel Napolitano
 * @license PolyForm-Noncommercial-1.0.0
 */
```

Project-owned scripts, workflows, configuration files, and Markdown documentation carry equivalent author/license metadata in the comment syntax appropriate to that file type. `LICENSE.md` itself and binary assets are naturally exempt.

### Doxygen

The rules for Doxygen comments (what is documented, units, interrupt context, the warning baseline) are in [`CONTRIBUTING.md`](Contributing#code-documentation). For example, documenting why output enable stays disabled through boot is useful; commenting `++channelIndex` as “increment channel” is not.

### Readability and structure

Source code is maintained for human review first, not merely for compiler acceptance. Prefer code that makes the control flow, ownership, units, and invariants obvious without requiring the reader to reconstruct intent from tests.

- Keep one function at one conceptual level. Extract helpers when they name a real domain step, state-machine action, validation rule, or serialization operation; do not split code only to reduce line count.
- Prefer `switch` dispatch for explicit state machines and enums when it makes supported states visible. Avoid long chains of unrelated `if`/`else if` conditions.
- Use names that include units or representation when ambiguity is possible, for example `periodUs`, `filteredBpmMilli`, or `phaseQ32`.
- Replace sentinel literals and repeated protocol/layout constants with named constants.
- Keep persistence migrations auditable: probe schemas newest-to-oldest, state what a migration injects, and preserve byte-layout reasoning close to the code that depends on it.
- Keep safety defaults visible at the decision point, especially confirmation defaults, boot transport behavior, role reassignment, and Flash-write restrictions.
- Comments document intent, invariants, compatibility constraints, and surprising implementation choices. They must not paraphrase self-explanatory assignments or loops.
- Real-time code is not refactored solely for aesthetics. Readability changes in scheduler/ISR paths must preserve bounded execution, allocation-free behavior, and the existing timing model.

A readability refactor is still a behavioral change risk: run the same regression, coverage, sanitizer, architecture, and simulator gates as for functional work.

### Settings text overflow

The 128x64 Settings renderer distinguishes **editable values** from **read-only informational values**. Editable values must remain directly legible and editable in their normal row; do not hide an editable value behind a secondary view merely because it is long. Read-only information may opt into `MenuRow::expandableInformation`. Only those rows may be shortened with a trailing `...` when the label/value pair exceeds the available pixel width. Activating an actually truncated informational row opens the complete value in the standard information popover; values that already fit do nothing. This keeps overflow handling explicit and prevents a generic truncation rule from changing the editing grammar.

### Project configuration layout

Global project configuration is intentionally kept at the top of `src/`:

- `config.h` — compile-time behavior and transport policy
- `defaults.h` — editable factory user settings
- `pin_map.h` — physical GPIO/peripheral routing
- `ui_text.h` — static user-visible text / localization catalog
- `version.h` — firmware version source of truth

Headers belonging to an implementation module live beside its `.cpp` file. CI rejects a source implementation whose matching header has drifted back into a separate include tree.

See [`CONFIGURATION.md`](Configuration) and [`DEPENDENCIES.md`](Dependencies).

### Real-time restrictions

Code reachable from `ClockEngine::processSchedulerTick()` must remain:

- allocation-free
- bounded
- non-blocking
- independent from OLED/UI rendering
- independent from serial/logging
- free of 64-bit division and of anything that can be precomputed: event positions, gate length and its half-span cap come from the timing and tempo plans ([`TIMING.md`](Timing#planning-model-one-event-ahead-plans-change-classes))

Do not introduce floating-point timeline accumulation. Rational timing uses integer/Q32 arithmetic with retained remainder.

### Architecture boundaries

Hardware/framework dependencies belong only in `src/hal` and `src/pin_map.h`.

Run:

```bash
python scripts/check_architecture.py
```

The check enforces file headers, HAL-only hardware dependencies, a small `main.cpp`, and source-size guardrails. See [`ARCHITECTURE.md`](Architecture) for the full dependency policy.

## Local firmware build

```bash
pio run -e blackpill_f401cc
```

Compile-check the alternative SPI display transport with:

```bash
pio run -e blackpill_f401cc_spi_ssd1315
```

The STM32 target remains pinned to `ststm32@19.7.1` and the project explicitly builds its C++ sources as GNU C++17.

## Native behavior and production-code tests

```bash
pio test -e native
```

The Native entry point contains **814 named test cases** in thirteen separately reported PlatformIO suites: 54 `test_clock_core`, 152 `test_realtime`, 131 `test_sync_behavior`, 21 `test_sequencer2`, 45 `test_swing`, 14 `test_humanize`, 29 `test_tap_tempo`, 71 `test_controls`, 99 `test_settings`, 19 `test_screensavers`, 41 `test_easter_eggs`, 122 `test_host_firmware`, and 16 `test_monkey`. Exhaustive mathematical loops remain in the core, while musical timing, configurable external-input roles, humanization, tap estimation, physical controls, settings and non-performance UI state machines are independently visible by name. The control suite locks down immediate first-detent response, direction changes from every A/B rest state, counter wraparound, missed/coalesced-transition recovery, menu-entry phase re-anchoring and Fast Turn behavior. Production STM32F401 builds use TIM4 encoder mode on PB6/PB7. The Settings/host suites additionally cover the global `INPUTS >` and `HARDWARE >` pages, role exclusivity, full-row inverted Settings selection, deterministic OLED 0°/180° rotation, Custom Groove editor/recorder workflows, One-Shot/Endless capture, recorder Count-In, high-resolution TAP timestamp preservation through debounce, shared RECORD→EDITOR drafts, schema-v11 to schema-v12 migration for Custom Groove slot references, schema-v10 to schema-v11 migration for configurable input assignments, schema-v9 to schema-v10 Groove migration, schema-v8 to schema-v9 Pre-Count migration, schema-v7 smoothing migration, and the earlier migration chain.

Covered areas include:

- rate normalization, meter conversion, Q32 accumulation, swing, phase, probability and gate-width mathematics;
- Euclidean and sequencer invariants across their supported lengths;
- scheduler/GPIO timing, gate release, reset priority, queue overflow and timestamp wrap;
- exact and strongly varying external clocks across 1..999 BPM and 1/2/4/24 PPQN;
- glitch storms, duplicate timestamps, edge polarity, adaptive timeout and all external-loss policies;
- runtime PPQN/edge changes with explicit estimator reacquisition;
- permanently asserted SYNC input, including timeout after prior lock and prevention of synthetic repeated selected edges;
- nominal LM393-front-end hysteresis and 2.5/3/4 V input behavior through a host-only electrical model;
- fast-turn encoder bursts/backlog saturation and concurrent button-bounce activity without detent loss;
- atomic settings limits and invariants for Clock, INPUTS/CONFIG, HARDWARE, screensaver, channel, Euclid, Sequencer, One Clock and Divider Bank pages;
- every screensaver renderer and all five Easter-egg launch/reset/control contracts;
- complete firmware/UI/HAL/persistence scenarios against deterministic framework fakes.

The nominal electrical model is a design-level check, not a substitute for bench measurements. Physical threshold tolerance, noise susceptibility, propagation delay and actual STM32 capture timing remain HIL.

## Monkey tester

Seeded random operation of the complete firmware with invariant checks, injected Flash commit failures, power loss during commits and scheduler overload. Host core (optionally with ASan/UBSan), headless simulator and the visible simulator run the same event list for the same seed; a failure replays from its telemetry file and shrinks to a short event list. [`MONKEY_TESTING.md`](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/MONKEY_TESTING.md) lists the invariants and the telemetry format.

```bash
python scripts/run_monkey.py --seeds 1-5 --duration-s 600            # host core
python scripts/run_monkey.py --ci                                     # CI smoke run, at most 60 s
build/simulator-headless/clock-simulator-headless --monkey --seed 3   # headless simulator
clock-simulator --monkey-seed 3 --monkey-speed 4                      # visible simulator
python scripts/run_monkey.py --replay FILE.jsonl --shrink             # replay and shrink
```

## Python tooling tests

```bash
python -m unittest discover -s scripts/tests -p 'test_*.py' -v
```

These cover:

- firmware version extraction
- exact tag/version matching
- changelog release-note extraction
- missing release-note versions
- deterministic release filenames
- firmware + license packaging
- SHA-256 generation
- missing artifact failure
- repository license-policy checks

## Coverage

The authoritative repository-wide gate is:

```bash
python scripts/run_host_tests.py --skip-sanitizers
python scripts/run_host_tests.py --sanitizers-only
```

It compiles and executes the real project-owned firmware across the production SPI profile, legacy I2C regression variants, deterministic-core, and native-smoke variants using GCC coverage instrumentation. The coverage run also builds and runs `test_realtime` at `-O1` with `-Werror` and without sanitizers, so warnings that need the optimizer fail it ([details](Test-Coverage#optimized-real-time-build)).

The gates (lines, functions, decision branches, sanitizers), the release baselines and the report location are defined in [`TEST_COVERAGE.md`](Test-Coverage#hard-ci-gates); raw GCC compiler branches are informational, as explained [there](Test-Coverage#decision-branches-versus-compiler-branches).

Each run mode builds in its own tree below `build/host_tests/` (`coverage`, `sanitizers`, `focus_<area>`), so a coverage run and a sanitizer run can run at the same time. A second run of the same mode stops with a message instead of deleting the tree in use. On Windows the sanitizer run needs WSL2; the Windows prerequisites of the full local check suite and the manual build are listed in [`DEVELOPER_README.md`](Developer-Setup#15b-windows-prerequisites-for-the-full-local-check-suite-and-the-manual-build).

Production headers must not contain executable inline functions. Keeping executable logic in `.cpp` files makes every production function visible to coverage and is enforced by `scripts/check_architecture.py`.

## Native simulator build

The native simulator is a second hardware platform for the real firmware and uses CMake independently of PlatformIO:

```bash
cmake --preset simulator-headless
cmake --build --preset simulator-headless
ctest --preset simulator-headless
```

The interactive frontend uses SDL3:

```bash
cmake --preset simulator
cmake --build --preset simulator
python scripts/run_simulator.py
```

See [`SIMULATOR.md`](Simulator) for platform setup, controls, persistence, and developer instrumentation.

## GitHub Actions

### CI

`.github/workflows/ci.yml` runs on pushes, pull requests, and manual dispatch.

Order:

1. architecture policy check
2. Python release/tooling tests
3. native production-core tests
4. coverage-instrumented firmware tests and sanitizer gates
5. headless full-firmware simulator build/tests on Windows, macOS, and Linux
6. SDL3 simulator frontend compile/build gate on Ubuntu
7. legacy I2C transport host regression build
8. STM32F401 SPI display compile-check
9. verify both STM32 target builds and their memory budgets
10. verify STM32CubeF4 firmware artifacts and embedded dependency policy before release packaging

The STM32 firmware build only runs after host coverage and both native-simulator CI gates pass.

### Releases

`.github/workflows/release.yml` runs for Git tags and can also be manually dispatched for release-candidate builds. A release tag must exactly match `src/version.h` (`v1.2.0` for firmware `1.2.0`). The preparation steps, the tag-build sequence and the release payload are described in [`RELEASE_PROCESS.md`](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/RELEASE_PROCESS.md#preparing-a-release).

## Versioning

The release source of truth is:

```cpp
src/version.h
```

Do not hard-code a second firmware version in workflows or production code. The manual preparation tool reads the same value, stamps it into body text (including the cover's version line) and metadata, and freezes the corresponding release ODT before tagging.

## Doxygen

A repository `Doxyfile` is provided for generated API documentation. The documentation-quality checker validates repository-local links, the absence of the retired README footer, fenced Markdown blocks, SVG accessibility metadata, and current-version identity before Doxygen generation.

```bash
python scripts/check_documentation.py
doxygen Doxyfile
```

Generated HTML output goes to `build/doxygen/` and is ignored by Git. The Doxyfile uses `build/` as its top-level output directory so a plain `doxygen Doxyfile` also works from a clean checkout.

## License

Project software is licensed under `PolyForm-Noncommercial-1.0.0`. See `LICENSE.md` and `NOTICE.txt`. Third-party components retain their upstream licenses; see `THIRD_PARTY_NOTICES.md` and `third_party/`.
