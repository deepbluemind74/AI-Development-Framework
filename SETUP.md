# Setup (Windows/VS Code first, platform-neutral project policy)
This package contains files only. It has not altered your PC, GitHub or any agent configuration.

## Existing or new project
1. Extract ZIP to a directory of your choice. Keep unmodified source copy as version reference.
2. Start a chat with prompts/START_NEW_PROJECT.md (or RESUME_PROJECT.md). Provide a copy of MASTER_INSTRUCTIONS.md when the project doesn't yet exist; approve read/discovery tool first. For full policy use, supply this package location and relevant policy files. Choose project path yourself and approve proposed structure before any creation.
3. After approval, create `<project>/.ai/` and copy MASTER_INSTRUCTIONS.md, policies/, languages/ and templates/ from package into it. No full recursive replacement of existing directory. If already present, compare and merge only after approval. Keep package version in core/status. Copy relevant adapter(s) from platforms/ to project root retaining filename AGENTS.md, CLAUDE.md, GEMINI.md; existing entrypoint? merge deliberately, do not overwrite. If nested project conventions exist, preserve them; don't load duplicate master files. This is a relative path contract, not an absolute machine-dependent reference.
4. Instantiate templates used by project in docs/ (approve structure first); fill project-specific data and permissions. Do not treat blank template as signed approval. Permission records can be private/untracked if sensitive, in a known approved path; do not put credentials in any file. Configure .gitignore for build/cache/secrets with project conventions.
5. Follow the applicable guide in setup/. Initialize local Git and private GitHub only after approval for those actions. Commit approved .ai files and adapters as pinned project governance if owner approves; don't commit machine-private entries.
6. Start a fresh session in project root, ask agent to report loaded ADF version, permission status and relevant module paths; verify it asks before unauthorized tool use. If no source or permission, it must stop and request it.
7. For upgrades, compare changes against baseline, obtain Marco's approval, version and changelog, update pinned rules and adapters; no automatic self-update.

## Optional global bootstrap
For supported CLI tools, merge a short global instruction (see setup guides): “Use ADF v1.0.0 when approved by Marco. Ask project path and tool/action/model permissions first; read the project .ai/MASTER_INSTRUCTIONS.md or ask me to provide it. Never assume an arbitrary global file is loaded.” This applies to every new project. Keep the actual detailed rules in project .ai; no need to duplicate all 114 clauses globally.
For a project not yet created, give the package or master manually; a global bootstrap alone cannot load files that don't exist. Do not install system tools or change permission settings from these instructions. Explicit approvals in policy do not alter host security enforcement.

## Official documentation
Verified references on 2026-12-31 via official documentation search; see each setup guide. Exact model names/effort support depend on current installed platform, account and plan; don't hardcode. No live CLI loading or subagent test was performed in making this package.
