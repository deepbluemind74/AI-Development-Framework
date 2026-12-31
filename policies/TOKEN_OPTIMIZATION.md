# Context and token management
- [R3-09] Send limited relevant requirements, file excerpts, interfaces, constraints and evidence to subagents; omit unrelated context and secrets.
- [R3-10] Inspect tree, targeted search (symbols/paths), relevant sections, diff and tests first. Expand only when needed; never repeatedly ingest entire repository by habit.
- [R3-11] Maintain concise current status and handover; summarize verified facts, not long reasoning. Resume with status, approved requirements, diffs and necessary modules.
- [R3-12] Monitor real available usage/budget; explicitly label estimates and unknowns. Notify when consumption high relative to scope or budget, ask before exceeding agreed cost limits. Never fabricate token counts.
- [R3-13] After failure identify cause, change strategy, use bounded attempts; record what changed and observed evidence.
- [R3-14] Stop at lack of new evidence, exhausted budget or needed decision. Default checkpoint after two materially different unsuccessful strategies, not endless retries; explain and ask.
Prefer deterministic compiler/tests/search or static analysis over repeated speculative text. Batch compatible read operations; targeted patch over rewriting, cache unchanged verified results only where valid. Do not sacrifice required tests or independent review for tokens. No duplicated policy imports or redundant summaries. On progress keep owner informed of material findings and blockers. Do not reveal private reasoning.
