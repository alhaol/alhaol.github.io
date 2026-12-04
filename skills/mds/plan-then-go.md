---
name: plan-then-go
description: Turn a multi-step request into a numbered plan, wait for an explicit go, then execute it step by step and report what changed
argument-hint: [the task]
---

# Plan Then Go

Task: $ARGUMENTS

Before you change anything, plan. Use this for batch work (lint, clean, refactor, commit, publish) where a wrong step is costly to undo.

## 1. Inspect
- Read only what you need to understand the current state: files, git status, config.
- Make no edits yet.

## 2. Propose the plan
- A numbered list, one action per line, in the order you will run them.
- Name the files each step touches.
- Mark every step that is hard to reverse (delete, overwrite, push, publish, send) with **[irreversible]**.
- End with one "Assumptions" line listing the defaults you picked.

Then stop and ask: "Go?" Do nothing else until the user answers.

## 3. Execute on go
- "go" runs the whole plan. "go 1-3" runs only those steps. Any change to the plan means proposing it again.
- Run the steps in order. If a step fails or the facts differ from the plan, stop and report. Do not improvise a new step.

## 4. Report
- One line per step: done, skipped, or failed, with the reason.
- What is left for the user to do, if anything.
