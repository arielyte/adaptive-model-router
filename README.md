# Adaptive Model Router and Adaptive Agent Orchestrator

Two independent Agent Skills help prepare and execute work in Codex CLI, Claude Code and Google Antigravity CLI (`agy`). Use the orchestrator to decide how to organize the task, then the router to choose suitable models and settings.

- **Adaptive Model Router** recommends a client, model and reasoning settings for the task. It checks current authoritative sources when needed and distinguishes models you can select from public releases whose availability is uncertain. The router lives at [the repository root](SKILL.md).
- **Adaptive Agent Orchestrator** decides how to organize the work. It weighs terminal commands or a script, one agent, independent review, sequential or parallel delegation, and a mix of dependent and parallel work. Its instructions are in [the orchestrator skill folder](skills/adaptive-agent-orchestrator/SKILL.md).

The two decisions are separate so you can use either skill on its own. Together, they choose the execution strategy first, then use one verified model catalog to recommend settings for the parent and any justified workers. The plan can change if model access or delegation costs change. The parent verifies the integrated result.

## From Control Room to your coding CLI

```mermaid
flowchart TD
    A["Control Room plans the task"] --> B{"Substantial coding CLI handoff?"}
    B -->|Direct Work or ordinary chat| D["Continue outside both skills"]
    B -->|Mechanical task| E["Give a command or script"]
    B -->|Yes| C["Choose the simplest execution strategy"]
    C --> F["Route to the chosen or best-fit coding client"]
    F --> G["Return settings, prompt and verification steps"]
    G --> H["User starts Codex, Claude Code or Antigravity"]
    H --> I["Implementation and any authorized review"]
    I --> J["Integration owner verifies the result"]
```

Name a client if you have a preference. Otherwise ask the Control Room to compare the clients you can use. Look at what each can do for this task, how much reasoning it needs, what tools it can access, and how much setup, usage and checking it will take. Antigravity is an option from the start, including when Codex and Claude Code both have capacity. A substantial handoff includes the settings, implementation prompt and checks. A straightforward terminal task can go straight to commands.

A Control Room may run in ChatGPT Work. Direct Work tasks, including file edits, GitHub operations, asset uploads and ordinary conversations, are outside both skills' scope. You control Work's model and execution approach, including when the same chat acts as your Control Room.

### Invoke the skills

| Client | Orchestrator | Router |
| --- | --- | --- |
| Codex CLI | `$adaptive-agent-orchestrator` | `$adaptive-model-router` |
| Claude Code (interactive terminal) | `/adaptive-agent-orchestrator` | `/adaptive-model-router` |
| Antigravity CLI (interactive terminal) | `/adaptive-agent-orchestrator` | `/adaptive-model-router` |

Use both at the start of a substantial task when useful. Codex packages set explicit-only invocation through `agents/openai.yaml`. For Claude Code, configure the manual-only setting in the installation section below. Claude Code's interactive terminal supports stacking both slash skills at the beginning of one message; older clients may require separate invocations. Non-interactive `claude -p` and SDK calls load only the first stacked skill, so do not assume the same invocation syntax works there.

In a Control Room, provide or select the skill instructions for the external CLI handoff. [Claude Code skills](https://code.claude.com/docs/en/skills)

### Antigravity models and execution

Use `agy models` for exact IDs and `agy usage` for the signed-in account's quota groups and available reset times. The account may offer Gemini and partner models. Google AI Pro baseline quota is shared by models within a quota group. AI credits may cover overages if enabled. API-key or Cloud billing is separate. A listed model may still be out of quota. [Models](https://antigravity.google/docs/models/) · [CLI usage](https://antigravity.google/docs/cli/commands/usage/) · [Plans](https://antigravity.google/docs/plans/) · [Google AI Pro](https://support.google.com/googleone/answer/14534406?hl=en)

For standalone use, select a model and its available effort in `/model`, or start with `agy --model <listed-id>`. Use `/effort` or `--effort` only when supported for that model. Native **Orchestrator** uses a planner and executor in one conversation. On eligible accounts, open `/model`, highlight Orchestrator and use Tab to move between the model and effort fields for both roles. Standalone effort controls do not set those fields. Adaptive Agent Orchestrator is our policy for deciding whether to use that built-in loop, one agent, a script, delegates or a reviewer. Native subagents and optional modes such as Swarm, Boost and Teamwork add separate agents. Those modes require an explicit choice. [Model controls](https://antigravity.google/docs/models/) · [CLI reference](https://antigravity.google/docs/cli/reference/) · [Antigravity agent patterns](https://antigravity.google/docs/learn/choosing-an-agent-pattern/)

### When multiple clients or agents are worthwhile

For substantial independent work, separate owners can work in parallel once they agree on a stable interface. For example, one client can build a game engine while another builds its interface. A consequential feature can benefit from a separate client reviewing a specific diff. Keep tightly coupled work with one owner if a split would add more coordination than value.

For each handoff, pass the agreed contract, base revision, owned files, deliverable and checks. Use separate branches or worktrees for overlapping writes, or give shared files one owner. Ask each client to report changed paths or findings, checks and blockers. One owner integrates and verifies the result. You launch the clients and transfer approved context unless you authorize a supported mechanism. [Codex subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) · [Claude Code subagents](https://code.claude.com/docs/en/sub-agents) · [Antigravity subagents](https://antigravity.google/docs/subagents/?tab=cli)

## Install or update

### Shared personal installation for Codex CLI and Antigravity CLI

Run this in the reviewed checkout. Each link is optional and uses a separate name in the personal Agent Skills directory. The commands fail if the corresponding destination already exists. Keep the checkout in place and update it to a reviewed revision when you want to update the linked skills.

```bash
skill_source="$(pwd -P)"
mkdir -p "$HOME/.agents/skills"
ln -sT "$skill_source" "$HOME/.agents/skills/adaptive-model-router"
ln -sT "$skill_source/skills/adaptive-agent-orchestrator" \
  "$HOME/.agents/skills/adaptive-agent-orchestrator"
```

These commands use GNU `ln`. Codex supports symlinked skill folders. Restart the CLI if changes do not appear. [Codex skill installation and invocation](https://learn.chatgpt.com/docs/build-skills)

Antigravity CLI also reads `~/.agents/skills/`. If you already have these links for Codex, reuse them. Run `/skills` to check both names and `/skills reload` after updating the checkout. Antigravity CLI 1.6.1 listed both skills through these links during local validation. Use either slash command explicitly when you want the skill. [Antigravity skill discovery](https://antigravity.google/docs/skills/) · [CLI reference](https://antigravity.google/docs/cli/reference/)

**Antigravity activation.** The skill instructions require an explicit request in the CLI. Antigravity can still discover and load a relevant installed skill by itself. Google documents no manual-only switch for discovered skills. Its `disable-slash-command` field hides manual slash invocation and leaves automatic discovery available. Codex and Claude controls apply to their own clients. If you need enforced manual use in an Antigravity workspace, use the top-level `exclude` in that workspace's `.agents/skills.json` to hide the two shared skill names, then explicitly give `agy` the reviewed instructions in your prompt when needed. A temporary workspace test confirmed that exclusion hides both skills and their slash entries. Legacy Antigravity skill folders can take precedence over exclusions. [Antigravity slash commands](https://antigravity.google/docs/slash-commands/) · [Discovery manifests](https://antigravity.google/docs/customization-discovery/)

Merge this entry into an existing workspace manifest if you use the exclusion option.

```json
{
  "exclude": ["adaptive-model-router", "adaptive-agent-orchestrator"]
}
```

### Personal Claude Code skills

From the same reviewed checkout, install the two skill folders separately. On Linux with GNU `ln`:

```bash
mkdir -p "$HOME/.claude/skills"
ln -sT "$PWD" "$HOME/.claude/skills/adaptive-model-router"
ln -sT "$PWD/skills/adaptive-agent-orchestrator" \
  "$HOME/.claude/skills/adaptive-agent-orchestrator"
```

If a destination already exists, inspect it and update it separately; do not overwrite it or create a duplicate. If your Claude Code version or environment does not follow these links, copy the respective `SKILL.md` into each personal skill directory instead and refresh those copies when you update the checkout.

**Keep activation explicit.** Claude Code does not use Codex's `agents/openai.yaml`. Merge these two entries into the existing `skillOverrides` object in `~/.claude/settings.json` (do not replace other settings):

```json
{
  "skillOverrides": {
    "adaptive-model-router": "user-invocable-only",
    "adaptive-agent-orchestrator": "user-invocable-only"
  }
}
```

Alternatively, on versions supporting the `/skills` menu visibility controls, select `user-only` for each skill in the desired project. For older versions without `skillOverrides`, install separate Claude-only copies of the skill files and add `disable-model-invocation: true` to their YAML frontmatter. Keep the shared source frontmatter portable; do not add Claude-specific fields to packages intended for ChatGPT uploads or strict Agent Skills validators.

Restart Claude Code or use `/reload-skills` where available, then check `/skills`. At the interactive prompt, for example:

```text
/adaptive-agent-orchestrator /adaptive-model-router Evaluate this implementation plan before changing files.
```

Use `/model` and `/effort` to inspect or choose supported settings; Fast mode is optional and account-dependent. The router considers current available Fable, Opus, Sonnet, Haiku and other supported models, rather than using a fixed version table. [Model configuration](https://code.claude.com/docs/en/model-config) · [Skill visibility and invocation](https://code.claude.com/docs/en/skills)

### Existing router installation

A Git checkout at `~/.agents/skills/adaptive-model-router` still uses its root `SKILL.md`. Once the reviewed revision is available on its configured upstream, update that checkout with `git -C "$HOME/.agents/skills/adaptive-model-router" pull --ff-only`. Use the local checkout instructions above if you want to link the reviewed changes before publication, after moving the existing installation aside yourself. To install the orchestrator separately, run just the directory creation and orchestrator link from the reviewed source checkout. If your CLI already lists the nested skill from an existing install, use that entry and skip a duplicate link.

For a Control Room that accepts local skills, provide the orchestrator skill folder and the router's root `SKILL.md` with its adjacent `agents/openai.yaml` in a separate skill folder. Follow the client's import instructions and select the skills for Codex, Claude Code or Antigravity CLI handoff planning. Older release archives contain the policies from their release and require an updated package to pick up these instructions.

## Limits and test status

The skills provide instructions. You select the primary model. Supported reasoning effort and speed depend on the model and session, and worker overrides depend on the available tools and policy. Codex documents model and effort overrides for subagents, parent sandbox and approval inheritance, and a service tier that follows the root session. Claude Code also supports subagent model and effort configuration subject to version, provider and session restrictions. Do not assume identical effort or speed labels across clients. The skills need no runtime dependencies or API service. The read-only Antigravity checks covered the model list, account quota, role picker and shared skill discovery. Live skill behavior and worker overrides, permissions and worktree isolation still need an execution test. [Codex model selection](https://learn.chatgpt.com/docs/models) · [Codex subagent settings](https://learn.chatgpt.com/docs/agent-configuration/subagents) · [Configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference)

See [the test scenarios and validation record](TESTING.md) for static checks, simulated decisions and pending live evaluations. Usage savings have yet to be measured.
