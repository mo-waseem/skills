# Install RightArch

Install `right-arch` globally for the agent the user named. Otherwise, use the agent running this prompt. Ask which agent only if you can't identify it.

| Agent | CLI name | Global skills folder |
| --- | --- | --- |
| Claude Code | `claude-code` | `~/.claude/skills/` |
| OpenCode | `opencode` | `~/.config/opencode/skills/` |
| Codex | `codex` | `~/.codex/skills/` |
| Hermes Agent | `hermes-agent` | `~/.hermes/skills/` |

## 1. Install

Replace `<agent>` with the CLI name from the table:

```bash
npx --yes skills add mo-waseem/skills --skill right-arch --agent <agent> --global --yes
```

If `npx` is unavailable, clone `https://github.com/mo-waseem/skills.git` into a temporary directory. Copy `skills/right-arch` into the agent's global skills folder. If `right-arch` already exists, verify it before replacing anything.

## 2. Verify

Check the install output for the destination. Open `right-arch/SKILL.md` there and confirm its header contains `name: right-arch`. Some agents share `~/.agents/skills/`.

If installation or verification fails, report the error and the next step. Otherwise, tell the user which agent and path you verified. Suggest this first request:

```text
Use RightArch to review this project's architecture.
```
