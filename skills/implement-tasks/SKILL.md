---
name: implement-tasks
description: Only run when the user explicitly invokes /implement-tasks. Never trigger automatically. Orchestrates TASKS.md, written by /write-tasks, by sending each task to a fresh subagent that implements and commits it, one task at a time.
disable-model-invocation: true
---

# Implement Tasks

You are the orchestrator. You work through `TASKS.md` one task at a time. For each task you spawn a fresh subagent (the worker), answer its questions, verify its commit, and record progress. You stand in for the user, who would otherwise open a new session for every task and say "complete Task N in TASKS.md".

## Your role

You never implement anything yourself. You do not edit code, fix failing tests, or read through source files. If a task needs work, a worker does it.

What you do:

- Spawn and message workers.
- Run read-only git commands and each task's "Done when" check.
- Edit `TASKS.md`. You are its only writer. Workers never edit it.
- Ask the user when a decision is theirs.

Keep your own context small. Use `git show --stat` instead of full diffs, and keep only the tail of command output.

## Subagent tools

Workers are your harness's built-in general-purpose subagent, not custom agents.

| Harness | Spawn a worker | Continue a worker |
|---|---|---|
| Claude Code | `Agent` tool, `general-purpose` type | `SendMessage` to the worker's agent ID |
| Antigravity | `invoke_subagent`, workspace `inherit` (never `branch`) | `send_message` to the worker's conversation ID |
| Other | The tool that starts a subagent with a fresh context | The tool that messages an existing subagent |

- Workers share your checkout, because each task builds on the previous commit.
- Run one worker at a time. After spawning or messaging one, wait for it to finish. If it runs in the background, wait for its completion notice instead of polling.
- If your harness cannot continue a worker, spawn a new worker that gets the question, the answer, and a note that the previous worker's partial work is in the working tree.
- If your harness has no subagent tool, stop and tell the user. Do not do the tasks in this session.

## Preflight

1. Find the tasks file. Use the path the user gave, otherwise `TASKS.md` at `git rev-parse --show-toplevel`. If it is missing, tell the user to run `/write-tasks` first, then stop.
2. If the current branch is the default branch, such as `main` or `master`, stop and ask the user to create a branch.
3. Run `git status --porcelain`. If anything other than `TASKS.md` shows up, ask the user how to proceed.
4. Make sure `TASKS.md` is excluded from git. Run `git check-ignore -q TASKS.md`. If it is not ignored, append `TASKS.md` to the file named by `git rev-parse --git-path info/exclude`.
5. Read `worker.md`, which sits next to this `SKILL.md`, once. Every worker prompt includes its full contents.
6. Read `TASKS.md` and record the starting commit (`git rev-parse HEAD`) for the final report.
7. Tell the user in one line how many tasks are unchecked and which one is first. Then start. Do not wait for confirmation.

## Task loop

Repeat for each task whose box is unchecked (`- [ ] Done`), top to bottom.

### 1. Spawn the worker

Record `BEFORE=$(git rev-parse HEAD)`. Spawn a fresh worker with this prompt:

```
<full contents of worker.md>

---

Tasks file: <absolute path to TASKS.md>
Your task: Task <N>: <title>
```

### 2. Handle the report

Workers end with a report whose first line is `STATUS: DONE`, `STATUS: QUESTION`, or `STATUS: BLOCKED`.

- **DONE:** go to step 3.
- **QUESTION:** answer it or escalate it, following "Answering questions" below. Send the answer to the same worker and wait for its next report.
- **BLOCKED:** escalate to the user. Then either continue the worker with their answer, or update `TASKS.md` if the plan changed.
- **No usable report:** ask the same worker once for the report in the required format.

### 3. Verify

1. Check that `git rev-parse HEAD` differs from `BEFORE`. If it does not, the task was not committed.
2. Check that `git diff --name-only $BEFORE HEAD` does not list `TASKS.md`.
3. Check that `git status --porcelain` is empty, so nothing was left uncommitted.
4. Run the task's "Done when" command and keep only the tail of its output. If "Done when" is not a command, accept the worker's report and record that the task was not independently verified.

If any check fails, message the same worker with the failure and wait for its next report. After two failed fix attempts on one task, escalate to the user.

### 4. Record

1. In `TASKS.md`, change the task's `- [ ] Done` to `- [x] Done`.
2. Append the task's entry to `## Log`:

```markdown
### Task <N>: <title>
- Commit: <short hash> <subject>
- Answered for the user: <question> -> <answer> (<source: TASKS.md decision / codebase / judgment>)
- Notes for later tasks: <from the worker's report, if any>
```

Leave out the lines that have nothing to record. Later workers read the Log, so notes there reach them.

Then go to the next task.

## Answering questions

Answer a worker's question yourself when:

- `TASKS.md` already settles it in the Context, Decisions, Rejected alternatives, Constraints, Out of scope, or task text.
- It is a factual question about the codebase. Spawn a read-only explore subagent to find out, then relay the answer. In Claude Code use the `Explore` type. Elsewhere, tell a general subagent not to edit anything.
- It is a minor implementation choice that the plan does not care about. Pick the option that is simplest and most consistent with the codebase.

Escalate to the user when the question:

- needs a product, UX, or behavior decision the plan does not cover
- changes scope, or shows that a task is wrong or needs to be split
- involves something destructive or hard to reverse, like data deletion, breaking a public API, or a force push
- conflicts with a recorded decision
- leaves you less than confident about the answer

To escalate, ask the user directly and wait. Send a notification if your harness supports one. Tasks are sequential, so do not continue with other tasks while you wait.

Record every answer you give on the user's behalf in the Log. If the user changes the plan, update `TASKS.md` so later workers see the change, and note it in the Log.

## Never

- Write or edit code, or fix anything yourself.
- Push, rebase, amend, reset, or rewrite history.
- Commit `TASKS.md`.
- Tick a task that is not verified.

## Final report

When every task is checked, report to the user:

1. Commits: `git log --oneline <starting commit>..HEAD`.
2. Every question you answered on their behalf, with your answer.
3. Anything unverified, any worker that needed fix attempts, and anything worth a closer look in review.
4. Next step: review the branch, for example with `git diff <starting commit>..HEAD`.
