# workingovertime

`workingovertime` is a wrangler for multi-provider agent harnesses like T3 Code and Zed. It wrangles whatever agents the harness can run. Give it a task, and it splits the work across your workers. It skips agents that are down, checks diffs and test runs, and moves a job to the next agent if one hits a usage limit.

## Install

Clone it into the shared agent skills folder, so any agent that reads `~/.agents/skills/` picks it up:

```bash
git clone https://github.com/RomanticTinkerer/workingovertime ~/.agents/skills/workingovertime
```

Claude Code only reads `~/.claude/skills/`, so link it there too:

```bash
mkdir -p ~/.claude/skills && ln -s ../../.agents/skills/workingovertime ~/.claude/skills/workingovertime
```

## First run

If `roster.md` does not exist next to `SKILL.md`, the skill checks which agents your harness can run and shows what is available. It then asks which workers you want and in what priority order. You can also name a fallback supervisor and any skill files every worker should read first.

Your answers go into `roster.md` next to `SKILL.md`. To set it up ahead of time, copy [roster.example.md](roster.example.md) to `roster.md` and edit it.

## Naming workers per request

To override `roster.md` for one task, name the workers in your prompt, like "use opencode and grok on this" or "only cursor opus".

## Update

Run `git pull` inside the skill folder. Because `roster.md` is in `.gitignore`, updates leave your worker list alone.

## How It's Made

I write long, detailed prompts describing what workingovertime should do, and Claude (an AI coding assistant) writes most of the code from them. I review, test and ship it myself.
