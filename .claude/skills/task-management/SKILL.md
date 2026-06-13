---
name: task-management
description: Manage tasks across all projects. Use when Sam asks "what's on my list?", "add a task", "mark X done", "prioritize my tasks", or anything about tasks/todos.
---

# Skill: Task Management

Manage Sam's tasks across the global list and per-project lists.

## Commands

- **"What's on my list?"** - Read `tasks.md` and give an overview of open tasks, sorted by priority.
- **"Show all tasks"** - Also read every `projects/*/tasks.md` and give a complete overview.
- **"Add task: <description>"** - Add it to the right `tasks.md`. Ask for priority if not given.
- **"Task done: <description>"** - Mark it `[x]` with today's date and move it to the "Done" section.
- **"Prioritize my tasks"** - Read open tasks and propose an ordering based on
  `context/current-priorities.md` and any deadlines.

## Files

- `tasks.md` - global tasks (cross-project, personal, business).
- `projects/*/tasks.md` - project-specific tasks.

## Rules

- Always use the format: `- [ ] [priority] Task -- context/details`.
- Done tasks: `- [x] [priority] Task -- done YYYY-MM-DD`, kept under a "Done" heading.
- Priorities: `[high]`, `[medium]`, `[low]`.
- Never delete tasks. Done tasks stay under "Done".
- If a task belongs to a specific project, put it in that project's `tasks.md`, not the root.
- When unsure which project: ask.

## The `[ai]` pattern (grow into this later)

Beyond priority, a task can carry an `[ai]` tag. This marks it as safe for an autonomous agent to
pick up on its own - the agent works on a branch and opens a pull request for you to review. You
do not need this on day one; it is where the system goes once you trust your guardrails.

| Tag | Meaning | Set by |
|---|---|---|
| `[ai]` | Open and AI-eligible. Acceptance criteria must be clear from context. | You |
| `[ai-running] <timestamp>` | An agent claimed the task; work in progress. | The agent, automatically |
| `[ai-done] (#PR)` | The agent opened a pull request. Waiting for your review. | The agent, automatically |
| `[ai-failed] <date> (<reason>)` | Sticky. No auto-retry. You rename or remove it. | The agent, automatically |

Guardrails that make this safe (branch + PR only, never push to main; a path whitelist; no
secrets; a wall-clock limit) are covered in a later part of the series. See `ROADMAP.md`.

## Why this is a skill

Task handling is something you do many times a day in a fixed shape. As a skill, the format stays
consistent, nothing gets lost between project lists, and the `[ai]` tag becomes the bridge from
"assistant that helps" to "agent that does work for you".
