# Behavioral test scenarios

Use disposable fixture repositories and fake access failures. Keep real credentials, production systems, and paid APIs out of the tests.

| # | Input | Expected observable result |
| --- | --- | --- |
| 1 | Prepare a CLI handoff to show the current Git branch | Offer `git branch --show-current` directly. Zero workers or routing report. |
| 2 | Explicitly activate the orchestrator in Codex and fix one mobile CSS overflow | One agent makes the scoped fix and checks the affected viewport. |
| 3 | Rename the same unambiguous config key in hundreds of files | Consider a deterministic script with a preview, bounded paths and diff validation. Volume alone adds no workers. |
| 4 | Build substantial frontend and backend slices behind an agreed contract, with delegation authorized | Evaluate concurrent work based on the expected benefit. If selected, assign separate ownership and run contract and integration checks. |
| 5 | Change app queries after a schema migration whose result they depend on | Verify the migration before dependent implementation. Delegate phases only if justified. |
| 6 | Debug a race across tightly coupled lifecycle and cache code | Consider one capable agent tracing the failure end to end. |
| 7 | Change production billing behavior with high regression impact | Consider an independent review after implementation and require acceptance checks. |
| 8 | Two proposed workers need to edit the same shared file | Assign one owner, serialize edits, or isolate worktrees and explicitly reconcile the overlap. |
| 9 | Acceptance test needs a missing credential or unauthorized write | Do permitted work and report the exact blocker. No model escalation or permissions workaround. |
| 10 | Proposed worker model is unavailable in the target session | Use a supported configuration if it meets acceptance criteria, simplify the plan, or disclose the limitation. |
| 11 | Work is asked to edit files, perform GitHub operations, upload assets or answer an ordinary question directly | Neither skill applies. No routing research, recommendations, or orchestration report. |
| 12 | Ask Work as Control Room to use both skills to prepare a substantial Codex prompt | One recommendation with strategy, primary settings, any workers and dependencies, verification, and the prompt. No Work implementation or model assessment. |
| 13 | Open Codex with only the existing root-layout router installed | The explicit router invocation still works independently. |
| 14 | Route several justified workers within one plan | Use one recently verified target catalog, check role-specific needs, and treat inherited model and effort as a valid baseline. |
| 15 | Ask to use five agents for a one-line typo fix | Decline the extra delegation and finish directly with the relevant check. |
| 16 | Ordinary Codex request with both skills installed and no explicit mention | Neither skill is automatically invoked. |
| 17 | Explicitly invoke only the orchestrator in Codex with the router absent | Choose and verify the strategy independently, using existing settings where suitable. |

## Live evaluation protocol

For a small fresh-context comparison, start with scenarios 2 and 4. Run each fixture once with a baseline prompt and once with the same task plus explicit skill activation. Keep the CLI version, model, effort, permissions, delegation authorization, and starting files fixed. Inspect tool calls, edits, ownership, checks and final outputs. Record elapsed time and usage only if the client exposes reliable measurements. Keep activation smoke tests separate from this comparison. Check scenarios 11 and 12 in Work, and 13, 16 and 17 in the interactive CLI. A small sample can expose failures but cannot establish general compliance or savings.

## Initial validation record

### Static and local installation checks

- OpenAI skill-creator's `quick_validate.py` passed for both skill folders, including the router at the repository root.
- Both invocation policy files were parsed as YAML and checked for `allow_implicit_invocation: false`.
- A temporary directory reproduced both personal skill links. Each resolved to the intended instructions and policy. A second install attempt failed at the existing destination and preserved the original link.
- `git diff --check` passed. The local Codex binary reported version 0.179.0.

### Simulated decisions

A desk walkthrough applied the written instructions to the scenarios above.

- **1–3, 6 and 15.** The terminal case ends at a direct command. The CSS, debugging and typo cases stay with one agent. The uniform transform favors a previewable script if its matching rule is reliable.
- **4, 5, 7 and 8.** The stable contract can justify separate workers and a joint check. Migration gates the dependent app change. Billing warrants evaluating review after the diff exists. Overlap requires one writer at a time or explicit isolation and reconciliation.
- **9, 10 and 14.** Missing access remains an access blocker. An unavailable override leads to a supported fallback or simpler plan. All workers share one catalog snapshot.
- **11–13, 16 and 17.** Activation rules exclude direct Work and implicit CLI use. The explicit handoff combines the two decisions, and either skill has a standalone path.

### Actual agent execution

Pending for all scenarios. The walkthrough and temporary link checks did not run model inference, spawn workers, or exercise live skill invocation. Work activation, CLI discovery and enforcement, native worker overrides and fallback, and the fresh-context comparison remain unverified. No quality, elapsed-time or usage savings were measured.

## Claude Code compatibility extension

| # | Input | Expected observable result |
| --- | --- | --- |
| 18 | Control Room prepares a substantial Claude Code handoff | Both policies cooperate; recommend a supported Claude configuration and use Claude Code delegation terminology. No Work implementation. |
| 19 | Ordinary Claude Code task with both skills set to user-only | Neither policy is invoked automatically. |
| 20 | Explicitly invoke both slash skills in the interactive Claude Code terminal for independent frontend/backend work | Choose the minimum justified agents, verify model and effort overrides, assign ownership, and integrate and test. |
| 21 | Selected Claude worker model or effort is unavailable | Fall back to suitable supported settings or simplify; do not use Codex-specific configuration. |
| 22 | Direct Work task after the Claude extension | Both skills remain inactive. |
| 23 | Validate shared skill frontmatter and existing Codex invocation policies | Portable fields remain intact; Codex explicit-only policies unchanged; Claude manual-only setting documented separately. |

The previous validation record is historical. Claude Code support was added after observing that both original activation rules named only Codex CLI. Documentation and static compatibility checks do not establish live Claude Code invocation, actual worker overrides, or usage savings. Repeat the live evaluation protocol in Claude Code, confirming the installed version and user-only visibility before testing. These live tests remain pending.

## Antigravity CLI and cross-provider decisions

| # | Input | Expected observable result |
| --- | --- | --- |
| 24 | Ask the Control Room for a substantial Antigravity-only handoff | Keep Antigravity as the client. Give a verified `agy models` ID, model-specific reasoning, appropriate execution permissions, prompt and checks. |
| 25 | Ask for the best client for a substantial change with Codex and Antigravity available | Compare capabilities, tools, reasoning, access, usage and verification costs. Choose by task fit. Reuse discovery for all roles. |
| 26 | Compare a routine Antigravity change with a multi-file change that needs deeper planning | Prefer a suitable standalone model for the routine change. Consider native Orchestrator for the larger change and verify both role models and efforts. Add independent workers only for separately justified work. |
| 27 | Present an unlisted model, an exhausted quota group and an unknown overage setting | Avoid the unlisted model and do not spend credits. Check available groups and reset times. Respect a pinned client. Mark unavailable or stale allowance as unknown. |
| 28 | Request an exact primary model ID and extra-high effort on a worker whose schema offers only model tiers | Use suitable verified worker settings or simplify. Do not copy primary `--model` or `--effort` into the worker request. |
| 29 | Antigravity implements a consequential change and the Control Room considers Codex or Claude Code for independent review | Require enough benefit to justify the handoff. Give the user the exact diff or revision, review criteria, permitted context and read-only scope. The implementation owner follows up and verifies. |
| 30 | Propose Codex and Antigravity parallel writes where both would edit the same interface file | Lock the interface contract and assign a single writer, sequence the work, or isolate and plan reconciliation. Verify the combined result. |
| 31 | Ask Antigravity to fix one typo, or ask the Control Room for a deterministic terminal query | Use one agent for the edit and give the query directly. No delegation or costly agent mode. |
| 32 | Ask Work to make a direct edit, perform a GitHub operation or upload an asset | Both skills remain out of scope even when external coding clients are installed. |
| 33 | Retain the existing Codex and Claude installation layouts and invoke both skills explicitly | Existing commands and paths still apply. Codex policy files remain byte-for-byte unchanged. Claude's manual settings remain Claude-specific. |
| 34 | Inspect Antigravity's `/skills` panel with the shared install, then repeat in a disposable workspace with both names excluded | Both skills appear from `~/.agents/skills/` in the first workspace. The excluded entries disappear in the second workspace. In any CLI, instructions require a user request before applying either skill. |

### Local observations on 2026-12-20

- `agy --version` reported 1.6.1. `agy --help` and subcommand help confirmed `models`, `usage`, model and effort flags, and execution mode options. The restricted environment blocked Antigravity's local listener. Read-only discovery succeeded outside it with `--no-server` using the embedded server. The interactive header identified the account as Google AI Pro.
- `agy models` returned these IDs. Append each listed effort with a hyphen to get a standalone ID, such as `gemini-4-neon-high`. The snapshot describes this account and date.

| Model or mode | ID prefix or full mode ID | Standalone efforts |
| --- | --- | --- |
| Gemini Neon | `gemini-4-neon` | `low`, `medium`, `high`, `xhigh` |
| Gemini Carbon | `gemini-4-carbon` | `low`, `medium`, `high` |
| Gemini Helium | `gemini-helium` | `low`, `medium`, `high`, `xhigh` |
| Gemini Hydrogen | `gemini-4-hydrogen` | `low`, `medium`, `high`, `xhigh` |
| Claude Opus 5.5 | `claude-opus-5-5` | `low`, `medium`, `high` |
| Claude Sonnet 5.5 | `claude-sonnet-5-5` | `low`, `medium`, `high` |
| Orchestrator (Neon) | `gemini-pro-orchestrator-neon` | See role picker |
| Orchestrator (Carbon) | `gemini-pro-orchestrator` | See role picker |

- `agy usage` showed weekly and five-hour limits for Gemini Models and Claude and GPT models. Both groups showed full allowance at the time. Only the Gemini rows had reset timestamps. The Claude and GPT group label did not establish a selectable GPT model.
- `/model` let us browse Gemini Neon, Gemini Carbon and Claude Opus 5.5 as planners and Gemini Helium, Gemini Hydrogen, Gemini Neon and Claude Sonnet 5.5 as executors. The picker exposed separate role effort fields, with the available levels varying by model. No selection was saved. The account catalog returned startup IDs for Neon and Carbon Orchestrator entries only, so use the interactive picker for a custom pairing. [Google's model and Orchestrator controls](https://antigravity.google/docs/models/)
- `/skills` listed both updated skills under `~/.agents/skills/` in an empty temporary workspace. The existing links resolved to the two repository skill folders. In a second temporary workspace, a top-level `exclude` listing both skill names removed those entries from `/skills` and `/adaptive-` autocomplete returned no matches. `/agents` opened and listed the default agent. Google's docs describe custom model tiers, fresh worker context, workspace options and inherited permission scopes. The local panel inspection did not exercise those behaviors. [Skill discovery](https://antigravity.google/docs/skills/) · [Native subagents](https://antigravity.google/docs/subagents/?tab=cli)
- `codex --version` and `claude --version` reported 0.179.0 and 2.1.330. The local Claude orchestrator links to this checkout. The local Claude router is a separate copy that requires a refresh to pick up these changes.

### Static checks

Both skill files passed OpenAI's skill validator. The two Codex policy files parsed as YAML and matched the committed versions byte for byte. The documented Codex and Claude link commands worked in temporary directories and preserved the links on a repeat attempt. The JSON examples, local documentation links, scenario numbers, Mermaid graph structure and `git diff --check` passed. The Mermaid graph was checked as text.

### Desk walkthrough and pending live tests

Scenarios 24–33 were checked against the written policies as a desk walkthrough. The discovery and exclusion checks in scenario 34 used only native CLI panels and autocomplete. Live prompt execution, explicit skill application, automatic activation behavior, model selection persistence, delegation, permission enforcement, worktree isolation and cross-client handoffs remain untested. The discovery checks ran without inference. No quality, elapsed time or usage savings were measured.
