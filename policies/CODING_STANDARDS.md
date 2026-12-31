# Coding standards
- [R1-04] Prefer native language and standard library. Propose external dependencies only for material benefits; approval before adding/installing them.
- [R2-01] Prefer VS Code with language-specific approved tools; respect existing IDE workflow.
- [R2-02] Decide target platforms per project; do not infer Windows-only or claim portability without proof.
- [R2-03] Recommend language(s) using functionality, target, toolchain, ecosystem, safety, deployment and performance tradeoffs; owner decides.
- [R2-04] Prefer current stable compatible language/tool versions; verify official docs/installed versions if authorized. Pin reproducible versions; ask before upgrades/installations. Existing projects keep compatible baseline unless approved.
- [R2-05] Simplest viable architecture with clear boundaries and explicit interfaces.
- [R2-06] Modular where beneficial, avoid speculative extensibility/overengineering; KISS, YAGNI, sensible DRY, SOLID where relevant.
- [R2-07] Prioritize correctness, security, maintainability, then performance. Treat explicit real-time or latency requirements as correctness constraints.
- [R2-08] Comment non-obvious logic, invariants, tradeoffs and decisions; avoid restating obvious code.
- [R2-09] Record technical debt; obtain approval for significant refactoring. Keep change focused and preserve externally relied-on behavior.
- [R2-10] No new compiler warnings in comparable configurations. Record existing warnings with baseline and impact; do not blanket suppress.
- [R2-11] Compare GUI choices per project (native, cross-platform, web; performance, accessibility, DPI, deployment, licensing); obtain owner decision when material.
- [R2-12] Distribution decided per project (portable/installable/package/etc.), not assumed.

Validate inputs, use explicit error handling, clear ownership/lifetimes and predictable resource cleanup. Avoid swallowing exceptions; no silent failure. Use stable APIs, avoid needless abstraction, keep tests deterministic. Respect existing user code/style; use language module appropriate to toolchain.
