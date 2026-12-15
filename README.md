# Mo Waseem Skills

Reusable skills for AI coding agents that follow the open Agent Skills format.

## Available skills

### RightArch

Helps an agent answer:

> What is the minimum architecture this software deserves?

It assesses project complexity, assigns an architecture budget, avoids premature abstractions, and preserves necessary engineering quality such as testing, security, validation, transactions, and reliability.

Paste this prompt into your agent to install [RightArch](skills/right-arch/README.md) across all projects:

```text
Install RightArch by following https://github.com/mo-waseem/skills/blob/main/skills/right-arch/INSTALL.md
```

### not-alien

Makes the agent reply in short, plain English. Code, commands, and error messages stay exact. See the [before and after examples](skills/not-alien/README.md#what-changes).

**70% less tokens, 69% less read-time** in an 11-task benchmark. See the [benchmark](https://htmlpreview.github.io/?https://github.com/mo-waseem/skills/blob/main/skills/not-alien/benchmark.html).

In OpenCode and Claude Code, the [guided install](skills/not-alien/README.md#install) asks you to choose **Always on** or **On demand**. Always-on uses OpenCode's built-in instructions or the [Claude Code plugin](claude-plugins/README.md).

## Install

Install interactively and choose the target agents:

```bash
npx skills add mo-waseem/skills
```

Install only the RightArch skill:

```bash
npx skills add mo-waseem/skills \
  --skill right-arch
```

Install it globally for Claude Code, OpenCode, Codex, and Hermes Agent:

```bash
npx skills add mo-waseem/skills \
  --skill right-arch \
  --agent claude-code \
  --agent opencode \
  --agent codex \
  --agent hermes-agent \
  --global
```

Install only the not-alien skill:

```bash
npx skills add mo-waseem/skills \
  --skill not-alien
```

For non-interactive installation, add `--yes`.

### Claude Code plugins

Some skills also ship as Claude Code plugins, for features a plain skill can't have, like always-on mode:

```bash
claude plugin marketplace add mo-waseem/skills
claude plugin install not-alien@mo-waseem-skills
```

See [claude-plugins/README.md](claude-plugins/README.md).

## Supported agents

Skills in this repository can be installed for any of these agents:

| Agent | `--agent` | Project path | Global path |
| --- | --- | --- | --- |
| Claude Code | `claude-code` | `.claude/skills/` | `~/.claude/skills/` |
| OpenCode | `opencode` | `.agents/skills/` | `~/.config/opencode/skills/` |
| Codex | `codex` | `.agents/skills/` | `~/.codex/skills/` |
| Hermes Agent | `hermes-agent` | `.hermes/skills/` | `~/.hermes/skills/` |

The `skills` CLI automatically detects installed agents. You can also target one or more agents explicitly with the `--agent` option.

## Use

Explicit invocation varies by agent:

```text
Claude Code: /right-arch      /not-alien
Codex:       $right-arch      $not-alien
Hermes:      /right-arch      /not-alien
OpenCode:    @right-arch      @not-alien
```

Example request:

```text
Use the right-arch skill to assess this project before implementing the feature.
```

The skill can also be selected automatically when a request concerns software architecture, project structure, code simplification, or overengineering.

## Update

```bash
npx skills update right-arch
npx skills update not-alien
```

## Repository structure

```text
.claude-plugin/
└── marketplace.json
claude-plugins/
└── not-alien/
    ├── .claude-plugin/plugin.json
    ├── hooks/
    └── skills/not-alien/SKILL.md
skills/
├── not-alien/
│   ├── INSTALL.md
│   ├── README.md
│   ├── benchmark.html
│   ├── SKILL.md
│   └── agents/
│       └── openai.yaml
└── right-arch/
    ├── INSTALL.md
    ├── README.md
    ├── SKILL.md
    └── agents/
        └── openai.yaml
```
