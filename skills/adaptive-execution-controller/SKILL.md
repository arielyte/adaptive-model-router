---
name: adaptive-execution-controller
description: Choose execution mode, verification and stopping conditions for substantial Control Room handoffs or on explicit request in Codex CLI, Claude Code or Antigravity CLI. Skip ordinary conversations and direct ChatGPT Work.
---

# Adaptive Execution Controller

Use only for a substantial Control Room handoff to a supported coding CLI or when the user explicitly invokes this skill in that CLI. Skip ordinary chat and direct ChatGPT Work, including implementation, edits, GitHub operations and uploads. The user controls Work's settings and execution. Discovery alone is not consent.

Work independently with current settings. If other adaptive policies are active, use the orchestrator's structure, pass mode, expected duration, checks and limits to the router, and share one context and discovery pass. Reconcile once if access, usage or autonomy changes the choice. Return one handoff. Never invoke skills recursively. A recommendation does not authorize starting a goal, changing permissions or enabling persistence.

## Choose the simplest sufficient mode

- Give the direct command or a scoped, previewable script for deterministic work. Verify its result.
- Default to one normal task for a known change and its checks. Use interactive planning or implementation for unclear outcomes, architectural choices or subjective review. Ask only for the decision that matters.
- Recommend a native goal only when the outcome is clear and objectively testable, investigation and correction need iteration, and reduced human intervention justifies usage and risk. Size and Pro access alone never qualify.
- Split at dependency, architecture or verification boundaries. Give each milestone its own checks and budget. Start only the ready slice. Gate the next on verified prerequisites and any required decision.
- Reserve recurring checks for changes over time. Stop or return control when done, blocked or outside authority.

Check the installed client, session and any active goal before proposing native controls. Never replace an existing goal without approval. If unavailable, uncertain or unable to honor a required stop, use a smaller independently safe milestone or give a **normal prompt** such as “Implement [scoped change]. Run [checks]. Make one evidence-backed correction if useful, rerun and return results or blockers. Do not continue automatically.” Keep all original criteria and approvals. Never simulate persistence.

## Write the goal as an execution contract

Give one pasteable prompt with the following details, scaled to the task. Include critical limits in the prompt itself.

1. State the outcome, deliverables, relevant baseline, allowed paths and operations, architecture and compatibility constraints. Name protected areas and decisions reserved for the user.
2. Define success with observable thresholds and required checks. Require a final mapping from each criterion to commands, results and artifacts, including failures and unrun checks. Effort, changed files and a client completion message prove nothing alone. Never weaken tests, hide failures, change criteria or silently drop scope.
3. Give the approved native budget if configured and an advisory correction bound appropriate to the work. Reserve capacity for final verification. Count progress only for new evidence, a narrowed cause or a passing check. Retry with a changed hypothesis. For example, checkpoint after two unproductive attempts, sooner for an identical failure with no new evidence.
4. End on verified success. Otherwise stop incomplete at the approved limit, stalled progress, missing access or dependencies, a required decision, or the edge of authorized scope. Never bypass permissions or request secrets in chat. Require specific approval to publish or deploy. Identify the missing prerequisite and safe next action. Preserve valid partial results.
5. On cancellation stop immediately. On a changed goal stop pursuing the old objective and reassess the new scope. At a handoff or interruption record revision and paths, verified and outstanding criteria, failed attempts, blocker, known budget state and next safe check. Resume only within current authorization after rechecking state.

A prompt clause is advisory. Distinguish native token, time and turn controls by unit and scope. Never infer exact cost, remaining quota or a hard cutoff. If the client can keep retrying, include its actual stop action for the user. Verify inactive state before claiming it stopped. Never mark blocked work successful to break a loop.

## CLI differences

- **Codex CLI** — Use `/goal <objective>` (up to 4,000 characters). Reference a reviewed repository file for a larger test matrix. Inspect with `/goal`. Use `/goal pause`, `/goal edit`, `/goal resume` or `/goal clear` in the same thread. Clearing does not undo edits. Where supported, `goals.max_goal_token_budget` sets a positive default and maximum for new goals. Omission leaves no configured cap. Check before starting. Desktop Persistent mode has different controls. [CLI goals](https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex) · [Configuration](https://learn.chatgpt.com/docs/config-file/config-reference)
- **Claude Code** — `/goal <condition>` (up to 4,000 characters) starts or replaces one session goal. Check trust and hook availability. A separate evaluator uses transcript evidence after turns, so surface test output. It can continue, clear on success, impossibility or certain errors, or end on a stated limit. Time or turn clauses rely on evaluation. Retries and idle check-ins may continue. Inspect with `/goal`, remove with `/goal clear`. Resuming a session can restore an active goal with reset counters. Do not assume a manual pause command. [Goals](https://code.claude.com/docs/en/goal) · [Hooks](https://code.claude.com/docs/en/hooks)
- **Antigravity CLI** — `/goal <objective>` intercepts early stops until the agent verifies completion or the user cancels. A new goal cancels the previous one. Send “Stop the current goal” as a follow-up. No documented iteration cap, text maximum or dedicated pause/resume controls. Avoid unattended goals where a blocker or strict cutoff would need intervention. [Goals](https://antigravity.google/docs/commands/goal/)

## Recurring work

Require explicit authorization, genuine need, frequency and time zone, target, permitted actions, expiry or cancellation trigger, and a way to verify cancellation. Prefer one check when sufficient. For a fixed Claude [`/loop 10m <check>`](https://code.claude.com/docs/en/scheduled-tasks), ask Claude to cancel the job and list tasks. For Antigravity [`/schedule <when> <check>`](https://antigravity.google/docs/commands/schedule/), inspect and cancel in `/tasks`. Verify any other scheduler independently. Never install hooks, schedule work, launch background jobs or enable persistent features without authorization.
