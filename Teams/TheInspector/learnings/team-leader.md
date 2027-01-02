# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

## Learnings

## 2027-01-02 — First Combined Audit

- **Dependency Auditor can override grade single-handedly.** Quality-only baseline was C (0 P1, 4 P2). Adding the Dependency Auditor revealed 4 P1 critical CVEs, which pushed the combined grade to D. Always run both specialists before final grading.
- **Grade thresholds are per-combined-run.** The prior quality-oracle C report `audit-2027-01-02-C.md` was an intermediate artifact, not a final combined grade. Label intermediate artifacts clearly to avoid confusion.
- **Static-mode-only audits miss two full dimensions.** When services are offline, Performance Profiler and Chaos Monkey are skipped entirely. The HTML report must call this out prominently so operators know to re-run when services are up.
- **3 of 4 P1 findings triggered `[ESCALATE → TheGuardians]`** via `security_triggers: injection, auth bypass`. DA-P1-004 (protobufjs ACE) did not match any security trigger literally but is still P1 — note it clearly in the escalation block as needing immediate update even without formal escalation routing.
- **Cross-Reference Map (Section 8) dramatically compresses remediation effort.** 15 dependency findings collapse to 1 CI/CD action (npm audit in pipeline); 2 traceability findings collapse to a 2-line enforcer fix. Build this map before writing recommendations.
- **False-green traceability gates are a systemic risk.** QO-002 + QO-003 show the CI verification gate claimed PASS while 54% of requirements went unchecked. Any future audit should verify the enforcer itself, not just trust its output.
- **No PR context on audit branches.** `gh pr view` returns empty on audit/ branches. Always use the stdout escalation path on these branches.
