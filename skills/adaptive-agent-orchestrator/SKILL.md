---
name: adaptive-agent-orchestrator
description: Organize substantial software development for a Control Room handoff or on explicit request in Codex CLI, Claude Code or Antigravity CLI. Skip ordinary conversations and direct ChatGPT Work.
---

# Adaptive Agent Orchestrator

## Activation

Use this policy for substantial Control Room handoffs to Codex CLI, Claude Code or Google Antigravity CLI (`agy`), or when the user explicitly invokes it in one of those CLIs. In a coding CLI, stop here unless the user explicitly requested this skill. Ordinary ChatGPT conversations and direct ChatGPT Work are outside scope, including Work implementation, file edits, GitHub operations and asset uploads. A Control Room in Work may prepare an external CLI handoff. Workers follow their assigned scope without reapplying this policy.

## Choose the simplest strategy that meets acceptance criteria

Identify the objective, acceptance criteria, required checks, tools, dependencies and file ownership. Weigh difficulty separately from volume. Compare expected improvements in elapsed time or quality with usage, supervision, context transfer, integration and rework. For mechanical work give the command and stop routing. Respect the user's client choice and leave Work settings to the user.

| Strategy | When it fits |
| --- | --- |
| Terminal commands or a deterministic script | The operation is well defined or repetitive. Bound the scope, preview bulk changes when useful and verify results. |
| One implementing agent | Default for routine changes and tightly coupled tasks that benefit from one coherent view. |
| Antigravity native Orchestrator | One task benefits from deeper planning and substantial execution. Antigravity handles planner/executor handoffs within one conversation. Use that built-in loop directly. |
| Sequential delegation | A later phase needs an earlier result and distinct expertise or verification justifies handing it off. |
| Parallel subagents | Substantial independent slices have stable contracts and separate ownership. Dependencies can gate a later round of parallel work. |
| Implementation followed by independent review | Consider a fresh check at a consequential milestone or integration boundary. Avoid repeating review on every correction. |
| User-mediated cross-provider handoff | Another client brings suitable tools, capabilities, available allowance or a useful independent perspective. The benefit covers transfer and integration. |

The parent owns the objective, continuation, stopping and final verification. Give workers finite deliverables with return conditions. Keep the persistent goal with the parent. Avoid nested goals and persistent workers. Do not combine Antigravity Orchestrator, separate workers and a goal unless each adds a distinct, justified benefit within the approved budget.

Use a supported baseline, simplify, or report the limitation if a worker setting is unavailable. Continue independent permitted work only within the active stopping conditions. Surface blocked checks to the parent.

## Delegate within scope

Use native delegation only with user authorization and within session restrictions. Keep sandbox, approvals, permissions and usage limits in force. Keep delegation flat by default. Use non-overlapping write ownership or isolated worktrees for concurrent implementation. Assign shared files a single owner, serialize their edits, or plan explicit worktree reconciliation.

- **Codex and Claude Code.** Verify native worker model and effort overrides, inherited settings, permissions and worktree behavior in the running session. Confirm each worker receives the intended base and prerequisites, especially if the client's default worktree starts from a different revision. Avoid experimental teams, nested agents and extra services by default.
- **Antigravity.** Check `/agents` and the available native tools or definitions. Google documents `inherit`, `flash` and `pro` model tiers for custom subagents. Confirm the effective model if it matters. Verify explicit overrides against the actual schema before using them, and avoid assigning a primary model ID or arbitrary effort to a worker. Workers start with fresh conversation context. Check workspace options (`inherit`, isolated Git worktree `branch`, or shared storage `share`), correct base, write scopes, terminal sandbox, MCP access and permission prompts. Parent restrictions still apply. Use scoped read-only review where possible. [Custom subagents](https://antigravity.google/docs/subagents/?tab=cli) · [Permissions](https://antigravity.google/docs/permissions/?tab=cli)
- **Antigravity agent patterns.** Native Orchestrator uses two roles in the same conversation. Use a separate worker only for a task that independently warrants delegation or review. Keep Swarm, Boost, Teamwork and agent-spawning workflows off unless the user explicitly authorizes the specific mode and the expected benefit justifies its usage and coordination. [Agent patterns](https://antigravity.google/docs/learn/choosing-an-agent-pattern/)

## Hand off and verify

For every worker or cross-client session, specify the owner and objective, base branch or revision, allowed paths and operations, shared contracts, dependencies, deliverables, acceptance criteria and checks. Use a short common report with changed paths or findings, test results and blockers. For independent review, pass the specific revision or diff and review criteria and keep the reviewer read-only unless explicitly requested otherwise.

Let the user launch external clients and carry approved context between them unless they explicitly authorize a supported mechanism. Share only the minimum approved context. Never automatically start another client, share credentials, transfer sensitive project data or bypass limits. Isolate cross-client writes on branches or worktrees when needed, and assign an integration owner. The parent or integration owner reconciles changes and runs the required checks on the combined result.

Use current or supported default settings when working alone. Choose structure first. If active, Adaptive Execution Controller sets the mode and stops. If Adaptive Model Router is active, pass the roles, workload, mode, tools and verification needs. Share context and discovery once, reconcile once if autonomy, access or usage changes the plan, and never invoke skills recursively.

Return one concise handoff with client, model, reasoning and supported speed or mode, justified worker settings, dependencies, a normal or goal prompt, acceptance checks, stops and approval boundaries. Label consequential uncertainty. For simple work, skip the orchestration report.
