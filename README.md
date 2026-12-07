# Skills

A personal collection of skills for AI coding agents. They work with Claude Code, Antigravity CLI, Pi, Codex, Cursor, and other agents that support skills.

| Skill | What it does |
|---|---|
| `write-tasks` | Brainstorm a feature or fix with the agent, without code changes, and write `TASKS.md`: a step-by-step task list. |
| `implement-tasks` | Orchestrate `TASKS.md`. Each task goes to a fresh subagent that implements and commits it. The orchestrator answers the workers' questions, verifies each commit, and reports at the end. |

Both skills run only when you invoke them. They never trigger on their own.

## Install

```bash
npx skills add xuanhieu2611/skills -g
```

To install a single skill:

```bash
npx skills add xuanhieu2611/skills -g --skill write-tasks --skill implement-tasks
```

The CLI asks which agents to install into. Drop `-g` to install into the current project only. To update later, run `npx skills update`.

## Workflow

1. **Plan.** In an agent session, run `/write-tasks <your idea>`. Talk it through until you agree on the approach. The agent then writes `TASKS.md` at the repository root and adds it to `.git/info/exclude`, so it is never committed.
2. **Branch.** Create a branch for the work.
3. **Implement.** In a fresh session, run `/implement-tasks`, then walk away.
4. **Review.** When it finishes, you get one commit per task, plus a report. The report lists the questions the orchestrator answered for you and anything worth a closer look.

### How `/implement-tasks` works

The session you run it in becomes the orchestrator. It never writes code. For each unchecked task, it does the following:

1. It spawns a fresh built-in subagent with the instructions in [`worker.md`](skills/implement-tasks/worker.md), plus "Your task: Task N". A fresh subagent has a clean context, like a new session.
2. The worker implements the task, runs its checks, commits, and reports `DONE`, `QUESTION`, or `BLOCKED`.
3. It handles questions in one of two ways:
   - **Answers itself** when the answer comes from `TASKS.md` or from the codebase. For codebase questions it uses a read-only explore subagent.
   - **Asks you and waits** when the question needs a product decision, changes scope, or involves something destructive.
4. It checks that a new commit exists, that `TASKS.md` was not committed, and that the working tree is clean. Then it runs the task's "Done when" check.
5. It ticks the task in `TASKS.md` and logs the commit, any answers it gave on your behalf, and notes for later tasks.

## Agent support

| Agent | Subagents | User-invoked only |
|---|---|---|
| Claude Code | `Agent` tool, continued with `SendMessage` | Enforced by `disable-model-invocation` |
| Antigravity CLI | `invoke_subagent`, continued with `send_message` | Described in the skill description only. Antigravity has no equivalent setting. |
| Pi | No built-in subagents. `/implement-tasks` stops and says so. | Enforced by `disable-model-invocation` |
| Others | Any built-in subagent tool with a fresh context | Depends on the agent. The skill description also says not to auto-trigger. |

`/write-tasks` works in any agent that supports skills.

For unattended runs, start the orchestrator session with permissions that will not stop to prompt you. For example, use Antigravity's `auto` mode, or an allowlist or bypass mode in Claude Code. Ideally, also run it in a git worktree.
