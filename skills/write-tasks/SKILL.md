---
name: write-tasks
description: Only run when the user explicitly invokes /write-tasks. Never trigger automatically. Brainstorms a feature, fix, or improvement with the user and writes TASKS.md, a step-by-step task list that /implement-tasks executes with fresh subagents.
disable-model-invocation: true
---

# Write Tasks

Brainstorm with the user until you both agree on what to build. Then write `TASKS.md` at the repository root. Each task in it is implemented later by a fresh agent that has never seen this conversation.

You do not modify code in this skill. You read, investigate, and discuss, then write `TASKS.md` and add it to git's local exclude file. Nothing else.

## Phase 1: Understand and investigate

1. Restate the user's idea in your own words. Their prompt may be loose, so confirm you understood the goal, not just the words.
2. Explore the code paths involved. Read the actual code rather than guessing from file names.
3. Check the user's assumptions against the code. When the code disagrees with what the user said, say so and cite `path:line`. Do not quietly build on a wrong assumption.
4. Ask the questions that would change the plan. Ask them a few at a time, not as a long questionnaire.

## Phase 2: Converge

- Propose an approach. Prefer the simplest design that fully solves the problem. Follow existing patterns in the codebase.
- Call out over-engineering, including your own. If the user proposes something heavier than needed, say so and explain why.
- When there are real alternatives, recommend one and explain the tradeoff briefly. Record rejected alternatives, because later agents will be tempted by them.
- Keep going back and forth until the user agrees. Before writing, ask: "Ready for me to write TASKS.md?"

## Phase 3: Write TASKS.md

Write `TASKS.md` at the repository root using the format below. If `TASKS.md` already exists, ask before overwriting it.

Rules for tasks:

- **One task = one commit.** It should be reviewable on its own.
- **Ordered.** Each task builds only on tasks above it.
- **The repo stays working after every task.** Tests, build, and types pass at every commit.
- **Self-contained.** A fresh agent with only `TASKS.md` and the repo must be able to do the task. Name the files, functions, and patterns to follow. Never write "as discussed".
- **Verifiable.** Every task has a "Done when" with a concrete check, ideally a command that passes.
- **Right-sized.** Split a task that touches many unrelated areas. Merge tasks too small to be worth a commit.

Format:

```markdown
# <Feature title>

## Context

**Goal:** <what and why, 2-4 sentences>

**Decisions:**
- <decision made during brainstorming, and why>

**Rejected alternatives:**
- <alternative> - <why not>

**Constraints:** <conventions, compatibility, performance, anything to respect>

**Out of scope:** <what not to touch>

## Tasks

### Task 1: <short title>

- [ ] Done

**What:** <the change, specific enough to implement without this conversation>

**Where:** `<path>`, `<path>`

**Done when:** <command that passes, or concrete observable check>

### Task 2: <short title>

...

## Log

<!-- /implement-tasks records commits, answered questions, and notes for later tasks here. -->
```

## Phase 4: Hand off

1. Keep `TASKS.md` out of commits. Find the exclude file with `git rev-parse --git-path info/exclude` and append `TASKS.md` to it if it is not already listed. Do not edit `.gitignore`.
2. Tell the user the next steps:
   - Create a branch for this work.
   - Start a fresh agent session.
   - Run `/implement-tasks`.

Do not start implementing, even if the user seems ready. Implementation happens in a fresh session.
