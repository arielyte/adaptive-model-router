---
name: adaptive-model-router
description: Recommend a coding client, model and reasoning settings for a substantial Control Room handoff or on explicit request in Codex CLI, Claude Code or Antigravity CLI. Skip ordinary conversations and direct ChatGPT Work.
---

# Adaptive Model Router

## Activation

Use this advisory policy for a substantial Control Room handoff to Codex CLI, Claude Code or Google Antigravity CLI (`agy`), or when the user explicitly invokes it in one of those CLIs. In a coding CLI, stop here unless the user explicitly requested this skill. Ordinary ChatGPT conversations and direct ChatGPT Work are outside scope, including Work implementation, file edits, GitHub operations and asset uploads. A Control Room in Work may prepare an external CLI handoff.

Respect the user's chosen client. When the user leaves the choice open, compare plausible clients from all three ecosystems. Any can be the first choice. The user selects the primary configuration. Leave authentication, billing and global settings alone. Give deterministic commands directly when they replace the handoff.

Use the requested workload and current execution mode when working alone. With other active policies, take structure from Adaptive Agent Orchestrator and mode, checks and stopping conditions from Adaptive Execution Controller. Share context and one discovery pass across roles. Reconcile once if access, usage or execution constraints change the plan. Return one handoff without recursive skill calls. The user controls Work's model and execution.

## Discover only what could change the decision

1. Check session metadata, the model picker, supported read-only commands or user-provided availability. Establish the client, account access, selectable identifiers and active settings as needed. When a Control Room cannot see an account, mark availability or quota as unconfirmed.
2. Check current official catalogs, controls and usage docs for plausible configurations. Include newer families, partner models, and fast, specialized or local options where supported. A public release, API identifier or displayed quota group alone does not establish client access.
3. Use relevant independent results or representative user tests only when they could resolve a consequential choice. Reuse reliable findings for up to seven days by default, recording date, client, access and usage caveats. Refresh sooner on a material version, access or task change. Treat quota readings as time-sensitive and skip them when they cannot change the decision.

| Client | Controls to verify |
| --- | --- |
| Codex CLI | Check `/model`, effort and service tier. Verify worker overrides, inherited tier and CLI goal support. Desktop Persistent mode can fix effort and has different controls. [Models](https://learn.chatgpt.com/docs/models) · [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) · [Long-running work](https://learn.chatgpt.com/docs/long-running-work) |
| Claude Code | Check the backend, `/model`, `/effort`, and Fast mode support and cost if relevant. Consider `opusplan` when its planning/execution split fits. Verify worker overrides separately. [Models](https://code.claude.com/docs/en/model-config) · [Subagents](https://code.claude.com/docs/en/sub-agents) · [Fast mode](https://code.claude.com/docs/en/fast-mode) |
| Antigravity CLI | Check `agy --version`, `agy models` and, when relevant, `agy usage`. Use `/model` for selection and confirm model-specific effort options. [Models](https://antigravity.google/docs/models/) · [CLI reference](https://antigravity.google/docs/cli/reference/) · [Usage](https://antigravity.google/docs/cli/commands/usage/) |

### Antigravity configuration

- **Standalone.** Give the selectable `agy models` ID, thinking level and suitable permission mode. Verify whether effort is encoded in the ID or selectable via `/effort` or `--effort`. Global help spans multiple models. Preserve the sandbox and approvals.
- **Native Orchestrator.** Compare a standalone model with the planner and executor sharing one conversation. Verify the listed ID, both models and both efforts in `/model` and current docs. Highlight Orchestrator and use Tab to inspect each field. Confirmation can persist settings. Startup `--model` accepts a listed composite ID. Use the picker for a custom pair. Standalone effort flags do not set role efforts. Label unverified pairings conditional or use a verified standalone model.
- **Workers.** Check the native tool or definition for tiers, effort and inheritance. Primary and Orchestrator IDs do not imply worker overrides. Use supported defaults or simplify.
- **Allowance.** Check timestamped quota groups and reset windows with `agy usage` or `/usage`. A listed model's shared group can be exhausted. Consider another suitable group, wait for reset or offer a user-mediated handoff if client choice is open. Distinguish baseline allowance from AI credits for overage, API keys and Cloud billing. Never enable overage, initiate paid calls or bypass limits. [Plans](https://antigravity.google/docs/plans/) · [Google AI Pro](https://support.google.com/googleone/answer/14534406?hl=en)

## Decide and hand off

Compare client, model, effort and supported speed together against remaining work, tools, permissions and quality requirements. Compare separate provider allowances and shared quota groups independently. Pro access establishes neither availability nor a reason to maximize effort. Keep rate limits, tokens, tiers, API prices and credits distinct. Avoid fixed rankings. Describe expected savings qualitatively unless measured.

For goals, milestones or monitoring, estimate total usage over the expected duration. Include repeated reasoning, growing context, parent and worker calls, goal evaluation, transfer, integration, verification and likely rework. Compare a stronger debugger that may self-correct in fewer cycles with an efficient configuration that can meet the same checks. Lower effort or unit cost can increase total usage. Verify special mode compatibility, native budget units and coverage, including whether workers count. Do not assume an advisory limit will stop execution. Reserve room for final checks. If the plan cannot fit, narrow the next milestone or recommend bounded normal work without dropping criteria.

- For an eligible handoff, give the best-fit client, verified model ID, reasoning, supported speed or mode, justified worker settings and a short rationale. Include one normal or goal prompt with acceptance checks, stops and approval boundaries. Flag unconfirmed settings for picker verification. For Antigravity native Orchestrator include both confirmed role models, efforts and the selection path.
- In an explicitly activated CLI session, continue silently by default. Reassess at a material change, repeated failures or a transition with substantial work left. Respect stop conditions first. Checkpoint when required access is missing. Recommend a switch only to address a quality risk or when meaningful absolute savings exceed switching, verification and rework at equal quality. Keep the current setup when nearly done or the gain is uncertain. Never switch automatically.
- For a worthwhile switch, preserve in-flight work at a safe checkpoint. Give the user the supported selection path and a compact resume note with completed work, paths or branch, remaining work, checks and risks. Resume in a new session if needed. If the user declines, continue with the selected setup without repeating the recommendation unless circumstances change.
- When the execution strategy justifies multiple clients for independent work or review, route each role against the same shared discovery pass. Weigh fresh perspective against data transfer, setup and verification. Supply handoffs for the user to carry out unless they explicitly authorize a supported transfer. Never automatically launch another client or share credentials or sensitive project data.

Keep discovery proportional. Skip routine routing reports, continuous polling and repeated benchmark research.
