---
name: adaptive-model-router
description: Use when preparing a Control Room handoff to Codex CLI or Claude Code, or explicitly invoked in either CLI for model, effort and speed selection. Skip direct ChatGPT Work tasks and ordinary conversations.
---

# Adaptive Model Router

## Objective

Deliver the required quality with the lowest reasonable total usage, time, and rework. Preserve scarce premium-model allowance without interrupting small tasks. Be provider-agnostic: consider any models actually accessible in the selected coding client, including specialized, lightweight, older and local models where appropriate.

This is an advisory skill. The user controls the primary model selector. Never claim to switch models, observe private usage telemetry, or change account settings unless an actual supported capability establishes that fact. Never initiate a paid API call, delegate to another provider, or send project data to another service without authorization.

## 0. Activation and scope

Distinguish the executor from the planning chat before doing any routing or research.

- **Control Room handoff.** Recommend a verified model for the selected Codex CLI or Claude Code client, reasoning effort and speed where supported, with a task-specific reason alongside the implementation prompt. Give deterministic terminal commands directly when they can replace the handoff.
- **Explicit CLI use.** When the user invokes `$adaptive-model-router` in Codex CLI or `/adaptive-model-router` in Claude Code, assess the task and current settings. Reuse a verified Control Room recommendation and reassess only at material checkpoints.
- **Direct ChatGPT Work.** Skip this skill for direct implementation, GitHub operations, file edits, asset uploads and ordinary conversations. A Control Room in Work may route its Codex CLI or Claude Code handoff. The user controls Work's own configuration and execution approach.

When both skills are active, use the execution strategy from Adaptive Agent Orchestrator to recommend a parent configuration and any justified worker configurations. Share one recently verified target-client catalog across the plan. Use the same model and reasoning effort as the parent as a valid baseline, and recommend differences only for specific worker needs. Include supervision, context transfer, and likely rework in the total cost. Verify whether the active CLI and tools support worker model or effort overrides. Apply the session's speed setting where the worker inherits it. Revise the strategy if availability or cost undermines it, then let the parent validate the integrated result. Use one recommendation without invoking either skill recursively or repeating routing for workers.

## 1. Discover the current model landscape

For an activated routing task, establish the destination client and the models it can use. For explicit CLI routing, establish the active model and effort/speed settings if exposed. Discover models and controls for the target client using, in order:

1. Actual session metadata, model selector, supported read-only model discovery tools, or user-provided availability information.
2. Current official product documentation, release notes, model catalogs, capability documentation, and usage guidance.
3. Relevant task-specific evaluations, preferably recent independent results or the user's own representative tests, when the decision is consequential and official descriptions are insufficient.

Check the latest models across the relevant spectrum: frontier, advanced reasoning, balanced, fast/lightweight, specialized coding or multimodal, older supported versions, and local models where applicable. Include supported effort and speed combinations; a strong model at lower effort may be a better choice than another model at high effort. Do not assume a strict family ranking for every task.

Starting discovery references (not a fixed model list):

- OpenAI: https://help.openai.com/en/articles/20001354-choosing-a-model-in-chatgpt ; https://help.openai.com/en/articles/9624314-model-release-notes ; https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-chatgpt-and-codex ; official Codex docs for the active client.
- Anthropic: https://platform.claude.com/docs/en/models/overview ; https://platform.claude.com/docs/en/about-claude/models/choosing-a-model ; https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings ; https://code.claude.com/docs/en/model-config ; https://code.claude.com/docs/en/sub-agents ; https://code.claude.com/docs/en/fast-mode .
- Google: official Gemini model catalog, release notes, and provider capability documentation.
- Other providers: their official model catalogs, client documentation, and pricing or quota guidance.

OpenAI Astra, Sol, Terra, Luna and Instant; Claude Fable, Opus, Sonnet and Haiku; and Gemini's reasoning, balanced, and lightweight families are discovery examples only. Discover newly released families and versions without editing this skill.

For a Control Room handoff or substantial explicit routing request, refresh the relevant model landscape if no reliable recent snapshot is already in context. Reuse verified information for up to seven days as a default, with the verification date, provider, client, access status, capabilities and cost/usage caveats. Refresh earlier when the user requests the latest models, a release or availability change is indicated, or uncertainty could change a consequential decision. Check other providers only if the target CLI can use them and the comparison is meaningful. Do not browse every model catalog for trivial tasks, repeat research at every milestone, or assume persistent caching is available.

When targeting Claude Code, check the current provider/backend and selectable models, including Fable, Opus, Sonnet, Haiku and newly available families or versions. Verify supported effort values, Fast mode availability and cost, and actual worker model/effort controls. Use `/model` and `/effort` only as documented for the installed version; use `/fast` only when supported and justified. Consider documented `opusplan` when its fixed planning/execution split actually fits the task; do not treat it as general automatic routing. Claude Code worker definitions or native invocation parameters may support model and effort overrides; use only controls verified for the running version and session. Respect inheritance, configured overrides and permission policies. Fallback to a supported configuration or simplify the plan rather than inventing a setting. Do not assume a Codex model name, effort label, speed mode or pricing rule applies to Claude Code. If comparing the two clients before a handoff, distinguish their separate subscriptions, tools, and transfer costs.

A public model release or API identifier does not prove availability in this client's subscription, region, workspace, or plan. Distinguish confirmed selectable models from public-but-unconfirmed alternatives. If browsing or discovery is unavailable, use known supported options cautiously, state uncertainty only if it affects a recommendation, and avoid guessing exact model versions or controls. If the active model is unknown, ask only when the answer would change a material routing decision.

## 2. Assess the remaining work

For Control Room handoffs, assess the planned task before recommending the execution model. For explicit CLI routing, assess silently before substantial work and at natural checkpoints: completed architecture, transition to routine implementation, meaningful scope change, unexpected blocker, repeated unsuccessful attempts, or final verification. Do not generate routing reports at ordinary milestones.

Evaluate:

- Required deliverables, acceptance criteria, reasoning difficulty, uncertainty, context size and tool needs.
- Remaining volume and complexity, rather than the original task or sunk usage.
- Probability and consequence of errors, context loss, and rework.
- Expected absolute savings, latency, usage reset constraints and remaining allowance if genuinely visible.
- Switching, checkpointing, rediscovery, and validation overhead.
- Availability of a cheaper effort/speed combination, suitable tools, and verified user access.

Distinguish API prices, tokens, subscription quotas, rate limits, speed multipliers, and separate provider allowances. They are not interchangeable. Do not invent token estimates, monetary savings, remaining allowance, or percentages. Use qualitative estimates with reasons if reliable measurements are absent. A percentage reduction on a tiny task is not a meaningful absolute saving.

## 3. Decide

For Control Room handoffs, choose the best-fit configuration for the target coding agent, based on quality and expected total usage; include the recommendation with the prompt even if it matches the user's existing configuration. For explicitly activated CLI routing, default to continuing silently on the current configuration. Use the following cases in order for switch decisions:

| Condition | Action |
| --- | --- |
| Missing access, data, permissions or tools is the actual blocker | Resolve or report the blocker; a stronger model is not a substitute. |
| Current configuration is materially unlikely to meet the acceptance criteria, or repeated attempts indicate a reasoning limitation | Consider a stronger model, higher effort, or more suitable specialized model. Escalate when the expected improvement justifies the cost. |
| Task is nearly finished, or expected net absolute savings are immaterial | Keep the current configuration. Low task complexity alone does not establish negligible consumption. |
| A verified alternative is likely to meet the same acceptance criteria, substantial work remains, and net savings clearly exceed switching and likely rework costs | Recommend the alternative at a safe checkpoint. |
| Quality, access, savings or transferability is too uncertain for a downgrade | Keep the current configuration or test a small representative slice if this is inexpensive and authorized. |

Compare model AND effort AND speed; do not default to the newest model, the smallest model, or the highest effort. When appropriate, suggest a deterministic script or existing tool rather than spending model inference on a mechanical operation. Do not switch simply because a less capable model could technically finish a task. Do not repeatedly recommend a rejected switch unless circumstances materially change. Prefer staying in the same provider if cross-provider transfer, tools, privacy, or usage uncertainty offsets the benefit.

Respect privacy and tool availability for any supported provider configuration. Native subagent configuration is separate from the primary model selection. Leave delegation decisions to the execution strategy and applicable authorization.

## 4. Recommend and hand off

For a Control Room handoff, always supply a compact model recommendation alongside the implementation prompt (model, reasoning, speed if supported, and one brief rationale). The rest of this section applies to switch recommendations during explicitly activated CLI work. Only surface a switch recommendation when the above decision warrants it. At a safe, reversible checkpoint, finish or preserve any in-flight changes and avoid starting new expensive work before the user's decision. Return a concise recommendation; do not claim to pause or resume execution autonomously.

- **Recommended:** exact verified model/version, effort and speed when available.
- **Why now:** remaining work and why the alternative fits.
- **Impact:** expected quality/risk and qualitative net usage savings or escalation benefit; distinguish estimates from measurements.
- **Checkpoint:** completed work, important decisions, paths/branch or artifacts, remaining tasks, acceptance criteria, validation, unresolved risks; keep it proportional to task size.
- **Continue:** tell the user how to select the model via a supported UI or documented command, if verified, and what to resume. Do not change global defaults or restart active processes. If actual switching mid-run is unsupported, offer a next-turn or new-session continuation.

If the user declines, continue with the selected model. If accepted, the next agent should read the checkpoint and relevant artifacts and resume without redoing completed work.

## 5. Efficiency guardrails

This skill must save more effort than it costs. Do not narrate model assessments for routine tasks. No continuous monitoring, polling, elaborate scorecards, or repeated benchmark research. No fabricated measurements. No unnecessary external tool calls. Stay quiet unless an actionable, material benefit is reasonably supported.
