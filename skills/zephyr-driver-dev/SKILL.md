---
name: zephyr-driver-dev
description: >-
  Upstream-first implementation workflow for Zephyr driver, SoC, devicetree,
  binding, and board bringup work. Use before writing, porting, or extending a
  Zephyr driver, interrupt controller, DT binding, SoC DTSI, or board DTS—especially
  when referencing Linux or vendor sources/TRMs.
---

Implement Zephyr drivers, SoC definitions, devicetree bindings, and board
support to upstream maintainer standards from the start—reading shared rules
before writing code and verifying locally before handing off to review.

## 1. Load Standards and Anchor on In-Tree Peers

1. Read the repository's `AGENTS.md` and the shared standards in
   [`../zephyr-driver-review/references/driver-knowledge.md`](../zephyr-driver-review/references/driver-knowledge.md)
   **before designing or writing any code**.
2. Inspect 3–5 comparable in-tree peer drivers, bindings, and SoC `.dtsi` files
   in the same subsystem and architecture. Check recent commit prefixes with
   `git log --format=%s -20 -- <path>`.
3. Decide architecture up front against `driver-knowledge.md` §1–§4:
   - Public vs private header placement and Kconfig dependency symmetry.
   - MMU-safe MMIO mapping, disjoint `reg` windows, init priorities, and
     spinlock boundaries (no cross-subsystem nested spinlocks).
   - Binding hierarchy, `reg-names` (underscores), phandle `target-compatibles`,
     property bounds, and SoC `/soc` unit-address ordering.

*Done when*: design choices are settled against `driver-knowledge.md` and named
in-tree peers before editing files.

## 2. Audit External References and Hardware Tables *(Conditional)*

Run this step whenever porting from a Linux tree, vendor HAL, datasheet, or
schematic:

1. Check exact SPDX headers on every reference file before reading code. Keep
   strict clean-room isolation from `GPL-2.0-only` files (no copied code,
   comments, structs, or unique macro names into `Apache-2.0` Zephyr files).
2. Write a short read-only Python script (never eyeball large tables) to verify
   register bases/sizes, MMIO disjointness with sibling drivers, bank/bit
   offsets, IRQ mappings, direction/pull polarities, and board input bias
   defaults (e.g., Linux `direction_input` leaving reset pulls vs Zephyr
   `BIAS_DISABLE`).

*Done when*: license boundaries are verified and every hardware table is
programmatically checked with zero overlaps or offset errors.

## 3. Implement in Clean, Bisectable Commits

1. Split the work into logical, self-contained commits that each build and
   validate on their own (e.g., provider/INTC -> driver + bindings -> SoC
   `.dtsi` -> board `.dts`/`.yaml`/docs). Keep orthogonal `MAINTAINERS.yml`
   changes and unrelated cleanups out of the series.
2. Follow `driver-knowledge.md` §1–§7 while writing C, Kconfig, CMake, YAML,
   DTS, RST, and tests—especially explicit boolean comparisons, casting
   unsuffixed DT integer macros, `COND_CODE_1` over constant ternaries, pure
   ASCII, terse tree-native prose with zero external-OS mentions, and
   restraint with submitted tests (prefer existing generic suites; keep
   white-box/internal-coupled harnesses out of the PR).
3. Follow `AGENTS.md` commit formatting (75-column wrap, subsystem prefix,
   concrete rationale and testing scope, single `Assisted-by:` trailer). Never
   add, copy, or modify `Signed-off-by:` trailers yourself.

*Done when*: every commit is scoped, bisectable, and consistent with its commit
message.

## 4. Self-Check Before Review or Submission

1. Run all applicable standalone checks in
   [`../zephyr-driver-review/references/checks.md`](../zephyr-driver-review/references/checks.md)
   from the Zephyr repo root. Place **all build and temporary check outputs
   under `./build`** (never `/tmp`), and remove temporary check subdirectories
   when finished.
2. Build target samples/tests (`west build -b <board> <sample> -d build`) and
   run `./scripts/ci/check_compliance.py` when the environment supports them.
3. Record honestly what was built, tested on hardware, or not run in the final
   summary (and commit body when appropriate). For an independent fresh-context
   audit after implementation, run `zephyr-driver-review`.

*Done when*: every applicable check in `checks.md` passes with zero errors or
warnings, and exact verification scope is reported.
