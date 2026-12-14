## AI-Assisted Solution Build Workflow

Use these three repositories in order to turn a request into a delivered solution:

1. **[Requirements-Tasker](https://github.com/jpet121/Requirements-Tasker)** turns a request into reviewed requirements and acceptance criteria. It hands off `REQUIREMENTS.md`, source traceability, and scoped decisions to Simplest Solution Tasker.

2. **[Simplest-Solution-Tasker](https://github.com/jpet121/Simplest-Solution-Tasker)** selects the simplest solution that meets those requirements. It hands off the reviewed `SOLUTION.md`, requirement mapping, and `BUILD_HANDOFF.md` to Human Workflow Tasker.

3. **[Human-Workflow-Tasker](https://github.com/jpet121/Human-Workflow-Tasker)** carries the selected solution through design, build, verification, human validation, and delivery. It hands the owner the built result, verification records, delivery instructions, and maintenance records.

## Codex Context and Skill Tools

Use these tools to manage Codex context, carry work between sessions, and maintain its skills and configuration:

1. **[Codex Token Mods](https://github.com/jpet121/Codex-Token-Mods)** brings nine context and session helpers into Codex. It shortens eligible file and connector reads while preserving full originals, saves session handoffs, and reports observed token and cache usage. It also suggests effort, runs requested independent model workers, supports bounded research with citations, and creates smaller local image previews with coordinate mapping. Settings can apply globally or per chat; full-source requests remain available whenever exact wording matters.

2. **[Codex Detox](https://github.com/jpet121/Codex-Detox)** audits Codex skills, project instructions, and MCP configuration for duplicates, conflicting instructions, and setup problems. It compares instruction text, helper files, and assets, then provides an HTML report and exact cleanup previews. After approval, it can archive eligible duplicate skills and restore them through recorded receipts, with recovery checks for interrupted moves and occupied destinations. Where supported by the host, it also helps review chats and schedules and manage approved schedule pauses and resumes.
