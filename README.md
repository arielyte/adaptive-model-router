# Adaptive Model Router

Choose the right AI model for the job, not just the most powerful one.

Adaptive Model Router is a reusable Agent Skill for ChatGPT Work, Codex, Claude, Claude Code and other compatible agents. It helps you choose a model, reasoning effort and speed while protecting quality and saving usage.

## How it works

Think of ChatGPT Work (or another planning chat) as your **Control Room**: the place where you plan projects, decide what to build and either carry out the work or hand it to a coding agent.

```mermaid
flowchart TD
    A["Control Room: plan the task"] --> B["Adaptive Model Router: assess the task"]
    B --> C{"Who will do the work?"}
    C -->|Coding agent| D["Recommend model and settings + implementation prompt"]
    C -->|Control Room itself| E{"Would switching materially help?"}
    E -->|Yes| F["Recommend a switch before implementation"]
    E -->|No| G["Continue with current model"]
    D --> H["Execute and reassess at meaningful milestones"]
    F --> H
    G --> H
```

### 1. When the Control Room hands work to Codex or Claude Code

Ask your planning agent to prepare an implementation prompt. The skill evaluates which available model is best suited to that task and includes the recommended model, reasoning effort and speed alongside the prompt.

For example, a complex architectural decision might warrant a frontier model at high reasoning effort. A well-defined implementation with reliable tests might only need a balanced model at medium effort.

Select the recommended configuration in your coding agent, then run the prompt. The execution agent can use the skill again at major milestones if the work changes substantially.

### 2. When the Control Room does the work itself

Before substantial implementation, the skill checks whether the current model is a good fit.

- If switching would meaningfully improve quality or save substantial usage without sacrificing results, it recommends a model and settings before the expensive phase.
- If the current configuration is suitable, the task is small, or the savings are negligible, it simply continues working.

During longer tasks it reassesses silently at natural checkpoints. If a switch becomes worthwhile, it provides a short handoff so you can resume without repeating completed work.

### 3. When working directly in a coding agent

You can also use the skill without a Control Room. Ask the coding agent to evaluate the task before implementation, or invoke the skill explicitly (for example, `$adaptive-model-router` in Codex).

If the Control Room already supplied a well-supported model recommendation, reuse it rather than repeating the same research unnecessarily.

## How it chooses a model

The skill considers the work still remaining, required quality, complexity, tools, available models, usage, switching overhead and potential rework.

It checks current official model catalogs, release notes and capabilities when relevant information is missing or stale. It can compare new and existing OpenAI, Anthropic, Google and other available models, including local and specialized models. It does not depend on a fixed ranking or assume that a newly announced model is available on your account.

It recommends a cheaper configuration only when comparable quality is reasonably expected and the **absolute savings are meaningful**. A large percentage saving on a tiny task is still a tiny saving. Recent verified model information can be reused to avoid spending more usage researching models than the switch would save.

| Situation | What the skill should do |
| --- | --- |
| Premium model correcting a typo | Keep the current model and finish |
| Architecture settled; substantial routine implementation remains | Consider a lower-cost model or effort setting |
| Many identical edits | Consider a script instead of more AI inference |
| Difficult bug survives several attempts | Reassess the approach and consider escalation |
| Missing credentials or permissions | Address the access blocker, not the model |
| Task nearly finished or equivalent quality uncertain | Keep the current model |

## Install

### ChatGPT Work or Claude / Cowork

Download [adaptive-model-router.zip from the latest release](../../releases/latest) and upload it through your client's custom skills interface, if available. Skill installation and activation depend on your client and account.

### Codex or other compatible CLI

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/arielyte/adaptive-model-router.git ~/.agents/skills/adaptive-model-router
```

### Claude Code

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/arielyte/adaptive-model-router.git ~/.claude/skills/adaptive-model-router
```

To update a Git-based installation, run `git pull --ff-only` inside the installed skill directory.

## Personal instructions (recommended)

Add the following to your planning agent's personal instructions to encourage consistent use:

> When acting as my Control Room, use the adaptive-model-router skill for substantial work. Before preparing an implementation prompt for Codex, Claude Code or another execution agent, evaluate the best available model, reasoning effort and speed for the task using current authoritative model information. Include the recommended configuration with the prompt. When implementing work yourself, assess the current configuration before substantial execution. Recommend a switch only if it would materially improve quality or save meaningful usage without compromising results. Otherwise proceed normally. Reassess silently at meaningful milestones, reuse recent model information and provide a concise handoff when a switch is worthwhile.

## Limitations and status

This is an advisory skill, not a model-control API. It recommends a configuration; you select it in your client. It cannot guarantee access to live usage data, every model, or automatic switching. Savings and quality judgments are estimates unless measured. Cross-provider handoffs require authorization and compatible tools.

v1.0.0 is available. The package has been structurally checked, and initial simulated routing trials have been reported. Real-world usage savings, automatic activation and reliable cross-client behavior still need validation.

See [SKILL.md](SKILL.md) for the full decision policy.
