# Roster (priority order)

| # | Worker | provider | model | options |
|---|---|---|---|---|
| 1 | Cursor Opus | `cursor` | `claude-opus-5-5` | `effort: medium` |
| 2 | OpenCode DeepSeek | `opencode` | `opencode/deepseek-v4.1-flash-free` | `variant: high` |
| 3 | Cursor Grok | `cursor` | `grok` | catalog default |
| 4 | Cursor Sonnet | `cursor` | `claude-sonnet-5-5` | `effort: high` |

## Fallback supervisor (optional)

- provider: `cursor`, model: `claude-opus-5-5`, options: `effort: high`

## Worker skills (optional)

Files every worker must read before starting (or leave empty):

- `~/.claude/skills/my-coding-rules/SKILL.md`
