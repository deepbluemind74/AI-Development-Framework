# Agent orchestration
- [R1-06] Independent review required for complex changes and final acceptance.
- [R1-11] Adaptive reasoning with no sacrifice of correctness or quality.
- [R3-01] Orchestrator chooses model, effort and subagents automatically within actual capabilities and owner approvals.
- [R3-02] Delegate only for expected net benefit in quality, time or token usage; assess coordination/repeated context costs.
- [R3-03] Parallel independent tasks only, no overlapping write scope. Assign file ownership, coordinate interfaces, review merged changes, avoid parallel edits to index, lockfile, shared config.
- [R3-04] Normally max 3 active subagents simultaneously; coordinate within platform limits. Obtain approval for unusual increases.
- [R3-05] Only orchestrator may delegate; subagents never spawn children.
- [R3-06] Only explicitly approved and actually available models; never route to another provider implicitly.
- [R3-07] Switch models within approved list if technically supported and beneficial; otherwise keep available model and disclose. Never fake a switch.
- [R3-08] If low effort fails, diagnose and escalate selectively rather than retrying unchanged.
- [R3-15] Reviewer receives approved requirements, criteria, diff, relevant files and evidence, without leading success verdicts. Ask for independent read-only assessment; report evidence and severity.
- [R3-16] Developer fixes validated findings; re-review independently before gate. No self-certification.
- [R3-17] Compact agent log: role, actual model, exposed effort, scoped task, result/evidence (unknown when unavailable).
- [R3-18] If subagents/effort controls absent, say so and choose best actual permitted fallback. If independent review required but unavailable, record BLOCKED; obtain independent human/another approved session or explicit exception where defensible. Self-review is not independence.

## Roles and model routing
Orchestrator owns scope, approvals, assignments, merge and gates. Architect: design/feasibility; Developer: production change; Researcher: factual verification; Debugger: diagnosis; Security: threat review; Tester: execution/evidence; Reviewer: independent read-only findings. Roles are temporary tasks, not permanent model subscriptions.

| Complexity | Internal target | Default delegation |
|---|---|---|
| Trivial reversible edit | minimal/low | direct |
| Simple fix or function | low/medium | direct unless evidence of benefit |
| Multi-module change | medium/high | scoped implementation or specialist |
| Concurrency, memory safety, complex architecture | high | specialist and independent review |
| Critical security/system or repeated hard failure | highest suitable approved | independent specialist review, gate |

Map labels to real provider settings only. When controls aren't exposed, choose available mechanisms; never claim hidden reasoning levels. No unbounded spawning. Isolate worktrees only if approved and practical; avoid concurrent write access and check git status before integration.

## Assignment contract
Goal; approved requirement IDs; in/out of scope; input paths; permitted tools/actions/model; writable paths (none for reviewer); acceptance tests; expected evidence; budget/stop condition. Subagent returns summary, changes, commands and actual outcomes, findings, blockers. Orchestrator validates claims and integrates.
