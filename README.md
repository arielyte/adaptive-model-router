# Adaptive Model Router and Adaptive Agent Orchestrator

Two independent Agent Skills help prepare and execute Codex CLI and Claude Code work. Use the orchestrator to decide how to organize the task, then the router to choose suitable models and settings.

- **Adaptive Model Router** recommends the model, reasoning effort and speed the task calls for. It checks current authoritative sources when needed and distinguishes models you can select from public releases whose availability is uncertain. The router lives at [the repository root](SKILL.md).
- **Adaptive Agent Orchestrator** decides how to organize the work. It weighs terminal commands or a script, one agent, independent review, sequential or parallel delegation, and a mix of dependent and parallel work. Its instructions are in [the orchestrator skill folder](skills/adaptive-agent-orchestrator/SKILL.md).

The two decisions are separate so you can use either skill on its own. Together, they choose the execution strategy first, then use one verified model catalog to recommend settings for the parent and any justified workers. The plan can change if model access or delegation costs change. The parent verifies the integrated result.

## From Control Room to your coding CLI

```mermaid
flowchart TD
    A["Control Room plans the task"] --> B{"Coding CLI handoff?"}
    B -->|Yes| C["Orchestrator chooses the strategy"]
    B -->|Direct Work task| D["Work uses the user's chosen approach"]
    C -->|Terminal operation| E["Use commands"]
    C -->|Implementation| F["Router recommends target CLI settings"]
    F --> G["Control Room returns the plan and prompt"]
    G --> H["Codex or Claude Code executes and verifies"]
```

Ask your Control Room to use either or both skills when preparing a Codex CLI or Claude Code implementation prompt. Specify your preferred CLI, or ask it to compare the two when that would help. For substantial work, the handoff includes the strategy, primary settings, any justified workers and their settings, dependencies, verification and the implementation prompt. Use the settings your target CLI session supports, then run the prompt. A straightforward terminal task can go straight to commands.

A Control Room may run in ChatGPT Work. Direct Work tasks, including file edits, GitHub operations, asset uploads and ordinary conversations, are outside both skills' scope. You control Work's model and execution approach, including when the same chat acts as your Control Room.

### Invoke the skills

| Client | Orchestrator | Router |
| --- | --- | --- |
| Codex CLI | `$adaptive-agent-orchestrator` | `$adaptive-model-router` |
| Claude Code (interactive terminal) | `/adaptive-agent-orchestrator` | `/adaptive-model-router` |

Use both at the start of a substantial task when useful. Codex packages set explicit-only invocation through `agents/openai.yaml`. For Claude Code, configure the manual-only setting in the installation section below. Claude Code's interactive terminal supports stacking both slash skills at the beginning of one message; older clients may require separate invocations. Non-interactive `claude -p` and SDK calls load only the first stacked skill, so do not assume the same invocation syntax works there.

In a Control Room, provide or select the skill instructions for the external CLI handoff. [Claude Code skills](https://code.claude.com/docs/en/skills)

### When multiple agents are worthwhile

Consider parallel workers for substantial independent work with a stable interface and separate write ownership. For example, frontend and backend workers can work concurrently after agreeing on the API contract. A migration with application changes that depend on its result should proceed in order. A consequential change may benefit from a separate reviewer. A single agent usually suits tightly coupled debugging, and a script can handle hundreds of uniform edits.

Delegate only when the expected benefit covers the time and usage spent on handoffs, duplicated context, integration and rework. Use native delegation only when your session supports it and you have authorized it. [Codex subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) · [Claude Code subagents](https://code.claude.com/docs/en/sub-agents)

## Install or update

### Personal Codex CLI skills from a local checkout

Run this in the reviewed checkout. Each link is optional and uses a separate name in the personal Agent Skills directory. The commands fail if the corresponding destination already exists. Keep the checkout in place and update it to a reviewed revision when you want to update the linked skills.

```bash
skill_source="$(pwd -P)"
mkdir -p "$HOME/.agents/skills"
ln -sT "$skill_source" "$HOME/.agents/skills/adaptive-model-router"
ln -sT "$skill_source/skills/adaptive-agent-orchestrator" \
  "$HOME/.agents/skills/adaptive-agent-orchestrator"
```

These commands use GNU `ln`. Codex supports symlinked skill folders. Restart the CLI if changes do not appear. [Codex skill installation and invocation](https://learn.chatgpt.com/docs/build-skills)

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

For a Control Room that accepts local skills, provide the orchestrator skill folder and the router's root `SKILL.md` with its adjacent `agents/openai.yaml` in a separate skill folder. Follow the client's import instructions and select the skills for Codex or Claude Code handoff planning. Older release archives contain the policies from their release and require an updated package to pick up these instructions.

## Limits and test status

The skills provide instructions. You select the primary model. Supported reasoning effort and speed depend on the model and session, and worker overrides depend on the available tools and policy. Codex documents model and effort overrides for subagents, parent sandbox and approval inheritance, and a service tier that follows the root session. Claude Code also supports subagent model and effort configuration subject to version, provider and session restrictions. Do not assume identical effort or speed labels across clients. The skills need no runtime dependencies or API service. [Codex model selection](https://learn.chatgpt.com/docs/models) · [Codex subagent settings](https://learn.chatgpt.com/docs/agent-configuration/subagents) · [Configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference)

See [the test scenarios and validation record](TESTING.md) for static checks, simulated decisions and pending live evaluations. Usage savings have yet to be measured.
