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
