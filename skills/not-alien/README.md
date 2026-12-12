# not-alien

**Plain English from your AI agent. Short answers, common words, no filler.**

**70% less tokens, 69% less read-time** in our [11-task benchmark](#benchmark).

AI agents often write like aliens: long sentences, rare words, and polite filler around a small answer. not-alien makes your agent write like a clear human. Every sentence should be easy to read the first time, even if English is not your first language.

## Install

Copy and paste this prompt into your AI agent:

```text
Install not-alien by following https://github.com/mo-waseem/skills/blob/main/skills/not-alien/INSTALL.md
```

In OpenCode and Claude Code, the agent asks **“Always on or on demand?”** unless you already chose a mode.

- **Always on:** Load the rules in every new session across all projects.
- **On demand:** Install the skill without loading the rules at startup.

See [INSTALL.md](INSTALL.md) for every step.

For a manual install, run:

```bash
npx skills add mo-waseem/skills --skill not-alien
```

Then turn it on in your agent:

```text
Claude Code: /not-alien
Codex:       $not-alien
Hermes:      /not-alien
OpenCode:    @not-alien
```

Once on, it shapes every reply, even when you don't ask for short answers. Say "don't use not-alien" to turn it off.

## Always-on (OpenCode)

Follow [OpenCode setup](INSTALL.md#2c-opencode-either-mode) to install globally and add the installed `SKILL.md` path to OpenCode's [`instructions`](https://opencode.ai/docs/instructions/). OpenCode loads the rules automatically. No plugin or restart needed.

Say "don't use not-alien" to stop for this session. To switch to on demand, remove only the not-alien path from `instructions`.

## Always-on (Claude Code)

To start every session with not-alien already on, install it as a Claude Code plugin instead:

```bash
claude plugin marketplace add mo-waseem/skills
claude plugin install not-alien@mo-waseem-skills
```

Then turn always-on on:

```bash
touch ~/.claude/.not-alien-always
```

Restart Claude Code. A hook now loads the rules at the start of every session.

- Turn always-on off: `rm ~/.claude/.not-alien-always`
- Turn it off for one session: say "don't use not-alien"
- `/not-alien` still works on demand when the flag file is not there

If you installed with `npx` before, remove that copy so `/not-alien` isn't listed twice:

```bash
rm -rf ~/.claude/skills/not-alien
```

## What changes

<table>
<tr>
<td width="50%">

### Before

> Great question! In order to facilitate the resolution of this issue, it would perhaps be advisable to initially verify whether the configuration file has been properly instantiated prior to the execution of the deployment script. This is essentially a common pitfall that tends to arise in these kinds of setups. Let me know if you need anything else!

</td>
<td width="50%">

### After

> Check that the config file exists before you run the deploy script.

</td>
</tr>
</table>

## What you get

- **Faster reading.** The answer is in the first line, not the third paragraph.
- **Easier English.** Common words and short sentences. Good for non-native readers and for tired eyes.
- **Fewer tokens.** Shorter replies cost less and leave more room in the context window.
- **Less noise.** No "Great question!", no "Hope this helps!", no recap of what was just said.
- **Nothing important lost.** Code, commands, file paths, and error messages stay exact. Safety warnings stay.

## Benchmark

We answered 11 tasks twice, once with not-alien and once without it.

- **70% fewer output tokens.** The median saving per task was 47%.
- **69% less reading time.**
- **Simpler English in all 11 tasks.** School grade level 7 vs 10.8 (estimate).
- **Trade-off:** it kept about 71% of the key points. Design questions lost the most depth.

[View the benchmark](https://htmlpreview.github.io/?https://github.com/mo-waseem/skills/blob/main/skills/not-alien/benchmark.html) · [Source file](./benchmark.html)

## The rules

Full text in [SKILL.md](./SKILL.md).

1. **Plain words.** "use", not "utilize". No jargon unless you used it first. No idioms.
2. **Short sentences.** One idea each, 20 words or fewer, active voice. No filler hedges.
3. **Short replies.** Answer first. No preamble, no closing filler, no recap.
4. **Some things stay exact.** Code, commands, paths, URLs, errors, and product names are never simplified.
5. **Check before sending.** Would a non-native speaker understand each sentence on the first read? Can a sentence go? Remove it.

## When it writes more

- You ask it to "explain" or "walk me through" something. It explains fully, still in plain words.
- A risky action needs a warning or a confirmation.

## Tune it

Fork [mo-waseem/skills](https://github.com/mo-waseem/skills), edit `skills/not-alien/SKILL.md`, then install from your fork:

```bash
npx skills add <your-username>/skills --skill not-alien
```
