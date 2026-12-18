## AI-Assisted Solution Build Workflow

Follow these six steps to turn a request into a tested, delivered solution. Each tool also works independently.

1. **[Requirements-Tasker](https://github.com/jpet121/Requirements-Tasker)** turns a request into reviewed requirements and acceptance criteria. It hands off `REQUIREMENTS.md`, source traceability, and scoped decisions to Simplest Solution Tasker.

2. **[Simplest-Solution-Tasker](https://github.com/jpet121/Simplest-Solution-Tasker)** selects the simplest solution that meets those requirements. It hands off the reviewed `SOLUTION.md`, requirement mapping, and `BUILD_HANDOFF.md` to Human Workflow Tasker.

3. **[Human-Workflow-Tasker](https://github.com/jpet121/Human-Workflow-Tasker)** turns the selected solution into a working build. It checks the design against the requirements, plans the work, and runs the original tests before cleanup.

4. **[Build-Quality-and-Cleanup](https://github.com/jpet121/Build-Quality-and-Cleanup)** audits a passing Python, Rust, or mixed build before final verification. It tracks findings, protects original tests, and measures code and documentation changes against the baseline.

5. **[100X Quality & Speed](https://github.com/jpet121/100x-quality-speed)** measures performance and quality against a baseline. It tests alternatives, saves verified improvements, and keeps working on promising areas when others reach diminishing returns.

6. **[Clean-Code-Docs](https://github.com/jpet121/clean-code-docs)** simplifies Python and Rust code and documentation. It compares the results with the working build and checks that behavior, tests, and performance gains hold up.

   Return the build, measurements, and cleanup evidence to **Human Workflow Tasker** for final verification, human validation, delivery, and maintenance instructions.

## Codex Context and Skill Tools

Use these tools to manage Codex context, carry work between sessions, and maintain its skills and configuration:

1. **[Codex Token Mods](https://github.com/jpet121/Codex-Token-Mods) — v1.2.0 for Windows and Linux.** Use nine helpers to manage Codex context, recover original sources, and carry work between chats.

   **Install v1.2.0:** [Windows ZIP](https://github.com/jpet121/Codex-Token-Mods/releases/download/v1.2.0/Codex-Token-Mods-1.2.0-Windows.zip) · [Linux tarball](https://github.com/jpet121/Codex-Token-Mods/releases/download/v1.2.0/Codex-Token-Mods-1.2.0-Linux.tar.gz) · [Platform guide](https://github.com/jpet121/Codex-Token-Mods/blob/main/START_HERE.md).

   Shorten supported file and connector reads while retaining saved originals with integrity checks. Recover full text or exact byte ranges when wording matters. Prepare handoffs from captured chats, tool history, and workspace evidence.

   Inspect observed input, cached-input, and output counts. Request bounded research and independent workers through your signed-in Codex account. Keep normal approvals, sandbox protections, and manual model/effort choices. Create local image previews and map coordinates back to originals.

   Both installers passed all 70 preserved tests on their platforms. Fresh public downloads also passed native Codex installation checks. [Read the published verification](https://github.com/jpet121/Codex-Token-Mods/blob/main/VERIFICATION.md#published-v120-results).

2. **[Codex Detox](https://github.com/jpet121/Codex-Detox)** guides Codex through an audit of a project's setup. Review instructions and memory, skills, chats and interface clutter, MCP connections, and scheduled work. Review findings in chat or a private HTML report, then preview an exact plan before approving changes.

   It compares complete skill bundles, including instructions, helpers, and assets, and checks for duplicates, conflicts, and broken guidance links.

   With your approval, it can repair project guidance, archive eligible duplicate skills, and coordinate supported chat or schedule changes. It records progress for verification and recovery, handles interrupted operations, and preserves later edits. Account actions require supported host tools and fresh state checks; unavailable actions stay pending. Missing history stays unknown.

3. **[Clean-Code-Docs](https://github.com/jpet121/clean-code-docs)** provides one standalone `SKILL.md` for the cleanup already built into Human Workflow Tasker. Use it independently on Python, Rust, or mixed projects while preserving functionality, requirements, and original tests. It shows measured before-and-after visuals with code, tests, and docs separated.
