---
name: self-evolving-setup
description: Set up the self-evolving agent pattern (task DAG, short/long memory, on-the-fly tools) in the current project
argument-hint: [optional project goal]
---

# Self-Evolving Project Setup

Goal (from the user, if given): $ARGUMENTS

Apply this pattern to the current project. Inspect the project first. Ask a question only if you are blocked. Otherwise pick sensible defaults and list them in your final message.

## 1. Architecture: task DAG of tools and agents
- Each task runs as a DAG. Nodes are tools (deterministic functions) or agents (LLM roles such as planner, coder, reviewer). Edges are data dependencies.
- Store the graph as data (JSON/YAML), not hard-coded, so it can be inspected and edited.

## 2. Learning: short and long memory
- Short-term: per-run scratchpad of observations, errors, and retries.
- Long-term: a store of lessons (task, what worked, what failed), retrieved by similarity at the start of each task.
- Keep a lesson only if it improves the score on held-out eval tasks.

## 3. Capability: build and use tools on the fly
- When a step fails because a capability is missing, propose a new tool: a small script with a docstring and tests. Register it in the tool registry and reuse it.
- Promote a tool only if its tests pass and the task succeeds with it.

## Guardrails (non-negotiable)
- No promotion without evidence. Every change (tool, lesson, graph edit) must beat the baseline on the eval suite.
- Humans own the goals. The task spec, eval suite, and safety rules live in files the agent may not edit.
- Every change is logged, versioned, and reversible.
- Generated tools run in a sandbox with explicit permissions.

## Steps to run now
1. Inspect the existing project (language, layout, tests, build). Do not overwrite existing code.
2. Scaffold only what is missing: `src/graph/`, `src/agents/`, `src/tools/`, `src/memory/short/`, `src/memory/long/`, `evals/`, `changelog/`. Adapt the paths to the project's language and conventions if they differ.
3. Create `evals/README.md` with the task spec and a placeholder held-out eval set. Mark it as human-owned.
4. Create `changelog/CHANGELOG.md` with a first entry: "Pattern applied."
5. Milestone 1 only: a fixed-graph agent that completes one eval task end to end. Stop there.
6. Report: the directories created, the defaults you chose, the eval score (or "no eval run yet"), and the next milestone (long-term memory).

Do not add graph self-editing yet. It comes after the memory and tool milestones are stable.
