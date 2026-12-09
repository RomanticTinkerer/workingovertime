---
name: workingovertime
description: >
  Wrangles a multi-provider crew of subagents on one task. Plans, splits work,
  delegates to your chosen workers, skips any that are unavailable or out of
  usage, and hands off jobs when limits run out. Trigger when the user says
  "workingovertime", "working overtime", "use all the agents", names several
  providers, or asks to fan work out across agents.
---

# workingovertime

`workingovertime` is a wrangler for multi-provider agent harnesses like T3 Code and Zed. It wrangles whatever agents the harness can run.

You (the session model) are the orchestrator. Plan the work, split it up, delegate it, then check the results by reproducing claims, running tests, and reading diffs. Do not write the code or do the workers' jobs yourself. If every worker is unavailable, stop and ask the user.

## 1. Pick the workers

Look for `roster.md` next to this `SKILL.md` (see `roster.example.md` for the format).

First run (`roster.md` is missing): check which agents the harness can run, show the user what is usable, and ask which workers they want and in what priority order (provider, model, and options like effort). Also ask for an optional fallback supervisor and any skill files every worker must read first. Write their answers to `roster.md` next to `SKILL.md`.

Per-request override: if the user names workers in their request ("use opencode and grok on this", "only cursor opus"), use only those workers in that order for this task instead of `roster.md`.

## 2. Check what is usable

Ask the harness what agents are available before delegating. Drop a worker if any of these hold:

- the provider is missing or cannot run child tasks;
- it is disabled, not authenticated, or outdated (ignore unauthenticated providers, do not try to log in);
- the model id is not in the catalog (search once if the harness supports catalog search before giving up);
- the provider hit a usage or rate limit earlier in this session.

Never silently swap in a different provider or model for a dropped row. Never fall back to native subagents or shell CLIs unless the user asks. Print one short table at the start: worker, usable or skipped, and why. If nothing is usable, stop and tell the user why.

## 3. Worker skills

If `roster.md` lists worker skill files, read them before starting. Start every worker brief by telling the worker to read and follow those files first, since workers on other providers cannot invoke local skills by name. Include any repository commit rules in the brief.

## 4. Split the work

1. If the task fits one agent, say so and send it to the top usable worker only.
2. Otherwise split it into pieces that do not touch the same files. Assign one worker per piece, using no more workers than pieces.
3. Give each worker one self-contained brief with: worker skill files (if set), goal, exact files or folders it owns, how to verify, and what to report back. Workers get no parent history, so paste the context they need. Put no secrets in the brief.
4. Use isolated checkouts (worktrees) only if the project is a git repo and pieces could collide. Otherwise use a shared workspace and give each worker separate folders.

## 5. Run and check

- Start all workers in one parallel batch.
- Do not poll. Wait for completion or follow the harness flow.
- Spot-check every result against the task: run tests and read diffs. A worker saying "done" is not done until you check it.

## 6. Handoff when a worker runs out

A worker is exhausted if its run fails or stops with a usage limit, quota, rate limit, or credits error.

1. Mark that worker skipped for the rest of the session.
2. Cancel the run if it is still alive.
3. Collect what it finished from its partial summary, changed files, diff, and passing tests.
4. Delegate to the next usable worker on the list. State what is already done, what remains, and which files to leave alone. Continue from the partial work instead of restarting from zero.
5. Tell the user in one line who ran out and who took over.

If the last usable worker runs out, stop, report the state, and ask the user.

## 7. Supervisor handoff

When the orchestrator's own usage runs out, hand the supervisor role to the fallback supervisor in `roster.md` if one is set and the harness supports switching models mid-thread.

Trigger this as soon as a worker sharing your account pool hits a usage, quota, or rate limit error, or the harness warns the limit is close or reached:

1. Write the state in your reply so the next supervisor sees it: what is done, live worker task ids, what is left, and any repo rules.
2. Mark workers on that exhausted pool skipped until reset.
3. Switch the session model to the fallback supervisor.
4. Tell the user in one line who ran out and who is supervising now.

The new supervisor reads `SKILL.md`, `roster.md`, and project instructions, then continues as orchestrator. Once the original limit resets, it can switch back between tasks. If no fallback supervisor is set or the harness cannot switch models mid-thread, stop, report the state, and ask the user to switch.

## 8. Finish

- Merge the pieces, resolve conflicts, and run the project's build and tests.
- Cancel any running workers you no longer need.
- Report in a few short lines: what each worker did, who was skipped and why, who ran out and who took over, and what is left.

## 9. Harness notes

T3 Code: call `orchestrator_capabilities` once per thread before the first `delegate_task`. Delegate with `delegate_task`, setting `target: {providerInstanceId, model, options}`, `mode: "async"`, and `isolation: "worktree"` or `"shared"`. Do not poll; follow each result's `next`, read state with `task_status`, and stop runs with `task_cancel`. Switch supervisors via `t3_thread_configure` with `modelSelection` (load the tool first if the harness defers it).

Zed: Zed runs agents through its agent panel and external agents over ACP (Agent Client Protocol). Use whatever subagent or delegation tool the Zed session exposes. If it cannot start agents on other providers, say so to the user and run only the workers it can reach.

Other harnesses: use the harness's own delegation tool, and never shell out to CLIs as a fallback unless the user asks.
