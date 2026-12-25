# Agent Skills

Reusable agent skills for Zephyr RTOS and embedded development.

## Available Skills

| Skill | Description |
| --- | --- |
| [`zephyr-driver-review`](skills/zephyr-driver-review/SKILL.md) | Multi-agent upstream review for Zephyr driver, SoC, devicetree, binding, and board commit series with peer-driver comparison, optional reference/TRM verification, standalone compliance checks, and incremental re-review. |

## Installation

Install with the Skills CLI:

```bash
npx skills add hongquan-prog/skills
```

Or copy a skill directory directly into `~/.agents/skills/`:

```bash
cp -r skills/zephyr-driver-review ~/.agents/skills/
```
