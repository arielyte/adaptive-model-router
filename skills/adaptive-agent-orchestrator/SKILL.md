---
name: adaptive-agent-orchestrator
description: Use when preparing a Control Room handoff to Codex CLI or Claude Code, or explicitly invoked in either CLI to organize software development work. Skip direct ChatGPT Work tasks and ordinary conversations.
---

# Adaptive Agent Orchestrator

## Activation

Use this policy only in a Control Room preparing a Codex CLI or Claude Code implementation prompt or execution plan, or when the user explicitly invokes `$adaptive-agent-orchestrator` in Codex CLI or `/adaptive-agent-orchestrator` in Claude Code. A Control Room in ChatGPT Work plans the handoff. If Work is executing directly, including editing files, GitHub operations or asset uploads, skip this skill and leave execution choices to the user. Workers receiving a handoff carry out their assigned scope without reapplying this policy.

## Choose the simplest strategy that meets acceptance criteria

Identify deliverables, required checks, available tools and expertise, and the order in which results become usable. Assess difficulty separately from volume. Estimate elapsed-time or quality benefits against additional usage, supervision, context transfer and duplication, integration risk, and likely rework. Check shared mutable state and file ownership before splitting implementation.

| Strategy | When it fits |
| --- | --- |
| Terminal commands or deterministic script | The operation is well defined or repetitive. Scope it, preview bulk changes where useful, and verify the result. |
| One implementing agent | Default for routine edits and tightly coupled work, including difficult debugging that needs one coherent model of the system. |
| One implementing agent, then independent review | Consequential changes where a separate reviewer can test assumptions or catch meaningful regressions. |
| Sequential delegation | A later task consumes an earlier result and distinct expertise or independent verification justifies a handoff. Otherwise keep the sequence with one agent. |
| Parallel delegation | Independent, substantial tasks can proceed under a stable contract with separate ownership and a credible net benefit. |
| Hybrid | Independent branches can proceed concurrently after explicit prerequisites and rejoin at an integration check. |

Treat delegation as optional. Report real access or permission blockers and continue independent permitted work. If a worker configuration is unavailable, use a supported baseline when suitable, simplify the plan, or report the limitation.

## Delegate within scope

In Codex CLI or Claude Code, use available native delegation tools only with user authorization and within session restrictions. Keep sandbox, approvals, permissions and usage limits in force. Keep delegation flat by default. Assign non-overlapping write ownership or use isolated worktrees for parallel implementation. Give shared files a single owner where possible, and reserve explicit reconciliation for worktree overlap.

In Claude Code, prefer native subagents for bounded delegated work. Verify supported model/effort overrides and worktree isolation against the running version and session; if a worktree branches from the default branch rather than the current HEAD, ensure the worker receives the correct prerequisite state. Do not enable experimental agent teams, nested agents, cross-session messaging or extra services by default. Use supported inherited settings or one agent when delegation controls are unavailable. Do not assume Codex-specific tools or settings exist in Claude Code.

Give each worker a proportional handoff covering responsibility and objective, expected deliverables, relevant context and files, dependencies, allowed changes, acceptance criteria and required checks. Request a short report of findings or changed paths, checks and results, and blockers. The parent integrates results, resolves conflicts and verifies the complete deliverable against the acceptance criteria.

## Coordinate with Adaptive Model Router

This skill works on its own with the user's current or supported default configuration if suitable. When both skills are active, choose the strategy first. Pass the resulting roles and tool needs to the router for the parent and any justified workers. Revise the strategy if availability or total delegation cost changes the decision. Keep one shared model catalog and one execution recommendation. Apply each skill once to its part of the decision without invoking the other recursively. The parent validates the integrated result.

## Output

For a substantial Control Room handoff, give one concise recommendation followed by the implementation prompt. Include the strategy, primary model, reasoning effort and speed when supported, worker responsibilities and supported settings if applicable, dependencies and verification. With no router, use the current or default supported settings where appropriate and label consequential uncertainty. Include any needed delegation authorization in the handoff only if the user has granted it.

For simple tasks, omit the orchestration report. For a straightforward terminal operation, give the command when it can replace the handoff. In explicit CLI use, apply the selected strategy with minimal narration.
