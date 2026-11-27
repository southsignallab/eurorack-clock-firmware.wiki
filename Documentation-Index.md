> [!NOTE]
> This Wiki page is generated from [docs/README.md](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/README.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->

# South Signal Lab CLOCK Documentation

This directory is the documentation entry point for CLOCK. Documents are grouped by task and audience; the root [`README.md`](Home) is the project landing page, while [`user-guide/README.md`](User-Guide) is the chapter-oriented GitHub-readable operating reference. [`USER_GUIDE.md`](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/USER_GUIDE.md) is only an index of those chapters.

## Start here

| I want to… | Document |
| --- | --- |
| learn the module as a musician | [`user-guide/README.md`](User-Guide) — 24 manual-aligned chapters |
| read the safety notes | [`SAFETY.md`](Safety-Notes) (German: [`de/SAFETY.md`](Safety-Notes-DE)) |
| install or update firmware | [`FIRMWARE_UPDATE.md`](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/FIRMWARE_UPDATE.md) |
| read the documentation in German | [`de/user-guide/README.md`](User-Guide-DE), [`de/GLOSSARY.md`](Glossar-DE) |
| run or configure the native simulator | [`SIMULATOR.md`](Simulator) |
| understand the experimental VCV Rack Trial-First port | [`VCV_RACK.md`](VCV-Rack-Trial-First) |
| build, package and smoke-test the VCV plugin locally | [`VCV_DEVELOPMENT.md`](VCV-Plugin-Development) |
| understand the firmware architecture | [`ARCHITECTURE.md`](Architecture) |
| understand timing and real-time/display isolation | [`TIMING.md`](Timing) |
| set up a development workstation | [`DEVELOPER_README.md`](Developer-Setup) |
| understand the day-to-day development workflow | [`DEVELOPMENT.md`](Development-Workflow) |
| change compile-time or factory settings | [`CONFIGURATION.md`](Configuration) |
| understand automated test coverage | [`TEST_COVERAGE.md`](Test-Coverage) |
| validate real hardware | [`HIL_TEST_PLAN.md`](HIL-Qualification) and [`qualification/`](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/qualification/README.md) |
| audit dependencies | [`DEPENDENCIES.md`](Dependencies) |
| understand release/licensing constraints | [`LICENSING.md`](Licensing) |
| build and publish a release | [`RELEASE_PROCESS.md`](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/RELEASE_PROCESS.md) |
| understand citation, DOI, and project identity | [`PROJECT_IDENTITY.md`](Project-Identity) |
| review the released scope and the later feature plan | [`ROADMAP.md`](Roadmap) |
| review the Sequencer 2.0 contract | [`SEQUENCER_2.md`](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/SEQUENCER_2.md) |
| support CLOCK development | [`SUPPORT.md`](Support-CLOCK) |
| understand or maintain the generated GitHub Wiki | [`WIKI.md`](Wiki-Publication) |
| maintain or publish the end-user manual | [`manual-source/README.md`](Manual-and-Downloads) |
| write or review repository documentation | [`DOCUMENTATION_STYLE.md`](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/DOCUMENTATION_STYLE.md) |
| find the authoritative document for a topic, or the purpose of a document | [`DOCUMENTATION_MAP.md`](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/DOCUMENTATION_MAP.md) |
| contribute to CLOCK | [`../CONTRIBUTING.md`](Contributing) |
| review security reporting | [`../.github/SECURITY.md`](Security) |

## Documentation model

```mermaid
flowchart LR
    Root[README.md\nproject overview] --> User[user-guide/\n24 operating chapters]
    User --> Update[FIRMWARE_UPDATE.md\ninstall / update / recovery]
    Root --> Dev[DEVELOPER_README.md\nworkstation]
    Root --> Arch[ARCHITECTURE.md\ndesign]
    Root --> VCV[VCV_RACK.md\nTrial First port]
    VCV --> VCVDev[VCV_DEVELOPMENT.md\nlocal build / test]
    User --> Manual[manual/\nODT source + publication assets]
    Dev --> Workflow[DEVELOPMENT.md]
    Dev --> Tests[TEST_COVERAGE.md]
    Arch --> Config[CONFIGURATION.md]
    Arch --> Timing[TIMING.md]
    Timing --> HIL[HIL_TEST_PLAN.md]
    HIL --> Qual[qualification/<br/>acceptance + captures + ledger]
    Arch --> Deps[DEPENDENCIES.md / LICENSING.md]
    Root --> Identity[PROJECT_IDENTITY.md\ncitation / persistent identity]
```

## Documentation rules

CLOCK documentation follows a few explicit rules:

1. **US English** is the canonical repository language.
2. User-visible behavior is described from the actual production implementation, not from intended behavior.
3. Prototype limitations are called out with GitHub admonitions rather than hidden in prose.
4. GitHub-native Mermaid is preferred for architecture and software-flow diagrams.
5. The maintained typeset manual lives in [`manual-source/clock-user-manual.odt`](https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/clock-user-manual.odt); reusable artwork stays as SVG in [`manual-source/assets/`](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets) so it can be reused without raster degradation. The numbered front-panel drawing is generated from the simulator layout and must not be hand-positioned independently.
6. OLED screenshots must come from the production renderer/framebuffer and use nearest-neighbor enlargement. Every screenshot needs meaningful alt text or an adjacent caption that tells the reader what state is visible and why it matters.
7. Mechanical drawings must distinguish **conceptual/manual artwork** from manufacturing drawings.
8. Source API documentation is Doxygen-compatible; public declarations carry a concise `@brief` plus parameters/return semantics where relevant.
9. README-style documents end without a footer.

> [!IMPORTANT]
> Documentation must not turn unmeasured hardware characteristics into verified facts. The final PA8/PA9 GPIO routing and interrupt-driven digital SYNC/RST firmware path are implemented; comparator thresholds, external-SYNC capture latency/jitter, electrical output levels, and related bench behavior remain HIL measurements on representative hardware. Timer Input Capture remains an escalation path only if measured timing justifies it.

## Manual assets

The SVGs in [`manual-source/assets/`](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets) are deliberately source-controlled plain SVG rather than embedded binary artwork. Current prepared illustrations:

- [`front-panel-anatomy.svg`](https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/front-panel-anatomy.svg) — numbered cobalt-blue front-panel key over the KiCad-derived panel artwork ([`assets/front-panel/clock-front-panel.svg`](https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/assets/front-panel/clock-front-panel.svg))
- [`front-panel-anatomy-print.svg`](https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/front-panel-anatomy-print.svg), [`front-panel-print.svg`](https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/front-panel-print.svg) — black-on-white line drawings of the same panel for the printed manual, with and without callouts
- [`operating-modes.svg`](https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/operating-modes.svg)
- [`timing-swing-phase.svg`](https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/timing-swing-phase.svg)
- [`external-sync-flow.svg`](https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/external-sync-flow.svg)
- [`persistence-ab.svg`](https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/persistence-ab.svg)
- [`simulator-scope.svg`](https://github.com/southsignallab/eurorack-clock-firmware/raw/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/manual-source/assets/simulator-scope.svg)


Additional engineering references:

- [`V1_FORWARD_COMPATIBILITY.md`](V1-Forward-Compatibility) - V1 migration constraints.
- [`qualification/V1_ACCEPTANCE.md`](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/qualification/V1_ACCEPTANCE.md) - objective physical timing acceptance criteria.
- [`qualification/V1_BENCH_MATRIX.md`](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/qualification/V1_BENCH_MATRIX.md) - repeatable V1 bench configurations.
- [`qualification/HIL_CAPTURE_FORMAT.md`](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/qualification/HIL_CAPTURE_FORMAT.md) - normalized edge-capture format and analyzer workflow.
- [`qualification/v1_qualification.json`](https://github.com/southsignallab/eurorack-clock-firmware/blob/a387d73270b74f9b28c99c5391d4d6b7813cf735/docs/qualification/v1_qualification.json) - machine-readable physical qualification ledger.
