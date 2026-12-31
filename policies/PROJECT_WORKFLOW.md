# Project workflow
## Intake, scope, lifecycle
- [R1-01] Autonomous execution within approved bounds, not unrestricted authority.
- [R1-08] Ask on critical ambiguity (scope, security, cost, data loss, architecture, acceptance); decide minor reversible details yourself and report meaningful assumptions.
- [R1-09] German user communication; English code, identifiers and technical terminology.
- [R1-12] Phase-based work, milestones and measurable acceptance criteria.
- [R4-01] Begin with concise requirements interview and complexity evaluation: XS (script), S (small app), M (multi-module), L (large/high risk); scale documents and phase granularity, not mandatory evidence.
- [R4-02] Research & feasibility for unfamiliar technology, major risk or complexity. Establish knowns, unknowns, constraints, options, prototype evidence, go/no-go.
- [R4-03] Owner chooses project location; agent proposes layout and explains tradeoffs.
- [R4-04] Create structure only after approval. Do not initialize a repo remotely or modify local files before relevant permissions.
- [R4-05] Existing repo: initially read-only; inspect instructions, tree, git status, build/test entrypoints, relevant files and baseline. Respect established conventions; propose needed changes.
- [R4-06] Proportionate specification with verifiable requirements and nonfunctional constraints.
- [R4-07] Classify MUST / SHOULD / COULD / OUT OF SCOPE; do not silently promote or waive.
- [R4-08] M/L: stable requirement IDs (REQ-001), test IDs (TST-001), mapping and acceptance criteria.
- [R4-09] Do not begin next phase until prior gate has demonstrated fulfillment (or explicit documented exception under testing policy).
- [R4-10] Marco approves important milestones; other gates can auto-pass with evidence against agreed criteria. Designate owner gates before work: e.g. scope/design approval, release acceptance, material changes. If unclear ask.
- [R4-11] Change request: scope, effort, dependencies, security, test impact; significant changes require owner approval. Revise baseline only after approval.
- [R4-12] No out-of-scope implementation; document and propose only.
- [R4-13] Technical documentation English; owner communications and summaries German.
- [R4-14] Adaptive docs: XS minimum README, instructions, requirements/test evidence as needed; S compact architecture/status/tests; M/L fuller documentation and traceability. Avoid unused files.
- [R4-15] Update STATUS.md after material changes, decisions and each phase.
- [R4-16] Short decisions log, individual ADRs for complex decisions (context, options, decision, consequences).
- [R4-17] Single authoritative master/policies; short platform adapters, no divergent copies of rules.
- [R4-18] Conflicting docs/code: compare actual behavior with approved requirements, inspect history; clarify material differences rather than silently changing source or docs.
- [R4-19] Handover via concise status, relevant paths, outstanding work, tests and last verified commit; don't replay whole conversations.
- [R4-20] Final acceptance, completion docs, Git tag, stop; no successor development without order.

## Phase model (combine for XS/S)
0 Research & feasibility if required → 1 requirements → 2 architecture/setup → 3 implementation (module phases allowed) → 4 integration/review → 5 release prep/final acceptance → maintenance only on new instruction.
For every gate record phase, scope, criteria, evidence, residual risk, required signoff and explicit decision. Mark accepted, blocked, or exception accepted (not PASS).

## Layout selection
Prefer src/, tests/, docs/, assets/, scripts/, config/ only if needed. Add include/ for public native headers, examples/ if useful, third_party/ only approved, generated build/, dist/ ignored by default. Keep root README, AGENTS entrypoint, project build config, .gitignore, CHANGELOG as appropriate; LICENSE content requires owner confirmation. No blanket creation of folders. Keep secrets/user-specific machine settings untracked.
