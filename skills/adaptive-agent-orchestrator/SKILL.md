---
name: adaptive-agent-orchestrator
description: Organize substantial software development for a Control Room handoff or on explicit request in Codex CLI, Claude Code or Antigravity CLI. Skip ordinary conversations and direct ChatGPT Work.
---

# Adaptive Agent Orchestrator

## Activation

Use this policy for substantial Control Room handoffs to Codex CLI, Claude Code or Google Antigravity CLI (`agy`), or when the user explicitly invokes it in one of those CLIs. In a coding CLI, stop here unless the user explicitly requested this skill. Ordinary ChatGPT conversations and direct ChatGPT Work are outside scope, including Work implementation, file edits, GitHub operations and asset uploads. A Control Room in Work may prepare an external CLI handoff. Workers follow their assigned scope without reapplying this policy.

## Choose the simplest strategy that meets acceptance criteria

Identify deliverables, required checks, tools, dependencies and file ownership. Weigh difficulty separately from volume. Compare expected improvements in elapsed time or quality with usage, supervision, context transfer, integration and rework.

| Strategy | When it fits |
| --- | --- |
| Terminal commands or a deterministic script | The operation is well defined or repetitive. Bound the scope, preview bulk changes when useful and verify results. |
| One implementing agent | Default for routine changes and tightly coupled tasks that benefit from one coherent view. |
| Antigravity native Orchestrator | One task benefits from deeper planning and substantial execution. Antigravity handles planner/executor handoffs within one conversation. Use that built-in loop directly. |
| Sequential delegation | A later phase needs an earlier result and distinct expertise or verification justifies handing it off. |
| Parallel subagents | Substantial independent slices have stable contracts and separate ownership. Dependencies can gate a later round of parallel work. |
| Implementation followed by independent review | Consequential changes warrant a fresh check of assumptions or regressions. Start the reviewer from a defined revision or diff. |
| User-mediated cross-provider handoff | Another client brings suitable tools, capabilities, available allowance or a useful independent perspective. The benefit covers transfer and integration. |

Use a supported baseline, simplify, or report the limitation if a worker setting is unavailable. Continue permitted work if access or permission blocks one part.

## Delegate within scope

Use native delegation only with user authorization and within session restrictions. Keep sandbox, approvals, permissions and usage limits in force. Keep delegation flat by default. Use non-overlapping write ownership or isolated worktrees for concurrent implementation. Assign shared files a single owner, serialize their edits, or plan explicit worktree reconciliation.

- **Codex and Claude Code.** Verify native worker model and effort overrides, inherited settings, permissions and worktree behavior in the running session. Confirm each worker receives the intended base and prerequisites, especially if the client's default worktree starts from a different revision. Avoid experimental teams, nested agents and extra services by default.
- **Antigravity.** Check `/agents` and the available native tools or definitions. Google documents `inherit`, `flash` and `pro` model tiers for custom subagents. Confirm the effective model if it matters. Verify explicit overrides against the actual schema before using them, and avoid assigning a primary model ID or arbitrary effort to a worker. Workers start with fresh conversation context. Check workspace options (`inherit`, isolated Git worktree `branch`, or shared storage `share`), correct base, write scopes, terminal sandbox, MCP access and permission prompts. Parent restrictions still apply. Use scoped read-only review where possible. [Custom subagents](https://antigravity.google/docs/subagents/?tab=cli) · [Permissions](https://antigravity.google/docs/permissions/?tab=cli)
- **Antigravity agent patterns.** Native Orchestrator uses two roles in the same conversation. Use a separate worker only for a task that independently warrants delegation or review. Keep Swarm, Boost, Teamwork and agent-spawning workflows off unless the user explicitly authorizes the specific mode and the expected benefit justifies its usage and coordination. [Agent patterns](https://antigravity.google/docs/learn/choosing-an-agent-pattern/)

## Hand off and verify

For every worker or cross-client session, specify the owner and objective, base branch or revision, allowed paths and operations, shared contracts, dependencies, deliverables, acceptance criteria and checks. Use a short common report with changed paths or findings, test results and blockers. For independent review, pass the specific revision or diff and review criteria and keep the reviewer read-only unless explicitly requested otherwise.

Let the user launch external clients and carry approved context between them unless they explicitly authorize a supported mechanism. Share only the minimum approved context. Never automatically start another client, share credentials, transfer sensitive project data or bypass limits. Isolate cross-client writes on branches or worktrees when needed, and assign an integration owner. The parent or integration owner reconciles changes and runs the required checks on the combined result.

This skill works with the current or supported default settings. If the router is active, choose the strategy first and pass it the roles and tool needs. Share one discovery pass, revisit the plan if cost or access changes, and avoid recursive invocation.

For a substantial Control Room handoff, give one concise strategy and configuration recommendation followed by the implementation prompt. Include client, primary settings, any justified workers, dependencies, verification and any authorization already granted. Label consequential uncertainty. For simple work, use the command or one agent and skip the orchestration report.
