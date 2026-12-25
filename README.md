# Adaptive Toolkit

Three independent [Agent Skills](https://agentskills.io/specification) help you prepare a coding task for Codex CLI, Claude Code or Google Antigravity CLI (`agy`). Use one when you only need one decision. They require no runtime, plugin, API key or background service.

| Skill | Question it answers |
| --- | --- |
| [Adaptive Agent Orchestrator](skills/adaptive-agent-orchestrator/SKILL.md) | Who should do the work? Usually one owner. Split work only when it improves quality or saves meaningful time. |
| [Adaptive Execution Controller](skills/adaptive-execution-controller/SKILL.md) | How far should the agent go on its own? Choose a mode, define success and say when to stop. |
| [Adaptive Model Router](SKILL.md) | Which client, model, reasoning effort and supported speed fit the remaining work and checks? |

## From Control Room to CLI

A Control Room prepares a substantial handoff for an external coding CLI. Ordinary chat and direct ChatGPT Work stay outside all three policies, including implementation, file edits, GitHub operations and asset uploads. You control Work's model and execution. In a coding CLI, explicitly request the skills you want.

```mermaid
flowchart TD
    A{"What did the user request?"} -->|Chat or direct Work| B["Stay outside the toolkit"]
    A -->|Mechanical operation| C["Give the command and check"]
    A -->|Substantial handoff or explicit CLI use| D["Agree on outcome and acceptance checks"]
    D --> E["Orchestrator chooses owners and dependencies"]
    E --> F["Controller chooses mode, budget and stops"]
    F --> G["Router checks client, model and reasoning"]
    G --> H["Reconcile once if access or limits change the plan"]
    H --> I["One handoff with prompt and verification"]
    I --> J["Parent verifies the combined result or reports a blocker"]
```

These are decisions one agent can make in one pass. Skip missing skills, share context and check availability once. Name a client to keep the work there, or leave it open to compare all three. You choose settings and start the work. A handoff includes the primary configuration, any justified workers, one prompt, acceptance checks, stop rules and approval boundaries.

### Choose the mode

Use normal execution for a direct fix. Plan interactively if the outcome needs judgment. A goal helps when an agent must investigate, test and correct a clear, measurable result over several turns and the autonomy is worth the usage. Split at real decisions or verification gates. Monitoring is for repeated checks over time.

Only claim completion with evidence for every required check. Preserve failing tests and report unverified work. If access, progress, scope or budget runs out, return a checkpoint with paths, results, failed attempts and the next safe action. On cancellation stop work. Reassess a changed objective before continuing. A goal grants no extra permissions.

| CLI | Goal and stop controls | Limits to check before starting |
| --- | --- | --- |
| [Codex](https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex) | Start with `/goal <objective>`. Inspect with `/goal`. Use `/goal pause`, `/goal edit`, `/goal resume` or `/goal clear` in the thread. Clearing leaves edits intact. | 4,000 characters. Link a longer acceptance matrix in the checkout. The [configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference) defines `goals.max_goal_token_budget` as the default and ceiling for new goals. No configured ceiling if omitted. [Desktop Persistent mode](https://learn.chatgpt.com/docs/long-running-work) can fix effort and use different controls. |
| [Claude Code](https://code.claude.com/docs/en/goal) | `/goal <condition>` starts or replaces one session goal. `/goal` shows status and `/goal clear` removes it. An active goal can return on session resume with counters reset. | 4,000 characters. A model evaluates the transcript, including any time or turn clause. Show test results. Check workspace trust and [hook rules](https://code.claude.com/docs/en/hooks). Errors may clear, pause or retry. The documented [`--max-turns`](https://code.claude.com/docs/en/cli-reference) applies only in print mode. Verify installed support. |
| [Antigravity](https://antigravity.google/docs/commands/goal/) | `/goal <objective>` prompts the agent to keep checking until it verifies completion. Tell it “Stop the current goal” to cancel. A new goal cancels the previous one. | No documented iteration cap, character limit or dedicated pause/resume pair. Avoid unattended use when intervention might be needed to stop. |

For example, where supported, `codex -c goals.max_goal_token_budget=40000` starts a session with an illustrative token budget for new goals. Use an approved amount and check support first. This setting does not specify elapsed time, turns or subscription spend. Instructions to stop after two attempts are advisory. If you require a hard stop the client cannot guarantee, use a bounded normal prompt or a smaller safe milestone. Check that a stopped goal or job is actually inactive.

### Examples

| Request | Suggested response |
| --- | --- |
| Show the branch | Run `git branch --show-current`. No model comparison. |
| Fix mobile overflow | Use one normal prompt. “Fix the CSS rule, check 375 px and desktop widths, and report the diff and results.” |
| Repair duplicate imports across crash points | Use the example goal below if the session supports its controls. |
| Migrate storage and consumers | First verify dual reads and rollback on fixtures. Then migrate consumers and run contract tests. Require a cutover decision before removing the old format. Give each ready milestone a separate budget. |
| Monitor one CI run | With approval, check run 42 read-only every 10 minutes until it ends or 16:00 UTC today, whichever comes first. Report once here, cancel and verify removal. No rerun or deployment. |
| Review a consequential change across providers | Have the user carry an approved, sanitized diff and base revision from Codex to Claude Code for read-only review. The Codex owner resolves findings and reruns integration tests. |
| Staging credentials are missing | Pause or cancel using the client's controls. Report the blocked staging check, local results and required access. Resume only after authorized provisioning. |
| “Make checkout feel premium” | Agree on mockups and obtain human visual review. Keep this interactive until there are measurable criteria. |

**Example handoff.** Suppose the Codex picker confirms a suitable current model and effort, standard speed and the approved 40,000-token setting above. Keep those settings and one owner. Inspect `/goal` before starting. Pause with `/goal pause` if intervention is needed.

```text
/goal Fix duplicate imports after restart in src/import only. Preserve the v1 API and data format. Require zero duplicates at all 40 crash points in the frozen replay suite and a passing regression suite. Do not weaken checks. Reproduce, correct and retest within the configured budget, reserving room for verification. Stop incomplete on missing access, dependency, design decision, scope change, budget exhaustion or two unproductive attempts. Do not repeat an unchanged failure. No workers, publishing or deployment. Report revision, paths and commands with results per criterion. If blocked, include attempts, remaining checks and next safe action.
```

For authorized monitoring, Claude Code supports [`/loop 10m <check>`](https://code.claude.com/docs/en/scheduled-tasks). Ask Claude to cancel a fixed loop and list remaining tasks. Escape alone will not cancel it. Antigravity supports [`/schedule <when> <check>`](https://antigravity.google/docs/commands/schedule/) in the conversation. Select the job in `/tasks` and press `k` to cancel. Verify scheduler support separately elsewhere. A deadline written in a prompt requires follow-up if the scheduler cannot enforce it. Never assume permission to start a timer, hook or background job.

### Models and workers

Check the actual account and session. ChatGPT Pro, Claude Pro and Google AI Pro have separate allowances. No plan guarantees a particular model, remaining quota or lower total usage. Compare repeated reasoning, context growth, evaluators, workers, integration and rework. A stronger debugger may need fewer attempts. Keep an efficient setup when it meets the same checks. Avoid switches with little work left. Never enable paid overage automatically.

- [Codex](https://learn.chatgpt.com/docs/models) offers `/model` for available models and effort. Check [worker overrides and inherited settings](https://learn.chatgpt.com/docs/agent-configuration/subagents).
- [Claude Code](https://code.claude.com/docs/en/model-config) offers `/model` and `/effort`. Verify backend, Fast mode cost and [subagent settings](https://code.claude.com/docs/en/sub-agents) separately.
- [Antigravity](https://antigravity.google/docs/models/) lists IDs with `agy models`. Check quota groups and reset windows with [`agy usage`](https://antigravity.google/docs/cli/commands/usage/). A listed ID may have no allowance left. For a standalone model use `/model` or `agy --model <listed-id>` and only its supported effort. Native **Orchestrator** pairs a planner and executor in one conversation. Use Tab in `/model` to inspect both roles and efforts. Standalone effort flags do not configure this pair. Confirming a selection can persist it.

The parent owns continuation and final verification. Give authorized workers a base revision, dependencies, paths, finite deliverable and checks. Use separate writers or isolated worktrees and reconcile changes. Avoid stacking goals, native Orchestrator and [independent agents](https://antigravity.google/docs/subagents/?tab=cli) without a reason for each. Review at consequential boundaries. You launch external clients and transfer only approved context unless you authorize a supported alternative. Never transfer credentials.

## Install or update

The root router layout is unchanged. Each package has a `SKILL.md` and an adjacent `agents/openai.yaml`. For a Control Room import, package each separately under its skill name. Include only those two files for the root router. Follow the host's import instructions. Older archives need a fresh import.

### Personal links on Linux

Check the client's skill list first. Omit names already discovered elsewhere. For Claude, configure manual use below before linking. Run the desired lines from the reviewed checkout in Bash with GNU `ln`. The function skips existing files, directories and symlinks, including broken links. Inspect skipped entries if they point elsewhere.

```bash
skill_source="$(pwd -P)"
link_adaptive_skills() {
  local destination="$1" name source_dir
  shift
  mkdir -p "$destination" || return 1
  for name in "$@"; do
    source_dir="$skill_source/skills/$name"
    if [[ "$name" == adaptive-model-router ]]; then
      source_dir="$skill_source"
    fi
    [[ -f "$source_dir/SKILL.md" ]] || return 1
    if [[ -e "$destination/$name" || -L "$destination/$name" ]]; then
      printf 'Already present: %s\n' "$destination/$name"
      continue
    fi
    ln -sT "$source_dir" "$destination/$name" || return 1
  done
}
skills=(adaptive-model-router adaptive-agent-orchestrator adaptive-execution-controller)
# Shared by Codex and local Antigravity
link_adaptive_skills "$HOME/.agents/skills" "${skills[@]}"
# Optional Claude Code installation, after configuring manual use below
link_adaptive_skills "$HOME/.claude/skills" "${skills[@]}"
```

**Existing Codex users may already have the controller.** In a disposable home, Codex 0.180.0 discovered both nested packages through the root checkout link alone. Adding sibling links to the same targets still produced one entry each. Check each client's list separately. [Antigravity scans one level deep](https://antigravity.google/docs/customization-discovery/), so give it direct links for missing names. To expose only the router in Codex, use a separate named folder containing the root `SKILL.md` and `agents/openai.yaml` instead of linking the whole checkout.

To add only the controller, replace `"${skills[@]}"` with `adaptive-execution-controller` in the desired call. Keep the checkout in place. Links follow local edits immediately. For an existing Git checkout at `~/.agents/skills/adaptive-model-router`, keep it there and link missing siblings from that checkout. After publication and review, a clean checkout with the intended upstream can update with `git pull --ff-only`. Reload the clients after updates.

If links do not work, copy each `SKILL.md` to its own named skill directory and include `agents/openai.yaml` for Codex. To refresh an existing **regular Claude copy** after review, use the following example only if neither the directory nor file is a symlink. Merge any local edits or manual-only frontmatter separately.

```bash
copy="$HOME/.claude/skills/adaptive-model-router/SKILL.md"
diff -u "$copy" SKILL.md
# Only after reviewing that diff, for an uncustomized standalone copy
cp -i --backup=numbered SKILL.md "$copy"
```

### Explicit invocation and discovery

| Client | Structure | Execution | Routing |
| --- | --- | --- | --- |
| Codex CLI | `$adaptive-agent-orchestrator` | `$adaptive-execution-controller` | `$adaptive-model-router` |
| Claude Code | `/adaptive-agent-orchestrator` | `/adaptive-execution-controller` | `/adaptive-model-router` |
| Antigravity CLI | `/adaptive-agent-orchestrator` | `/adaptive-execution-controller` | `/adaptive-model-router` |

**[Codex](https://learn.chatgpt.com/docs/build-skills).** All three packages set `allow_implicit_invocation: false`. Check `/skills` or the `$` picker and restart if needed. For example, type `$adaptive-agent-orchestrator $adaptive-execution-controller $adaptive-model-router Prepare a handoff for the import repair.`

**[Claude Code](https://code.claude.com/docs/en/skills).** Merge the following entries into the existing `skillOverrides` object in `~/.claude/settings.json`. Preserve other settings. Alternatively select `user-only` in the project’s `/skills` menu. On older versions add `disable-model-invocation: true` to Claude-only copies. Keep shared files portable.

```json
{
  "skillOverrides": {
    "adaptive-model-router": "user-invocable-only",
    "adaptive-agent-orchestrator": "user-invocable-only",
    "adaptive-execution-controller": "user-invocable-only"
  }
}
```

Check `/skills` and use `/reload-skills` or restart. Supported interactive terminals can stack the three slash names at the start of one message. Print mode and SDK calls expand only the first. Submit a proposed native goal separately after review.

**[Antigravity CLI](https://antigravity.google/docs/cli/reference/).** Reuse the shared links. Check `/skills` and run `/skills reload` after changes. Invoke a skill by its slash name. Do not assume Claude-style stacking. For a combined handoff you can supply the three reviewed instructions explicitly in one request.

Antigravity can [discover skills automatically](https://antigravity.google/docs/skills/). Explicit use here is an instruction, without a documented manual-only switch. `disable-slash-command` hides manual invocation while leaving discovery active. Neither Codex nor Claude settings protect this client. To hide the entries in a workspace, merge this top-level [exclusion](https://antigravity.google/docs/customization-discovery/) into `.agents/skills.json`. Check legacy locations for overrides, reload and confirm the entries disappeared. This also hides slash commands. Supply the reviewed instructions manually when needed.

```json
{
  "exclude": ["adaptive-model-router", "adaptive-agent-orchestrator", "adaptive-execution-controller"]
}
```

See [TESTING.md](TESTING.md) for the validation history, measured prompt comparison and limits of the evidence.
