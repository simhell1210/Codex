# Agent Capability Building Plan

Created: 2026-05-18
Owner: Eric + Codex
Status: Active

## Goal

Build Codex from a fresh agent setup into Eric's reliable primary work assistant, with durable memory, trustworthy tool use, repeatable workflows, and a measurable improvement loop.

## Working Principle

Every meaningful capability should become one of these artifacts:

- A verified workflow.
- A reusable template or checklist.
- A project or global instruction.
- A memory update.
- A short log with evidence.

Avoid treating important setup as a one-off conversation.

## Capability Layers

1. Context and memory
   - Maintain stable user/project memory.
   - Decide what belongs in global memory, project memory, or temporary notes.
   - Review memory regularly to remove stale assumptions.

2. Tool access
   - Connect tools one at a time.
   - Start with read-only tests.
   - Record what was verified and where the boundary is.

3. Local work loop
   - Let Codex inspect, edit, verify, and summarize local project work.
   - Keep edits small and reversible.
   - Use real workflow tests before marking capability complete.

4. External work loop
   - Add GitHub, Codex Cloud, Feishu, Get 笔记, flomo, browser, and other systems only with explicit boundaries.
   - Prefer non-destructive reads before writes.
   - Record account and permission assumptions without storing secrets.

5. Reusable project startup
   - Create a standard project intake process.
   - Use a reusable `AGENTS.md` template.
   - Keep checklists for config, permissions, memory, and verification.

6. Improvement loop
   - Review failures and friction.
   - Promote repeated patterns into skills, templates, or instructions.
   - Run monthly capability reviews.

## Near-Term Build Sequence

1. Complete Feishu MCP read-only verification.
2. Standardize Codex configuration and global instructions.
3. Validate this repo's `AGENTS.md` and reusable template.
4. Connect GitHub with read-only verification.
5. Run one local edit-review-commit workflow.
6. Run one Codex Cloud PR workflow.
7. Define the first monthly capability review format.

## Verification Standard

A capability is not complete until:

- A real tool call or workflow test has succeeded.
- The result is recorded in `TASKS.md`, `ROADMAP.md`, or `logs/`.
- Any stable lesson is promoted to memory when appropriate.

## Risks

- Over-connecting tools before permission boundaries are clear.
- Letting memory accumulate stale or overly broad claims.
- Treating successful setup as complete without workflow verification.
- Mixing secrets or credentials into project files.

## Current Status

The project workspace exists, core memory files exist, Get 笔记 and flomo MCP are connected, and the next critical path is finishing read-only external integrations before broader automation.
