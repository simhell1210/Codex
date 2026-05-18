# AGENTS.md - codex 能力建设

## Project Mission

Help Eric build Codex into a reliable primary agent for complex work.

This project is about capability infrastructure, not one-off answers. Prefer durable artifacts: plans, templates, checklists, memory updates, and verified workflows.

## Operating Style

- Use Chinese when communicating with Eric unless a file or command convention is better in English.
- Be concise, direct, and judgment-oriented.
- Do not over-explain tool internals unless Eric asks.
- For complex tasks, create or update a plan file.
- For risky work, state the risk and use small reversible steps.
- Do not store secrets in any file.

## Key Files

- `README.md`: project entry point.
- `ROADMAP.md`: long-term phases and milestones.
- `TASKS.md`: active project task board.
- `templates/project-AGENTS-template.md`: reusable AGENTS template for future repos.
- `checklists/codex-config-checklist.md`: configuration and setup checklist.

## Verification

Before marking a capability complete:

- Confirm it works through an actual tool call or workflow test.
- Prefer read-only tests first for external systems.
- Record the result in `TASKS.md`, `ROADMAP.md`, or a log file if it changes project state.

## Safety Rules

- Never write real API keys, tokens, secrets, account passwords, or OAuth credentials into this repo.
- Do not modify external systems destructively without Eric's explicit approval.
- Do not change email state unless Eric explicitly asks and the relevant account rules allow it.
- For GitHub, cloud, Feishu, Get 笔记, and flomo, start with non-destructive reads.

## Memory Relationship

This project is the active workspace. The broader Codex memory system lives at:

- `/Users/ericxin/Documents/Codex/CODEX_USER.md`
- `/Users/ericxin/Documents/Codex/CODEX_MEMORY.md`
- `/Users/ericxin/Documents/Codex/codex-memory/`

When durable conclusions are learned here, update the appropriate memory file.
