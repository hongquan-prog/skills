# Agent Skills

Reusable agent skills for Zephyr RTOS and embedded development.

## Available Skills

| Skill | Description |
| --- | --- |
| [`zephyr-driver-dev`](skills/zephyr-driver-dev/SKILL.md) | Upstream-first implementation workflow for Zephyr driver, SoC, devicetree, binding, and board bringup work grounded in shared upstream rules and local verification before review. |
| [`zephyr-driver-review`](skills/zephyr-driver-review/SKILL.md) | Multi-agent upstream review for Zephyr driver, SoC, devicetree, binding, board, and test commit series with peer-driver comparison, test standards audit, optional reference/TRM verification, standalone compliance checks, and incremental re-review. |

## Installation

Install with the Skills CLI:

```bash
npx skills add hongquan-prog/skills
```

Or copy skill directories directly into `~/.agents/skills/`:

```bash
cp -r skills/zephyr-driver-dev skills/zephyr-driver-review ~/.agents/skills/
```
