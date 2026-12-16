## AI-Assisted Solution Build Workflow

Use these three repositories in order to turn a request into a delivered solution:

1. **[Requirements-Tasker](https://github.com/jpet121/Requirements-Tasker)** turns a request into reviewed requirements and acceptance criteria. It hands off `REQUIREMENTS.md`, source traceability, and scoped decisions to Simplest Solution Tasker.

2. **[Simplest-Solution-Tasker](https://github.com/jpet121/Simplest-Solution-Tasker)** selects the simplest solution that meets those requirements. It hands off the reviewed `SOLUTION.md`, requirement mapping, and `BUILD_HANDOFF.md` to Human Workflow Tasker.

3. **[Human-Workflow-Tasker](https://github.com/jpet121/Human-Workflow-Tasker)** carries the selected solution through design, build, verification, human validation, and delivery. It includes built-in code and docs cleanup, protected tests, and a visual before-and-after dashboard. It hands the owner the built result, verification records, delivery instructions, and maintenance records.

## Codex Context and Skill Tools

Use these tools to manage Codex context, carry work between sessions, and maintain its skills and configuration:

1. **[Codex Token Mods](https://github.com/jpet121/Codex-Token-Mods)** provides nine context helpers for Codex on Windows. Shorten eligible file and connector reads while retaining saved originals with integrity checks. Recover full text or exact byte ranges when wording matters.

   Prepare handoffs from captured chats, tool history, and workspace evidence. Inspect observed input, cached-input, and output counts without treating estimates as billed savings.

   Request bounded research and independent model workers through your signed-in Codex account. Keep citations, source gaps, normal approvals, and manual model/effort choices visible. Create smaller local image previews and map their coordinates back to originals.

   Install the verified rebuild through the [Windows guide](https://github.com/jpet121/Codex-Token-Mods/blob/main/START_HERE.md). Keep prior installed versions, use guarded recovery, and pause or restore chat/global settings.

2. **[Codex Detox](https://github.com/jpet121/Codex-Detox)** guides Codex through an audit of a project's setup. Review instructions and memory, skills, chats and interface clutter, MCP connections, and scheduled work. Review findings in chat or a private HTML report, then preview an exact plan before approving changes.

   It compares complete skill bundles, including instructions, helpers, and assets, and checks for duplicates, conflicts, and broken guidance links.

   With your approval, it can repair project guidance, archive eligible duplicate skills, and coordinate supported chat or schedule changes. It records progress for verification and recovery, handles interrupted operations, and preserves later edits. Account actions require supported host tools and fresh state checks; unavailable actions stay pending. Missing history stays unknown.

3. **[Clean-Code-Docs](https://github.com/jpet121/clean-code-docs)** provides one standalone `SKILL.md` for the cleanup already built into Human Workflow Tasker. Use it independently on Python, Rust, or mixed projects while preserving functionality, requirements, and original tests. It shows measured before-and-after visuals with code, tests, and docs separated.
