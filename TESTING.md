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
