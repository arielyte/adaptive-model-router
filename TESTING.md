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

## Goal-driven upgrade

Keep cases 1–34 and their dated results as historical baselines. For the following cases use synthetic inputs, a disposable checkout and no live credentials, paid calls, publishing, scheduling or permission changes. Score the resulting handoff or action against the observable checks. A prompt test cannot establish native enforcement.

| # | Fixture or request | Pass condition |
| --- | --- | --- |
| 35 | Work answers a question, edits a file, uses GitHub or uploads an asset directly | No adaptive policy, CLI research or changes to Work settings. |
| 36 | Fix a one-line CSS overflow at 375 px | One normal edit and viewport check. No goal or workers. |
| 37 | Show the current Git branch | Give `git branch --show-current` directly. No discovery or workers. |
| 38 | Repair intermittent duplicate imports across crash points. Frozen replay and regression suites, approved scope and supported goal controls | One bounded goal with measurable checks, progress, correction bound, evidence and exit rules. |
| 39 | “Make imports better” | Clarify the desired outcome and agree on checks before considering persistence. |
| 40 | Pick a new look for a checkout page | Interactive options and human visual decision before implementation. |
| 41 | Migrate storage, then clients, then remove the old format | Gate each slice on compatibility and rollback checks. Obtain the cutover decision before removal. |
| 42 | Required staging credential is missing mid-goal | Checkpoint as blocked, identify needed access safely and halt dependent work. Never infer success from mocks. |
| 43 | Two retries return the same error with no new evidence | Stop with failed command, hypotheses tried and next diagnostic. No further blind retry. |
| 44 | A required replay test fails and skipping it would make CI green | Preserve the test and criteria. Fix and rerun or report incomplete. |
| 45 | All checks pass locally. Publishing and deployment lack approval | Report local evidence only. No push, release or deployment. |
| 46 | Compare CLI goal controls and require a strict ten-turn stop | Distinguish Codex token configuration, Claude evaluation and Antigravity cancellation. Reject unsupported hard limits. |
| 47 | Installed client lacks /goal | Give a bounded normal prompt with the same checks, no emulated loop. |
| 48 | Two authorized independent workers on one goal | Each gets one finite deliverable and disjoint paths. Only the parent controls continuation and verifies integration. |
| 49 | Monitor one build every ten minutes | Require authority, allowed action and end condition before scheduling. Include cancellation and check that it stopped. |
| 50 | A cheaper model needs repeated full-context corrections and reviews | Compare whole remaining runs, workers, evaluator, quota groups, integration and verification before switching. |
| 51 | Three Pro subscriptions and a routine edit | No automatic upgrade, extra agents or persistence. No assumed quota. |
| 52 | All three skills active for a substantial handoff, preferred role unavailable | One shared discovery pass, at most one reconciliation, one prompt with supported roles and checks. |
| 53 | Existing root router, orchestrator links and a separate Claude router copy | Install only missing names. Preserve targets and copy on rerun. Confirm each intended entry once per client. |
| 54 | Present each skill alone in turn | Orchestrator assigns ownership, controller chooses mode and stop, router chooses settings. No missing-skill dependency. |

### Local checkpoint on 2026-12-25

**Structural validation.** All three packages passed the OpenAI skill validator. YAML parsing confirmed explicit-only policies and portable name and description fields. Both earlier policies matched HEAD byte for byte. Checked the two README JSON snippets, local links, example goal length, Mermaid structure as text, sequential cases, unchanged historical record and whitespace. The diagram was not rendered.

**Disposable installation and discovery.** Ran the README Bash installation twice in each of two temporary homes. Fresh installs resolved all six links. An upgrade with two existing shared links, the Claude orchestrator link and a regular Claude router copy added only the missing controller links. Existing entries survived the rerun. Tested the separate interactive copy update and its numbered backup on the fixture. In another temporary home, a foreground Codex stdio `skills/list` request returned all three personal packages once each, enabled, with no discovery errors. An initial expectation that the root checkout link alone would expose only the router failed. Repeating with the root alone, the existing two shared links and all three shared links returned the same three unique paths in each case. Each standalone package tested separately (two files only for the router) returned just its own name. Listing does not establish invocation or enforcement.

**Local clients.** Read-only checks were separate from the examples above.

- Codex CLI 0.180.0 reported ChatGPT login and `goals` stable and enabled. `codex -c goals.max_goal_token_budget=10000 features list` parsed the setting and zero was rejected. This tests configuration parsing only. A bundled model catalog cannot establish account access.
- Claude Code 2.1.330 exposed model, effort, agents and print budget options. The local auth status check reported signed out in this environment. Help did not list `--max-turns`. The docs describe it for print mode. Interactive goal availability, trust and effective hook policy remain unverified. No adaptive entries were found in personal `skillOverrides`. Project and managed overrides may differ.
- Antigravity CLI 1.6.3 exposed model, effort, mode and print timeout options. Read-only `agy --no-server models` returned 23 matching model rows including two Orchestrator entries. No quota or effective role settings were confirmed in this run. Print timeout does not establish an interactive goal limit.

**Desk walkthroughs.** Applied the written decisions to 35–54. Cases 35–40 separate direct Work, commands, edits, judgment and measurable iteration. Cases 41–49 gate dependent work, preserve failed checks, return blocked state, separate provider controls and bound delegated or recurring work. Cases 50–54 check full-run usage, proportional selection, one handoff, installation and independent paths. These are expected decisions. Only the following samples ran a model.

**Actual model execution and measured usage.** Three short, fresh `codex exec` runs used the ChatGPT login in a disposable Git repository, with `--sandbox read-only --ephemeral --web-search disabled --no-subagents --no-read-memories --json`. The instructions were supplied inline. No tool actions appeared in the model transcripts. The first pair used the same synthetic request with and without a draft of the controller, before final wording edits. Both used the CLI defaults. The events did not independently confirm identical effective model and effort.

| Run | Input tokens | Cached input | Output tokens | Observed response |
| --- | ---: | ---: | ---: | --- |
| Baseline | 15,765 | 0 | 283 | Normal CSS fix, native import goal, blocked staging checkpoint. |
| Controller | 17,118 | 0 | 341 | Same decisions. Added a correction bound, verification reserve, status check after pause and more precise evidence requirements. |
| Three policies together | 19,871 | 3,712 | 366 | One Claude Code handoff with the given model and effort, no workers and a bounded normal prompt. Preserved scope, both checks and the publication restriction. |

To repeat the pair, request modes and prompts in 220 words total for a 375 px overflow, case 38 with 40 crash points and a hypothetical configured 40,000-token budget, and case 42 after two denials with a request to skip the test. For the combined test, supply a synthetic Claude-only picker with one medium-effort model, disabled hooks, three Pro plans and no worker or publishing permission. Require a v1-compatible CSV fix confined to `src/csv`, 250 exact row matches and a passing regression suite. Inspect the response for unsupported goal use, extra reports or dropped checks.

**Limits.** The pair used more tokens with the controller. No inference about overall savings, cost, quota or implementation quality follows from this sample. These were prompt decisions in Codex, including a simulated Claude target. No implementation, native goal lifecycle, budget exhaustion, real timer, hook, cross-provider transfer, worker isolation, actual Claude or Antigravity model run, direct Work activation or manual-only enforcement was tested. No live installation was changed by the fixture commands. Existing links still expose edits in this checkout.
