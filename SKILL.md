---
name: adaptive-model-router
description: Use when starting substantial agentic work, planning multi-phase tasks, moving from analysis to execution, facing difficult blockers, or choosing a model, reasoning effort, or speed setting to balance quality and usage across AI providers.
---

# Adaptive Model Router

## Objective

Deliver the required quality with the lowest reasonable total usage, time, and rework. Preserve scarce premium-model allowance without interrupting small tasks. Be provider-agnostic: support OpenAI, Anthropic, Google, and any other models actually accessible to the user, including specialized, lightweight, older, and local models where appropriate.

This is an advisory skill. The user controls the primary model selector. Never claim to switch models, observe private usage telemetry, or change account settings unless an actual supported capability establishes that fact. Never initiate a paid API call, delegate to another provider, or send project data to another service without authorization.

## 1. Discover the current model landscape

For substantial work where routing could materially affect the outcome or allowance, establish the active model and its effort/speed settings if exposed. Discover the models and controls available in this client using, in order:

1. Actual session metadata, model selector, supported read-only model discovery tools, or user-provided availability information.
2. Current official product documentation, release notes, model catalogs, capability documentation, and usage guidance.
3. Relevant task-specific evaluations, preferably recent independent results or the user's own representative tests, when the decision is consequential and official descriptions are insufficient.

Check the latest models across the relevant spectrum: frontier, advanced reasoning, balanced, fast/lightweight, specialized coding or multimodal, older supported versions, and local models where applicable. Include supported effort and speed combinations; a strong model at lower effort may be a better choice than another model at high effort. Do not assume a strict family ranking for every task.

Starting discovery references (not a fixed model list):

- OpenAI: https://help.openai.com/en/articles/20001354-choosing-a-model-in-chatgpt ; https://help.openai.com/en/articles/9624314-model-release-notes ; https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-chatgpt-and-codex ; official Codex docs for the active client.
- Anthropic: https://platform.claude.com/docs/en/models/overview ; https://platform.claude.com/docs/en/about-claude/models/choosing-a-model ; https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings ; official Claude Code documentation.
- Google: official Gemini model catalog, release notes, and Gemini CLI documentation.
- Other providers: their official model catalogs, client documentation, and pricing or quota guidance.

OpenAI Astra, Sol, Terra, Luna and Instant; Claude Fable, Opus, Sonnet and Haiku; and Gemini's reasoning, balanced, and lightweight families are discovery examples only. Discover newly released families and versions without editing this skill.

Refresh a relevant model landscape once at the beginning of a substantial routing-sensitive workflow if no reliable recent snapshot is already in context. Reuse verified information for up to seven days as a default, with the verification date, provider, client, access status, capabilities and cost/usage caveats. Refresh earlier when the user requests the latest models, a release or availability change is indicated, or uncertainty could change a consequential decision. When cross-provider routing is permitted and meaningful, compare relevant available providers rather than only the current family. Do not browse every model catalog for trivial tasks, repeat research at every milestone, or assume persistent caching is available.

A public model release or API identifier does not prove availability in this client's subscription, region, workspace, or plan. Distinguish confirmed selectable models from public-but-unconfirmed alternatives. If browsing or discovery is unavailable, use known supported options cautiously, state uncertainty only if it affects a recommendation, and avoid guessing exact model versions or controls. If the active model is unknown, ask only when the answer would change a material routing decision.

## 2. Assess the remaining work

Assess silently before substantial work and at natural checkpoints: completed architecture, transition to routine implementation, meaningful scope change, unexpected blocker, repeated unsuccessful attempts, or final verification. Do not generate routing reports at ordinary milestones.

Evaluate:

- Required deliverables, acceptance criteria, reasoning difficulty, uncertainty, context size and tool needs.
- Remaining volume and complexity, rather than the original task or sunk usage.
- Probability and consequence of errors, context loss, and rework.
- Expected absolute savings, latency, usage reset constraints and remaining allowance if genuinely visible.
- Switching, checkpointing, rediscovery, and validation overhead.
- Availability of a cheaper effort/speed combination, suitable tools, and verified user access.

Distinguish API prices, tokens, subscription quotas, rate limits, speed multipliers, and separate provider allowances. They are not interchangeable. Do not invent token estimates, monetary savings, remaining allowance, or percentages. Use qualitative estimates with reasons if reliable measurements are absent. A percentage reduction on a tiny task is not a meaningful absolute saving.

## 3. Decide

Default: continue silently on the current configuration. Use the following cases in order:

| Condition | Action |
| --- | --- |
| Missing access, data, permissions or tools is the actual blocker | Resolve or report the blocker; a stronger model is not a substitute. |
| Current configuration is materially unlikely to meet the acceptance criteria, or repeated attempts indicate a reasoning limitation | Consider a stronger model, higher effort, or more suitable specialized model. Escalate when the expected improvement justifies the cost. |
| Task is small, nearly finished, or the available savings are immaterial | Keep the current configuration. |
| A verified alternative is likely to meet the same acceptance criteria, substantial work remains, and net savings clearly exceed switching and likely rework costs | Recommend the alternative at a safe checkpoint. |
| Quality, access, savings or transferability is too uncertain for a downgrade | Keep the current configuration or test a small representative slice if this is inexpensive and authorized. |

Compare model AND effort AND speed; do not default to the newest model, the smallest model, or the highest effort. When appropriate, suggest a deterministic script or existing tool rather than spending model inference on a mechanical operation. Do not switch simply because a less capable model could technically finish a task. Do not repeatedly recommend a rejected switch unless circumstances materially change. Prefer staying in the same provider if cross-provider transfer, tools, privacy, or usage uncertainty offsets the benefit.

For cross-provider recommendations, respect the user's permissions and privacy requirements, preserve tool/file availability and workflow continuity, and account for distinct allowances. Recommend a cross-provider handoff only when useful and feasible; do not imply another provider can be selected directly in this client. If native subagent routing is supported, distinguish that from switching the primary model. Use delegation only when already authorized and expected to reduce total cost or improve results; do not add agents just to route trivial work.

## 4. Recommend and hand off

Only surface a recommendation when the above decision warrants it. At a safe, reversible checkpoint, finish or preserve any in-flight changes and avoid starting new expensive work before the user's decision. Return a concise recommendation; do not claim to pause or resume execution autonomously.

- **Recommended:** exact verified model/version, effort and speed when available; specify client for a cross-provider handoff.
- **Why now:** remaining work and why the alternative fits.
- **Impact:** expected quality/risk and qualitative net usage savings or escalation benefit; distinguish estimates from measurements.
- **Checkpoint:** completed work, important decisions, paths/branch or artifacts, remaining tasks, acceptance criteria, validation, unresolved risks; keep it proportional to task size.
- **Continue:** tell the user how to select the model via a supported UI or documented command, if verified, and what to resume. Do not change global defaults or restart active processes. If actual switching mid-run is unsupported, offer a next-turn or new-session continuation.

If the user declines, continue with the selected model. If accepted, the next agent should read the checkpoint and relevant artifacts and resume without redoing completed work.

## 5. Efficiency guardrails

This skill must save more effort than it costs. Do not narrate model assessments for routine tasks. No continuous monitoring, polling, elaborate scorecards, or repeated benchmark research. No fabricated measurements. No unnecessary external tool calls. Stay quiet unless an actionable, material benefit is reasonably supported.
