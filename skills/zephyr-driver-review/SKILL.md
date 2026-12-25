---
name: zephyr-driver-review
description: >-
  Multi-agent upstream review for Zephyr driver, SoC, devicetree, binding, and
  board commit series. Dispatches parallel specialist auditors with peer-driver
  comparison, optional reference-code/TRM verification, standalone compliance
  checks, prose tightening, and incremental re-review after fixes. Use when
  reviewing Zephyr driver commits or PRs, comparing against in-tree peer
  drivers or a Linux/vendor reference, or re-checking fixes on a branch.
---

Review a Zephyr driver/SoC/board commit series to upstream maintainer standards
using parallel, read-only specialist subagents grounded in
[`references/driver-knowledge.md`](references/driver-knowledge.md), followed by
empirical cross-checking before reporting.

## Mode Selection

- **Full review** (initial pass or explicit fresh audit): run Steps 1–4.
- **Incremental re-review** ("check what remains" / "already fixed"): run Step 5.
- **Knowledge capture** (after a review surfaces a new reusable Zephyr driver
  trap): append the verified rule to
  [`references/driver-knowledge.md`](references/driver-knowledge.md) under the
  matching topic heading.

## Full Review Process

### 1. Pin Range and Classify Diff Surface

1. Resolve the base revision (`upstream/main`, merge-base, or user-specified SHA)
   and list all commits in `<base>..HEAD` with `git log --stat`. Confirm the
   range is non-empty and check `git status -sb`.
2. Classify touched files into surfaces:
   - **C / Kconfig / CMake**: `drivers/`, `soc/`, `subsys/`, `include/` (non-dt-bindings).
   - **DT / Bindings / Board / Docs**: `dts/`, `include/zephyr/dt-bindings/`, `boards/`, `MAINTAINERS.yml`.
   - **External reference** *(conditional)*: only when the user names a reference
     directory (e.g., `../reference/linux`) or datasheet/TRM. If it lives outside
     the workspace, inspect directory layout once with user-approved access and
     have subagents read reference files directly via `read_file`.

*Done when*: base SHA, commit SHAs, file-to-surface map, and 3–5 in-tree peer
drivers in the same subsystem/arch are identified.

### 2. Dispatch Parallel Specialist Subagents

Read [`references/agents.md`](references/agents.md) and
[`references/driver-knowledge.md`](references/driver-knowledge.md), then launch
fresh, read-only subagents in parallel—one per active surface:

1. **Compliance, Commits & Prose Auditor** (always).
2. **API, C/MISRA & Peer Driver Auditor** (when C/H/Kconfig/CMake files change).
3. **DT, Bindings & File Standards Auditor** (when DT/bindings/headers/boards/MAINTAINERS change).
4. **Reference Hardware & Provenance Auditor** (only when an external reference
   is provided).

If the user asks for a focused second pass (e.g., interface/MISRA, binding
schema, or prose tightening), dispatch only the requested auditors on fresh
contexts so prior assumptions do not carry over.

*Done when*: every dispatched subagent has returned severity-graded findings
with exact `file:line` references and peer or schema evidence.

### 3. Cross-Check and Run Standalone Verification

Do not forward unverified subagent claims. Before writing the report:

1. Run the standalone checks in [`references/checks.md`](references/checks.md)
   against current `HEAD` (`checkpatch.pl` per commit, `dts-linter`,
   `cpp`+`dtc`+`edtlib`, `kconfig_style.py`, `clang-format` on new/touched hunks,
   ASCII and external-reference scan).
2. Re-read live lines for every **Critical** and **Major** finding and verify
   against Zephyr's actual tooling (`edtlib.py`, `gen_defines.py`,
   `check_compliance.py`) to eliminate false positives.
3. Deduplicate overlapping findings across subagents and note any finding
   independently confirmed by multiple auditors.

*Done when*: every Critical/Major item is confirmed against live `HEAD` and
Zephyr scripts, and exact tool results (including skipped checks such as
`west build` or missing venv packages) are recorded.

### 4. Deliver Structured Review Report

Present findings in this order:
1. **Verdict & Verification Scope**: counts by severity (`Critical / Major / Minor / Nit`), what tools ran and passed, and explicitly what was not run (e.g., `west build`, full `check_compliance.py`, hardware test).
2. **Critical & Major Findings**: grouped by dimension (Interface/API, C/MISRA, DT/Bindings, Hardware/Provenance, Commits), each with clickable `file://` links, peer comparison or rule citation, and concrete fix.
3. **Minor & Nit Findings**: concise list, including side-by-side rewrites for verbose/redundant comments, binding descriptions, Kconfig help, docs, and commit messages.
4. **Peer Driver Comparison Table**: side-by-side matrix against 3–5 in-tree peers.
5. **Prioritized Action Order**: must-fix upstream blockers vs optional polish.

Keep the working tree untouched during review. Edit files only when the user
explicitly asks to apply fixes; never add or modify `Signed-off-by:` trailers.

## 5. Incremental Re-Review Mode

When the user reports fixes on the same branch:

1. Run `git log --stat <base>..HEAD` and read every updated file in full (or
   every updated hunk for large files).
2. Check off every previously reported Critical, Major, and Minor item as
   **Resolved** or **Remaining** against current `HEAD`.
3. Audit newly introduced lines for fresh regressions (stale commit messages,
   asymmetric `#ifdef` guards, non-ASCII characters, YAML merging/formatting
   quirks, new MISRA issues).
4. Re-run [`references/checks.md`](references/checks.md).
5. Report succinctly: resolved items, remaining items (with severity), any
   newly introduced issues, and exact tool results.
