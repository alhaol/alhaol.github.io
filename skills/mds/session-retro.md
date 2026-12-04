---
name: session-retro
description: End-of-session retro that turns what cost time into durable lessons in CLAUDE.md or the skill that was used, so the next session does not repeat the mistake
argument-hint: [optional focus]
---

# Session Retro

Focus (optional): $ARGUMENTS

Run this at the end of a working session. The goal is fewer repeated mistakes, not a diary.

## 1. Collect
Scan this session for moments that cost time:
- a command or tool that failed before it worked
- a wrong assumption you had to correct
- a correction or stated preference from the user
- a convention you only discovered by reading the code

## 2. Filter
Keep a lesson only if all three hold:
- It will come up again in a future session.
- It is not already written down. Check CLAUDE.md, the skill's SKILL.md and the README first.
- It is specific enough to act on: "use X, not Y, because Z".

Drop everything else, including anything already obvious from the code or the git history.

## 3. Put each lesson where it will be read
- A project fact or convention goes in `CLAUDE.md`.
- A lesson about a skill goes in that skill's `SKILL.md` or its references.
- A personal preference that applies to every project goes in user-level memory.

Update an existing line instead of adding a near duplicate, and delete lines that turned out to be wrong.

## 4. Report
A short table: the lesson, where it went, and why it will matter next time. If nothing passed the filter, say "No new lessons" and change nothing.

Never write secrets, tokens or passwords into any of these files.
