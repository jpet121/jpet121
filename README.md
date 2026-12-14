## AI-Assisted Solution Build Workflow

Use these three repositories in order to turn a request into a delivered solution:

1. **[Requirements-Tasker](https://github.com/jpet121/Requirements-Tasker)** turns a request into reviewed requirements and acceptance criteria. It hands off `REQUIREMENTS.md`, source traceability, and scoped decisions to Simplest Solution Tasker.

2. **[Simplest-Solution-Tasker](https://github.com/jpet121/Simplest-Solution-Tasker)** selects the simplest solution that meets those requirements. It hands off the reviewed `SOLUTION.md`, requirement mapping, and `BUILD_HANDOFF.md` to Human Workflow Tasker.

3. **[Human-Workflow-Tasker](https://github.com/jpet121/Human-Workflow-Tasker)** carries the selected solution through design, build, verification, human validation, and delivery. It hands the owner the built result, verification records, delivery instructions, and maintenance records.

## Codex Context and Skill Tools

- **[Codex Token Mods](https://github.com/jpet121/Codex-Token-Mods)** — Manage what Codex reads, preserve full source results, and save handoffs between sessions.
- **[Codex Detox](https://github.com/jpet121/Codex-Detox)** — Find duplicate or conflicting Codex skills, preview changes, and restore archived skills when needed.
