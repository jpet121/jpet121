## AI-Assisted Solution Build Workflow

Use these three repositories in order to turn a request into a delivered solution:

1. **[Requirements-Tasker](https://github.com/jpet121/Requirements-Tasker)** turns a request into reviewed requirements and acceptance criteria. It hands off `REQUIREMENTS.md`, source traceability, and scoped decisions to Simplest Solution Tasker.

2. **[Simplest-Solution-Tasker](https://github.com/jpet121/Simplest-Solution-Tasker)** selects the simplest solution that meets those requirements. It hands off the reviewed `SOLUTION.md`, requirement mapping, and `BUILD_HANDOFF.md` to Human Workflow Tasker.

3. **[Human-Workflow-Tasker](https://github.com/jpet121/Human-Workflow-Tasker)** carries the selected solution through design, build, verification, human validation, and delivery. It includes built-in code and docs cleanup, protected tests, and a visual before-and-after dashboard. It hands the owner the built result, verification records, delivery instructions, and maintenance records.

## Codex Context and Skill Tools

Use these tools to manage Codex context, carry work between sessions, and maintain its skills and configuration:

1. **[Codex Token Mods](https://github.com/jpet121/Codex-Token-Mods)** adds nine tools to help Codex use less context and carry work between chats. It can shorten supported file and connector reads while keeping the full source intact. It saves handoffs so you can pick up where you left off. It also reports observed token and cache usage.

   It suggests a reasoning effort level, runs independent model workers when you ask, and keeps research within the limits you set. Research results include citations. It also creates smaller local image previews and maps preview coordinates back to the original image.

   Apply settings across all chats or adjust them for one chat. Ask for the full source whenever exact wording matters.

2. **[Codex Detox](https://github.com/jpet121/Codex-Detox)** checks Codex skills, project instructions, and MCP settings for duplicates, conflicting instructions, and setup problems. It compares instruction text, helper files, and assets. The HTML report shows what it found and exactly what each proposed cleanup would change.

   With your approval, it can archive eligible duplicate skills. It records each move so you can restore the skill later. It also checks for interrupted moves and whether the destination is already in use.

   Where the host supports it, you can review chats and schedules. You can also approve schedule pauses and resumes.

3. **[Clean-Code-Docs](https://github.com/jpet121/clean-code-docs)** provides one standalone `SKILL.md` for the cleanup already built into Human Workflow Tasker. Use it independently on Python, Rust, or mixed projects while preserving functionality, requirements, and original tests. It shows measured before-and-after visuals with code, tests, and docs separated.
