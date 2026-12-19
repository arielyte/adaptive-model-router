# Adaptive Model Router

A provider-agnostic Agent Skill for choosing AI models, reasoning effort, and speed without wasting premium usage or interrupting routine work.

## What it does

- Recommends model upgrades or downgrades only when the expected benefit is material.
- Evaluates remaining work, quality requirements, usage, risk, rework, and context-transfer overhead.
- Discovers current models and supported settings from authoritative sources instead of relying on a fixed model list.
- Considers OpenAI, Anthropic, Google, other providers, and local or specialized models where available.
- Preserves a concise continuation checkpoint when recommending a change.
- Stays silent for small tasks, negligible savings, or work that is nearly complete.

## Install

### ChatGPT Work or Claude / Cowork

Download `adaptive-model-router.zip` from the [latest release](../../releases/latest), then upload it using the custom skills interface, if available on your account. Custom skill support and activation vary by client and plan.

### Codex or other Agent Skills-compatible CLI

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/arielyte/adaptive-model-router.git ~/.agents/skills/adaptive-model-router
```

### Claude Code

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/arielyte/adaptive-model-router.git ~/.claude/skills/adaptive-model-router
```

To encourage consistent activation, add this to your agent's personal instructions:

> Apply the adaptive-model-router skill during substantial agentic work. Silently reassess model and reasoning suitability at meaningful milestones. Recommend changes only when materially beneficial, and preserve a continuation checkpoint.

## Example decisions

| Situation | Recommendation |
| --- | --- |
| Premium model correcting a typo | Stay on the current model |
| Architecture finalized; extensive routine implementation remains | Consider a less expensive suitable model |
| Balanced model repeatedly fails on a complex reasoning problem | Consider escalation |
| Task almost complete or alternative quality uncertain | Stay on the current model |

## Limitations

This is an advisory skill, not a model-control API. It cannot guarantee access to real-time usage telemetry, model availability, or automatic switching. The user selects the primary model. Estimates are qualitative unless supported by measurements. Cross-provider transfers require authorization and compatible tools.

## Status

Initial v1.0 draft. The skill package has been structurally checked; independent behavioral testing and cross-client installation verification remain pending.
