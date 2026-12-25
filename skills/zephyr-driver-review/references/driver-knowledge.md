# Zephyr Driver Review Knowledge Base

Reusable review lessons distilled from upstream Zephyr driver, SoC, devicetree,
and binding reviews. Keep each entry concrete (what fails, why, and the Zephyr
idiom); append new lessons under the matching section after future driver PRs.

---

## 1. Subsystem API & Layering Boundaries

- **Isolate peripheral drivers from provider internals**: Peripheral drivers
  (e.g., UART, SPI, I2C) must call only the subsystem's public API
  (`<zephyr/drivers/pinctrl.h>`, `clock_control.h`, `reset.h`). Never import
  SoC-private headers/macros, assert vendor provider compatibles, or hardcode
  provider-specific Kconfig symbols inside a peripheral driver.
- **Keep headers included by public subsystem headers clean** (e.g.,
  `soc/*/pinctrl_soc.h` included by `<zephyr/drivers/pinctrl.h>`):
  - Wrap in `#ifdef __cplusplus extern "C" { #endif` and
    `/** @cond INTERNAL_HIDDEN */ ... /** @endcond */`.
  - Give typedef'd structs an explicit tag (`typedef struct <vendor>_...`).
  - Prefix driver-shared constants with `<VENDOR>_<SUBSYS>_*` (not broad
    `<VENDOR>_*` names that collide across drivers) and internal DT helper
    macros with `Z_<VENDOR>_<SUBSYS>_*`.
  - Move macros used only by the `.c` driver out of the shared header.
- **Kconfig dependency symmetry**:
  - If a driver depends on a SoC-specific header (e.g., `soc/<v>/<series>/pinctrl_soc.h`),
    gate its Kconfig with `depends on SOC_SERIES_...` (until a shared common
    header exists) alongside `DT_HAS_*_ENABLED`.
  - For optional subsystem hooks on peripherals (e.g., optional pinctrl), use
    `select PINCTRL if $(dt_compat_any_has_prop,$(DT_COMPAT_...),pinctrl-0)`
    and guard `#include`, struct fields, init calls, and DT instantiation macros
    symmetrically with `#ifdef CONFIG_PINCTRL`.
  - When a driver requires a vendor pinctrl provider, `select PINCTRL` (letting
    the provider's `default y` enable it) and guard with
    `BUILD_ASSERT(IS_ENABLED(CONFIG_PINCTRL_<VENDOR>))`; avoid `select`ing a
    user-visible driver symbol that has `depends on` (`doc/build/kconfig/tips.rst`).
  - Enable core SoC providers (such as `CLOCK_CONTROL`) via `configdefault` in
    `soc/.../Kconfig.defconfig` rather than relying on transitive selection by
    optional peripherals (e.g., `SERIAL`), and never override a global kernel
    Kconfig `choice` (such as `CPU_LOAD_BACKEND`) from a SoC `Kconfig.defconfig`
    to work around a generic kernel bug.
- **No console logging during early console init**: Console UART init and early
  clock/pinctrl enable paths it calls must propagate errors rather than logging
  through the console being initialized.
- **Vendor-Specific API Placement Policy (`doc/develop/api/vendor_interfaces_policy.rst`)**:
  Do not expose arbitrary vendor helper APIs under public `include/zephyr/`
  without justification. For a separate hardware interrupt-router IP block
  (independent MMIO/DT `interrupt-controller` node, e.g., STM32 EXTI or Renesas
  RZ TINT), splitting the driver under `drivers/interrupt_controller/` with a
  clean header (`extern "C"`, minimal coupling to `gpio.h`) in
  `include/zephyr/drivers/interrupt_controller/` (or `soc/<vendor>/include/` if
  SoC-private) is established upstream practice. An internal helper sharing the
  same GPIO register block belongs inside `drivers/gpio/` with a private header
  (e.g., `gpio_xlnx_ps.h`).
- **Optional DT phandles & readiness errors**: Always guard optional DT
  phandles with `DT_NODE_HAS_PROP(...)` before expanding `DT_PHANDLE(...)`.
  Distinguish `dev == NULL` (not wired in DT → `-ENOTSUP`, or `0` on disable)
  from `!device_is_ready(dev)` (init failed → log `LOG_ERR_DEVICE_NOT_READY(dev)`
  and return `-ENODEV`).
- **Validate API inputs & state atomically**: Check `NULL` pointers before
  dereferencing (`dev`, `port`, output pointers, array pointers when count
  `> 0`; MISRA Dir 4.14), allow count `== 0` as a no-op where expected, and
  validate the entire pin/config set before writing any hardware register so a
  bad entry never leaves hardware half-configured.

## 2. MMIO, MMU, Init Ordering & Concurrency

- **MMU-safe MMIO mapping**: Never dereference raw `DT_REG_ADDR()` on MMU
  architectures (ARM64, x86, RISC-V MMU). Use `DEVICE_MMIO_*` for single/named
  device regions or `device_map()` into `mm_reg_t` for device-less `SYS_INIT`
  controllers (works under both `CONFIG_MMU=y` and `CONFIG_MMU=n`).
- **Avoid monolithic `reg` windows; use `syscon` for shared register banks**:
  Split disjoint register blocks whose gaps contain unrelated peripherals into
  named sub-regions (`reg` + `reg-names`) and `BUILD_ASSERT` each block's
  minimum size—or, when multiple controllers share one SoC register bank
  (e.g., HHI/RTI for clocks, pinctrl, resets, power), model a parent `syscon`
  node matching upstream DT (`select SYSCON`, `configdefault SYSCON_INIT_PRIORITY`,
  and `BUILD_ASSERT(CONFIG_SYSCON_INIT_PRIORITY <= CONFIG_<SUBSYS>_INIT_PRIORITY)`)
  so the bank has one MMIO owner and never collides under `CONFIG_KERNEL_DIRECT_MAP=y`.
- **Early init priority safety**: When a provider initializes via
  `SYS_INIT(..., PRE_KERNEL_1, 0)`, consumers in `PRE_KERNEL_1` should assert
  `CONFIG_<SUBSYS>_INIT_PRIORITY > 0` when the provider is used, and the
  provider should fail gracefully (`-ENODEV` if unmapped) rather than faulting.
- **Protect shared RMW registers and callback lists on SMP**: Hardware
  registers shared across multiple pins/channels (mux, pull, drive, clock gates,
  reset lines) require a `k_spinlock` around read-modify-write sequences. On
  SMP SoCs, also lock `gpio_manage_callback()` while keeping
  `gpio_fire_callbacks()` unlocked in the ISR so callbacks can remove
  themselves; avoid nesting spinlocks across subsystem calls (e.g., calling
  `pinctrl_configure_pins()` while holding a GPIO domain lock).
- **Bus synchronization & reset-state hygiene for interrupt routers**: On ARM64
  GICv2, call `irq_disable()` on each routed SPI before `IRQ_CONNECT()` (which
  writes `GICD_ICFGRn`, unsafe on boot-enabled SPIs under
  `CONFIG_GIC_SAFE_CONFIG=y`). Clear hardware routing/pin-select,
  trigger/polarity, and glitch-filter registers at init so prior boot stages
  cannot leave stale state. After writing an APB/CBUS interrupt router register
  and before calling `k_irq_clear_pending()` on the GIC, read back the router
  register and issue `barrier_dsync_fence_full()` so posted writes land before
  pending state is cleared.
- **Glitch-free register sequencing & masking**: Program electrical settings
  (pull direction → pull enable, drive strength) before switching pin mux;
  always mask written field values as `((value & mask) << shift)` so future
  callers cannot corrupt neighboring bitfields.

## 3. Zephyr C & MISRA C:2012 Traps

- **64-bit essential-type arithmetic (Rule 10.7)**: Avoid multiplying a 32-bit
  unsigned expression by `sizeof(...)` (`size_t`, 64-bit on ARM64), e.g.,
  `(bit / 32U) * sizeof(uint32_t)`. Compute the 32-bit byte offset first
  (`uint32_t offset = (bit / 32U) * 4U;`) and widen explicitly (`(mm_reg_t)offset`).
- **Unsuffixed DT integer macros (Rules 10.1, 10.3, 10.4)**:
  - `DT_PROP_BY_IDX(...)` expands to an unsuffixed signed literal; cast to
    `(uint32_t)` before bitwise `>>`/`&` or unsigned `<=` comparisons.
  - `DT_ENUM_IDX_OR(...)` expands to signed `int`; cast explicitly when
    assigning to `uint8_t` / `uint16_t` struct fields.
  - `DT_NUM_INST_STATUS_OKAY(...)` and `DT_PROP(...)` sums are signed; compare
    against unsuffixed `1`, not `1U`.
- **Composite casts in compile-time checks (Rule 10.8)**: Avoid
  `(uint32_t)ZERO_OR_COMPILE_ERROR(...)` (casts a composite signed subtraction).
  Cast the single `sizeof` operand before subtracting:
  `((uint32_t)sizeof(char[1 - (2 * (int)!(cond))]) - 1U)`.
- **Constant-condition ternaries (Rule 14.3)**: Prefer preprocessor-time
  `COND_CASE_1(DT_PROP(...), ...)` over nested C ternary chains on `DT_PROP()`.
- **Control flow & arrays (Rules 2.1, 8.9, 9.3, 9.5, 15.7)**:
  - No unreachable fallback `return` when `#if` branches are exhaustive.
  - Terminate every `if ... else if` chain with an `else` (commented if empty).
  - Avoid partially initialized 2D arrays that rely on zero-padding for bounds
    checks; use exact-sized per-bank arrays with explicit `pin_count` (smallest
    width such as `uint8_t` to avoid struct padding bloat).
  - Keep local variables (like `const struct <drv>_config *config`) inside the
    narrowest `#ifdef` branch that references them (Zephyr Rule 50).
- **Macro & header hygiene**: Wrap multi-statement macros in
  `do { ... } while (false)`; include used standard/Zephyr headers explicitly
  in alphabetical order; keep C/H/YAML files pure ASCII (write `uA`, not `µA`).

## 4. Devicetree, Bindings & File Conventions

- **`reg-names` must use underscores in Zephyr**: `scripts/dts/gen_defines.py`
  inserts `reg.name` verbatim into C macro names (`_REG_NAME_<name>_VAL_*`)
  without converting `-` to `_`. Always use underscores (e.g., `"pull_enable"`)
  and never flag them as a DT naming violation.
- **`examples:` in `-common.yaml` merges into every child binding**: `edtlib`
  inherits `examples:` from included common files into every concrete binding.
  Put controller-specific `examples:` only in concrete bindings, formatted as
  YAML literal block scalars (`- |`) with 2-space indentation (`.yamllint`
  forbids literal tabs; never use escaped double-quoted `"\n\t\"..."` strings).
- **Enforce property bounds and phandle targets in binding schemas**:
  `edtlib.py` supports `min:`/`max:`/`min-len:`/`max-len:` on array/int
  properties and `target-compatibles:` on `type: phandle` properties, catching
  miswired phandles and out-of-range encodings even on `status = "disabled"`
  nodes where driver `BUILD_ASSERT`s do not run. When inheriting
  `gpio-controller.yaml`, `ngpios` carries `default: 32`, so `edtlib` rejects
  `max: < 32`; cap at `min: 1` / `max: 32` in YAML and check exact per-bank
  limits with `BUILD_ASSERT`.
- **Place constraints on the right binding node**: Document group-wide rules
  (e.g., mutually exclusive bias properties, omission semantics) on the group
  `child-binding.description`, not under a single property like `pinmux:`.
- **DT header naming & portability**: Match subsystem naming conventions (e.g.,
  `<vendor>-<soc>-pinctrl.h` in `include/zephyr/dt-bindings/pinctrl/`), define
  named `*_SHIFT`/`*_MASK` constants, avoid `ULL` suffixes in cell macros, and
  test headers with both `dtc` and `gcc -Wall -Wextra -Wsign-compare -Wconversion`.
- **Keep SoC DTSI lean and ordered**:
  - Place controller nodes directly inside `/soc` in ascending unit-address
    order, and put `#include "<soc>-pinctrl.dtsi"` at the bottom of the SoC
    `.dtsi` extending `&controller`.
  - Per `doc/hardware/pinctrl/index.rst`, keep only genuinely reusable multi-pin
    states in SoC `*-pinctrl.dtsi` with consistent signal grouping (avoid
    hand-maintaining hundreds of single-pin wrappers or individual GPIO-mode
    states).

## 5. Reference Porting, Provenance & Tree-Native Prose

- **Verify tables programmatically**: Never eyeball large register/bank/pinmux
  tables ported from a reference or TRM. Write a short read-only Python script
  to verify every `(pin, reg_type)` address/bit offset (including multi-register
  overflow), function allowlist bitmask, and duplicate encoding collisions
  (same `(bank, pin, func)` assigned to two signals—reference drivers can have
  bugs that only checking against the TRM catches).
- **License provenance**: Check actual SPDX headers on every reference file
  (distinguish dual-licensed `GPL-2.0+ OR MIT` from `GPL-2.0-only`). Never copy
  code, tables, comments, or even macro names from `GPL-2.0-only` files into
  `Apache-2.0` Zephyr files.
- **Check pull/bias default semantics when porting board DT inputs**: Reference
  Linux GPIO drivers often leave pull registers untouched in `direction_input()`
  (preserving SoC reset-default pulls), whereas Zephyr drivers defaulting to
  `BIAS_DISABLE` actively clear `pull_enable`. Verify board buttons/inputs
  copied without `GPIO_PULL_UP`/`GPIO_PULL_DOWN` against the schematic or
  hardware so they do not float.
- **Tree-native, terse prose**:
  - Describe Zephyr's hardware and contracts directly; never reference external
    OSes or upstream implementation status in code, comments, bindings, or
    commit messages.
  - Prune comments that restate adjacent code or macro signatures, strip heavy
    Doxygen from `@cond INTERNAL_HIDDEN` internal helpers, avoid repeating DT
    sizes/contracts across YAML + Kconfig + C + docs, and keep terminology
    consistent (e.g., `bus clock` vs `peripheral clock`).

## 6. Commit Series & `MAINTAINERS.yml`

- **Keep commit messages synced after review edits**: Whenever a check or
  feature moves between commits during rework, update the commit body so it
  never describes removed code or omits newly added files/assumptions.
- **Release notes & board `*_defconfig` restraint**: Do not add routine new
  driver or bringup board entries to `doc/releases/release-notes-draft.rst`
  (`scripts/release/gen_change_inventory.py` generates inventory entries and
  feature details belong in board docs). Avoid unconditionally enabling
  `CONFIG_GPIO=y` in ARM64 board `*_defconfig` when GPIO samples and tests
  select it themselves.
- **Split orthogonal `MAINTAINERS.yml` changes**: Touching `MAINTAINERS.yml`
  pulls top-level MAINTAINERS/TSC reviewers onto a driver PR; consider placing
  it in the platform bringup PR or a standalone PR. Always verify every `files:`
  glob matches real files and check whether broad globs (`drivers/*/*vendor*`)
  unintentionally claim pre-existing third-party drivers.

## 7. Test Appropriateness, Scaffolding & Upstream Test Standards

- **Earn its place (`doc/contribute/contributor_expectations.rst` + `AGENTS.md`)**:
  New functionality, behavior changes, and hardware-agnostic bug fixes earn
  automated tests of their **public API behavior contracts**. Weigh every
  submitted test against its size, scaffolding, and coupling to internals that
  may change. Separate *how you verify* from *what you submit*: white-box
  harnesses written solely to verify an implementation during development do
  not belong in the PR.
- **Reuse existing upstream suites before adding new ones**: First wire new
  drivers/boards into existing generic suites (`tests/drivers/<subsys>/*_api`,
  `tests/subsys/*`, `tests/drivers/build_all/`). Benchmark any driver-specific
  test directory against 3–5 peer drivers in `tests/drivers/<subsys>/`.
- **Avoid intrusive scaffolding and white-box internal coupling**:
  - Do not mark an upstream driver `.c` file `HEADER_FILE_ONLY TRUE`,
    `#include` a driver `.c` file directly, or macro-hijack `sys_read32` /
    `sys_write32` to reset `static` driver state—refactoring file layout,
    instance naming, or switching to `syscon_read_reg()` breaks such tests.
  - Avoid white-box assertions that lock internal implementation details instead
    of public behavior: synchronous re-entrant API probes inside MMIO hooks to
    inspect internal spinlock/busy windows, exact register write counts,
    internal write-order checks, or hardcoded raw register bitmasks.
- **Test hygiene, isolation, and shared-suite safety**:
  - Use `tests.yaml` (never legacy `testcase.yaml` / `sample.yaml`).
  - Ensure tests are order-independent and repeatable (`CONFIG_ZTEST_SHUFFLE=y`,
    `CONFIG_ZTEST_REPEAT=y`) with no leaked driver/mock state across cases.
  - Check whether RAM-backed MMIO mocks cause false passes by letting read-only
    hardware bits (e.g., PLL lock, busy status) stick after writes.
  - Keep changes to shared test suites (e.g., `test_clock_control.c`) in their
    own commit and verify they do not regress other platforms' return codes
    (such as `-EPERM` or `-EALREADY`).
