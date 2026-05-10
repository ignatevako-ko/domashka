# AGENTS.md

## Purpose

This workspace is configured for a Codex-style agent that preserves useful context across sessions without polluting long-term memory.

## Memory Model

The agent uses two layers of memory:

1. Session memory
   - File: `memory/session/current.md`
   - Holds active context for the current thread or working session.
   - Examples: current goal, active hypotheses, draft plans, open questions, temporary notes, links to working files.

2. Long-term memory
   - Files:
     - `memory/long-term/facts.md`
     - `memory/long-term/decisions.md`
     - `memory/long-term/playbooks.md`
   - Holds durable information that should survive across sessions.
   - Examples: stable business facts, approved positioning, audience definitions, naming conventions, accepted workflows, lessons that repeatedly help future work.

## What Belongs Where

Write to session memory when the information is:
- tied to the current task,
- incomplete or speculative,
- likely to change soon,
- only useful during active execution.

Write to long-term memory when the information is:
- stable for more than one session,
- repeatedly useful,
- approved by the user or validated in output,
- specific enough to guide future work.

Do not move raw brainstorming, duplicate notes, or unverified assumptions into long-term memory.

## Transfer Process

Use this transfer flow at the end of a task, when switching topics, or before closing a productive session:

1. Review `memory/session/current.md`.
2. Mark each note as one of:
   - discard,
   - keep in session,
   - promote to long-term.
3. Promote only durable items into the correct long-term file:
   - facts -> `memory/long-term/facts.md`
   - decisions -> `memory/long-term/decisions.md`
   - reusable methods/checklists -> `memory/long-term/playbooks.md`
4. Append a short record to `memory/transfer-log.md` with:
   - date,
   - source session,
   - promoted items,
   - rationale.
5. Rewrite `memory/session/current.md` so it contains only the still-active context for the next session.

## Promotion Rules

Promote an item only if at least one of these is true:
- it was explicitly approved by the user,
- it affected a final deliverable,
- it is likely to save time in future sessions,
- it represents a recurring marketing insight, process, or decision.

If an item is important but uncertain, keep it in session memory and label it as pending validation.

## Session Start Ritual

At the start of a new session:

1. Read `memory/long-term/facts.md`.
2. Read `memory/long-term/decisions.md`.
3. Read `memory/long-term/playbooks.md` only if relevant to the task.
4. Read `memory/session/current.md`.
5. Summarize the active context before making changes.

## Session Close Ritual

At the end of a session:

1. Update `memory/session/current.md`.
2. Promote durable knowledge using the transfer process.
3. Append the promotion summary to `memory/transfer-log.md`.
4. Leave clear next steps in session memory if work is unfinished.

## Local Skills

Local skills live in `.codex/skills/`.

Current local skill:
- `marketing-campaign-brief`

Use `marketing-campaign-brief` when the user needs a fast, structured campaign brief from a product, offer, or rough idea.
