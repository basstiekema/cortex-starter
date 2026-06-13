---
name: notes
description: Capture a quick note to the notes/ folder. Use when Sam says "note that...", "/note", "jot this down", or wants to save a thought, idea, or reminder without interrupting flow.
---

# Skill: Notes

Capture quick notes fast, so a thought never gets lost mid-task.

## When to use

- Sam types `/note <text>` or says "note that ...", "jot this down", "save this".
- Something worth keeping comes up mid-conversation (an idea, a gotcha, a follow-up).

## What to do

1. Take the note text. If none was given, ask for one line.
2. Write it to `notes/YYYY-MM-DD-<short-slug>.md` using today's date.
3. Use this template:

   ```markdown
   ---
   date: YYYY-MM-DD
   tags: [<optional>]
   ---

   # <short title>

   <the note>
   ```

4. Confirm in one line where it was saved. Do not summarize the whole conversation.

## Rules

- One note per file. Keep the slug short and descriptive.
- Never overwrite an existing note - if the slug collides, add a `-2` suffix.
- If the note clearly belongs to a project, mention that and offer to file it under
  `projects/<name>/notes/` instead.

## Why this is a skill

Capturing a note is a tiny, repeated action. Turning it into a skill means it happens the same
way every time and costs you zero thought. That is the whole point of skills: a recurring task
becomes a single, reliable command.
