---
name: adaptive-model-router
description: Recommend a coding client, model and reasoning settings for a substantial Control Room handoff or on explicit request in Codex CLI, Claude Code or Antigravity CLI. Skip ordinary conversations and direct ChatGPT Work.
---

# Adaptive Model Router

## Activation

Use this advisory policy for a substantial Control Room handoff to Codex CLI, Claude Code or Google Antigravity CLI (`agy`), or when the user explicitly invokes it in one of those CLIs. In a coding CLI, stop here unless the user explicitly requested this skill. Ordinary ChatGPT conversations and direct ChatGPT Work are outside scope, including Work implementation, file edits, GitHub operations and asset uploads. A Control Room in Work may prepare an external CLI handoff.

Respect the user's chosen client. When the user leaves the choice open, compare plausible clients from all three ecosystems. Any can be the first choice. The user selects the primary configuration. Leave authentication, billing and global settings alone. Give deterministic commands directly when they replace the handoff.

When both skills are active, start with the execution strategy from Adaptive Agent Orchestrator. Route the parent and any justified workers using one shared discovery pass. Revisit the strategy if availability or total cost changes the decision. Apply each skill once, without recursive routing or worker-by-worker research.

## Discover only what could change the decision

1. Check session metadata, the model picker, supported read-only commands or user-provided availability. Establish the client, account access, selectable identifiers and active settings as needed. When a Control Room cannot see an account, mark availability or quota as unconfirmed.
2. Check current official catalogs, controls and usage docs for plausible configurations. Include newer families, partner models, and fast, specialized or local options where supported. A public release, API identifier or displayed quota group alone does not establish client access.
3. Use relevant independent results or representative user tests only when they could resolve a consequential choice. Reuse reliable findings for up to seven days by default, recording date, client, access and usage caveats. Refresh sooner on a material version, access or task change. Treat quota readings as time-sensitive and skip them when they cannot change the decision.

| Client | Controls to verify |
| --- | --- |
| Codex CLI | Check the selectable model, reasoning effort and service tier. Check native worker model and effort controls in the running session and inherited service tier. [Models](https://learn.chatgpt.com/docs/models) · [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) |
| Claude Code | Check the backend, `/model`, `/effort`, and Fast mode support and cost if relevant. Consider `opusplan` when its planning/execution split fits. Verify worker overrides separately. [Models](https://code.claude.com/docs/en/model-config) · [Subagents](https://code.claude.com/docs/en/sub-agents) · [Fast mode](https://code.claude.com/docs/en/fast-mode) |
| Antigravity CLI | Check `agy --version`, `agy models` and, when relevant, `agy usage`. Use `/model` for selection and confirm model-specific effort options. [Models](https://antigravity.google/docs/models/) · [CLI reference](https://antigravity.google/docs/cli/reference/) · [Usage](https://antigravity.google/docs/cli/commands/usage/) |

### Antigravity configuration

- **Standalone.** Report the exact selectable `agy models` ID and its thinking level. Verify whether the level is encoded in the ID or can be selected with `/effort` or `--effort` for that model. Global help lists possible flags and values across models. The model's available variants determine the actual choices. Include the supported permission mode that fits the handoff and preserve approvals and sandboxing.
- **Native Orchestrator.** Compare with a standalone model when one conversation needs deeper planning and substantial execution. The planner and executor exchange control within the same conversation. Verify the Orchestrator identifier, planner, executor and each role's effort using the installed `/model` picker and current docs. On eligible accounts, highlight Orchestrator and use Tab to reach the planner effort, executor and executor effort fields where available. Startup `--model` can select a listed Orchestrator ID. Standalone `/effort` and `--effort` do not set its role efforts. Use the picker for a custom pairing when no matching composite ID is listed. Report a fixed pair only when verified. If a specific pair cannot be confirmed, make it conditional or use a verified standalone model.
- **Workers.** Primary and Orchestrator identifiers do not imply worker overrides. Check the native subagent tool or definition for supported model tiers, effort and inheritance. Use a suitable supported baseline or simplify the plan if an override is unavailable.
- **Allowance.** A Google AI plan grants baseline Antigravity usage. Models can share a quota group with more than one reset window. Use the actual groups and timestamp from `agy usage` or `/usage` where supported. Separately purchased or granted AI credits can cover overage according to the account's settings. API-key and Cloud billing are separate paths. A listed model can have exhausted quota. If the baseline is exhausted, consider a suitable available group, wait for reset, or propose a user-mediated handoff if the client choice is open. Keep an explicit client choice in force. Never enable overage, initiate paid calls or try to bypass a limit. [Plans](https://antigravity.google/docs/plans/) · [Google AI Pro](https://support.google.com/googleone/answer/14534406?hl=en)

## Decide and hand off

Compare task-specific capabilities and reasoning needs, context size, integrations, permissions, account access, usage efficiency, reliable remaining allowance, transfer cost, likely rework and required verification. Evaluate how much work remains. Compare model, effort and any supported speed setting as a combination. A stronger model at a lower effort can be suitable. Treat allowances, rate limits, tokens, service tiers, API prices and paid credits as distinct. Describe expected savings qualitatively unless measured.

- For an eligible handoff, recommend the best-fit configuration even if it is already selected. Include the client, exact verified model identifier, reasoning, supported speed or execution mode where relevant, a short rationale and the implementation prompt. If a consequential setting is unconfirmed, say what the user should verify in the picker. For Antigravity native Orchestrator, include both role models and effort levels when confirmed, plus the supported selection path.
- In an explicitly activated CLI session, continue silently by default. Reassess at a material change in scope or access, repeated failures, or a transition with substantial remaining work. Resolve access and tool blockers directly. Escalate reasoning when the current setup is unlikely to meet acceptance criteria. Recommend a cheaper setup only when it can meet the same criteria and the absolute gain exceeds switching, verification and rework. Keep the current setup when nearly done or the gain is uncertain.
- For a worthwhile switch, preserve in-flight work at a safe checkpoint. Give the user the supported selection path and a compact resume note with completed work, paths or branch, remaining work, checks and risks. Resume in a new session if needed. If the user declines, continue with the selected setup without repeating the recommendation unless circumstances change.
- When the execution strategy justifies multiple clients for independent work or review, route each role against the same shared discovery pass. Weigh fresh perspective against data transfer, setup and verification. Supply handoffs for the user to carry out unless they explicitly authorize a supported transfer. Never automatically launch another client or share credentials or sensitive project data.

Keep discovery proportional. Skip routine routing reports, continuous polling and repeated benchmark research.
