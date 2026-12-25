# Specialist Subagent Dispatch Rubrics

Pass each dispatched subagent: (1) its role section below, (2) the relevant
sections of [`driver-knowledge.md`](driver-knowledge.md), (3) the base SHA,
commit SHAs, and owned files, and (4) explicit instruction not to modify any
files. Require severity (`Critical`, `Major`, `Minor`, `Nit`), exact
`file:line`, and peer/schema evidence for every finding.

## 1. Compliance, Commits & Prose Auditor
- **Dispatch**: Always.
- **Owns**: All commits in `<base>..HEAD`, `MAINTAINERS.yml`, Kconfig/CMake/YAML/RST hygiene, comments and descriptions across all touched files.
- **Knowledge sections**: §5 (Tree-native prose), §6 (Commits & `MAINTAINERS.yml`), plus `AGENTS.md` commit/SPDX/sorting/release-notes rules.
- **Deliverables**: Per-commit subject/body/trailer/bisectability check, external-OS mention scan, concrete side-by-side rewrites for verbose or redundant prose.

## 2. API, C/MISRA & Peer Driver Auditor
- **Dispatch**: When `drivers/`, `soc/`, `subsys/`, or non-dt-bindings `include/` files change.
- **Owns**: C sources, SoC/subsystem headers, `Kconfig.*`, `CMakeLists.txt`.
- **Knowledge sections**: §1 (API & Layering), §2 (MMIO/MMU/Concurrency), §3 (Zephyr C & MISRA traps).
- **Mandatory legwork**: Inspect 3–5 comparable in-tree peer drivers in the same subsystem and architecture and include a side-by-side comparison table.

## 3. DT, Bindings & File Standards Auditor
- **Dispatch**: When `dts/`, `include/zephyr/dt-bindings/`, `boards/`, or `MAINTAINERS.yml` change.
- **Owns**: `dts/bindings/`, `include/zephyr/dt-bindings/`, `dts/<arch>/`, `boards/`.
- **Knowledge sections**: §4 (DT, Bindings & File Conventions), §5 (Tree-native prose).
- **Mandatory legwork**: Validate bindings and DTS empirically against `edtlib.py`, `dtc`, and `dts-linter`; compare naming, binding schemas, and SoC `.dtsi` structure against 3–5 peer SoCs.

## 4. Reference Hardware & Provenance Auditor *(Conditional)*
- **Dispatch**: Only when the user provides a reference repo (e.g., `../reference/linux`) or hardware TRM.
- **Knowledge sections**: §5 (Reference Porting & Provenance).
- **Mandatory legwork**: Run a read-only Python script to verify all register addresses/sizes, bank/bit offsets, multi-register overflows, encoding tables, and duplicate signal collisions; inspect reference SPDX headers for GPL-only boundaries.

## 5. Tests & Verification Standards Auditor *(Conditional)*
- **Dispatch**: When `tests/` or `samples/` files change, or when a PR adds major new functionality or behavior changes (to verify both missing required tests and over-engineered/unnecessary submitted tests).
- **Owns**: `tests/`, `samples/`, test `CMakeLists.txt`, `tests.yaml`, overlays, mocks/emulators, and testing claims in commit messages.
- **Knowledge sections**: §7 (Test Appropriateness, Scaffolding & Upstream Test Standards), plus `doc/contribute/contributor_expectations.rst` ("Test the change") and `AGENTS.md` test restraint rules.
- **Mandatory legwork**:
  - Inspect 3–5 peer test suites under `tests/drivers/<subsys>/` (or `tests/subsys/`) to compare scope, size, and reuse of existing generic suites.
  - Audit each added or modified test for: (1) necessity and cost vs. `AGENTS.md` test restraint, (2) intrusive scaffolding or coupling to driver internals (`HEADER_FILE_ONLY`, `#include "*.c"`, macro-hijacked MMIO, `static` state access, white-box re-entrancy/write-count/register-magic assertions), (3) cross-test state leakage under `CONFIG_ZTEST_SHUFFLE` / `CONFIG_ZTEST_REPEAT`, (4) false-positive mocks, and (5) regressions to other platforms when editing shared test suites.
  - Emit an explicit **Keep / Trim / Drop** recommendation per test suite.
