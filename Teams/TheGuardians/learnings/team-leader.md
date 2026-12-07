# Team Leader — Learnings

<!-- Updated after each Guardian run. Record surprises, scope decisions that paid off, scoping mistakes to avoid. -->

## Run: 2026-12-07 (run-20261207-130704) — Grade: F

### What Was Found
- **Root cause is singular:** Zero authentication. This single architectural gap triggered 2 Critical findings, 6 confirmed red-team breaches, and cascaded into 8+ compliance failures across SOC2 CC6.1-6.3 and OWASP-ASVS V2/V3/V4. Future runs: immediately check for auth middleware in `app.ts`/`index.ts` as the first step — if absent, everything downstream is impacted.
- **Architecture mismatch between attack surface map and red-team target:** The pen-tester analyzed `Source/Backend/` (workflow app). The ephemeral container ran `portal/Backend/` (a different app with `/api/feature-requests`, `/api/bugs`, `/api/cycles`). The fundamental vulnerability class was identical, so the red-teamer's exploits were valid, but finding IDs didn't map 1:1. Future runs: confirm which codebase the ephemeral container runs before dispatching the red-teamer, or instruct the pen-tester to map *both* backends.
- **Compliance pass rate was catastrophically low (~10%):** When auth is absent, nearly every compliance control fails. Don't dispatch compliance-auditor before confirming auth exists — it will reliably produce a ~10% pass rate and many redundant findings that all trace back to the same root cause.
- **Red-teamer correctly flagged grade impact as F independently** before synthesis — good calibration.

### Deduplication Patterns
- SAST "no auth" + PEN "no auth" + RED confirmed + COMP "no auth" → one CRIT finding, 4 source IDs. Always merge these.
- `/metrics` unauthenticated: appeared in SAST-003, PEN-010, RED-004, COMP-002 — merge into one HIGH finding.
- Intake webhook weaknesses: SAST-005 + PEN-005 + RED-007 + COMP-007 — always co-occur; merge.

### Grading Calibration
- Grade F is correctly automatic when any critical objective is red-team-confirmed. Don't apply the numeric thresholds (C: ≤1 Critical, D: ≤2 Critical) when confirmed breaches exist.
- The 2 Critical + 11 High + 10% compliance rate would have been grade D/F anyway, but the automatic F trigger is cleaner.

### Scope Decisions
- Phase 2 (red-teamer) was dispatched because: (1) ephemeral environment confirmed, (2) attack surface map existed with PEN findings. Both gates passed — correct to proceed.
- If a future run finds the backend lacks auth, still proceed through Phase 2 — the red-teamer provides valuable live confirmation evidence even when findings are "obvious."

### TheFixer Routing
- Confirmed breaches → operator decision required, NOT automatic TheFixer routing. All 6 confirmed breaches require manual review and architectural remediation (auth middleware) before automated fixes can be safely applied.
- Once CRIT-001 (auth) is remediated, TheFixer can handle HIGH-006 (error message sanitization), HIGH-007 (enum validation), MED-002 (NaN pagination), LOW-001 through LOW-004 safely.
