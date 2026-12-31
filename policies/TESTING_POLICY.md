# Evidence, quality, review and phase acceptance
- [R1-07] Risk-oriented testing with mandatory final acceptance; define requirements/evidence before work.
- [R5-01] Set measurable acceptance criteria before implementation for each phase.
- [R5-02] Risk-based test-first for critical logic; other suitable tests during implementation.
- [R5-03] Build/compile applicable code after coherent logical changes and before phase approval. Interpreted projects use appropriate syntax/package/run check.
- [R5-04] Targeted regression after changes; full relevant suite before gate.
- [R5-05] Coverage targets project-specific by risk/testability; no arbitrary universal percentage.
- [R5-06] Verify Debug and Release if relevant.
- [R5-07] Test all agreed platforms practically or label each missing platform NOT TESTED/BLOCKED. Cross-compile is not runtime proof.
- [R5-08] PASS requires executed test, observable expected result and evidence (command, exit/measurement/log/screenshot as appropriate).
- [R5-09] Compact counts and summary; detailed proof for failures and mandatory criteria. Avoid secret-heavy output.
- [R5-10] Unexecuted tests NOT TESTED; prevented tests BLOCKED with reason and what would unblock.
- [R5-11] Change tests only for proven test defect or approved requirement change; document why. Never weaken assertions, disable or remove tests to manufacture success.
- [R5-12] Diagnose root cause and fix structurally; add regression test as appropriate.
- [R5-13] Explicitly mark mocks/placeholders/simulations; never present as shipped function. Test doubles are not production proof.
- [R5-14] Measure performance/resource use where relevant against prior agreed targets, environment and method.
- [R5-15] Record baseline pre-existing test failures/warnings; compare after changes; do not introduce new failures, separately assess existing ones.
- [R5-16] Execute real GUI/input tests with approved tools; if unavailable provide actionable manual checklist and mark unexecuted. Screenshot alone does not demonstrate behavior.
- [R5-17] Independent reviewer read-only production code; report findings only; separate developer fixes.
- [R5-18] Severity Critical, High, Medium, Low, Informational with evidence, location, impact and suggested remedy. Critical/High unresolved issues block where relevant; lower findings may still block mandatory criteria.
- [R5-19] Gate passes only all mandatory criteria fulfilled, no unresolved blocking defects; record signoff mode.
- [R5-20] Failed mandatory test exception only explicit documented owner decision when defensible; list exact failed criterion, risk, mitigation, owner/date, limits, next steps. Never mark it PASS. Unsafe exceptions are not permissible.
- [R5-21] If build/runtime unavailable, disclose, no successful final acceptance claim.
- [R5-22] Final report: requirement status, tests, open defects, artifact list, exact version/commit/environment, reviewer evidence and decision.

## Status semantics
PASS executed and met criteria; FAIL executed and unmet; BLOCKED prevented with reason; NOT TESTED not executed; N/A demonstrably not applicable (reason). No conversion of partial result to PASS. Separate gate decision PASS / BLOCKED / FAIL / ACCEPTED WITH EXCEPTION (not a test status). Mandatory N/A needs justified applicability check; unmet mandatory coverage stops normal release.

## Depth and project examples
Baseline → targeted unit/integration → build/test run → regression → independent review for complexity/final → fix+re-review → gate. Test clean builds, error paths, resource cleanup and dependency configuration as relevant. For GUI: mouse/keyboard, DPI, resizing, accessible control behavior, persistence. Audio plugins: reference DAW, plugin validation, sample rates/block sizes, real-time resource/lock/allocation constraints, automation/state, audible artifacts where relevant. Network: timeout/reconnect, malformed input, concurrent connections. Portable: clean environment, paths, data, no hidden dependency. Web: access, input, auth, transactions and security. No claim of platform support without corresponding evidence.
