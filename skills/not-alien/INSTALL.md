# Install not-alien

Steps for an AI agent (or a person) installing not-alien from https://github.com/mo-waseem/skills.

## 1. Pick the mode

For OpenCode and Claude Code, ask before installing or changing settings unless the user already chose a mode:

> How do you want to use not-alien?
>
> - **Always on:** Load the rules in every new session across all projects.
> - **On demand:** Install the skill without loading the rules at startup. Use `@not-alien` in OpenCode or `/not-alien` in Claude Code.

Wait for the answer. Do not pick a default. For other agents, this guide covers on demand only (2d).

## 2a. Claude Code, always-on

```bash
claude plugin marketplace add mo-waseem/skills
claude plugin install not-alien@mo-waseem-skills
touch "${CLAUDE_CONFIG_DIR:-$HOME/.claude}/.not-alien-always"
```

If `~/.claude/skills/not-alien` exists from an older `npx` install, remove it so `/not-alien` is not listed twice:

```bash
npx skills remove not-alien --global --yes
```

## 2b. Claude Code, on demand

```bash
claude plugin marketplace add mo-waseem/skills
claude plugin install not-alien@mo-waseem-skills
```

If switching from always on, remove the flag with `rm -f "${CLAUDE_CONFIG_DIR:-$HOME/.claude}/.not-alien-always"`.

## 2c. OpenCode, either mode

Install the skill globally:

```bash
npx skills add mo-waseem/skills --skill not-alien --agent opencode --global --yes
```

Find the installed `SKILL.md`. Check `~/.config/opencode/skills/not-alien/SKILL.md` and `~/.agents/skills/not-alien/SKILL.md`. Use one verified path. If neither exists, check the install output before continuing.

- **On demand:** Stop setup here. If switching from always on, remove only the not-alien path from `instructions`.
- **Always on:** Append the verified path once to `instructions` in the existing global `~/.config/opencode/opencode.json` or `opencode.jsonc`. Keep other entries, settings, and comments. If neither file exists, create `opencode.json`. Example for a new file:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": ["~/.config/opencode/skills/not-alien/SKILL.md"]
}
```

OpenCode skips missing files. Check that the configured path matches the installed file.

## 2d. Other agents, on demand

```bash
npx skills add mo-waseem/skills --skill not-alien --global --yes
```

Add `--agent <name>` to target one agent: `claude-code`, `codex`, `opencode`, or `hermes-agent`.

No `npx`? Clone the repo and copy the `skills/not-alien` folder into the agent's skills folder:

| Agent | Skills folder |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.codex/skills/` |
| OpenCode | `~/.config/opencode/skills/` |
| Hermes Agent | `~/.hermes/skills/` |

## 3. Check

- OpenCode: verify the skill file exists and the global `instructions` list includes it once for always on or zero times for on demand.
- Plugin: `claude plugin list` shows `not-alien@mo-waseem-skills` as enabled.
- `npx` or copy: `skills/not-alien/SKILL.md` exists in the agent's skills folder.

## 4. Tell the user

- Confirm the selected mode. OpenCode reloads settings automatically. Restart Claude Code after plugin changes.
- On demand: use `@not-alien` in OpenCode, `$not-alien` in Codex, or `/not-alien` in Claude Code and Hermes.
- Say "don't use not-alien" to stop for the current session.
- To disable always-on for future sessions, remove the not-alien entry from OpenCode's `instructions` or remove the Claude Code flag as shown in 2b.

## Remove

For OpenCode, remove only the not-alien path from `instructions` if present, then run:

```bash
npx skills remove not-alien --agent opencode --global --yes
```

For Claude Code:

```bash
claude plugin uninstall not-alien@mo-waseem-skills
rm -f ~/.claude/.not-alien-always
npx skills remove not-alien --global --yes
```
