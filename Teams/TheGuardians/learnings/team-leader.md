# Team Leader — Learnings

<!-- Updated after each Guardian run. Record surprises, scope decisions that paid off, scoping mistakes to avoid. -->

## Run: 2026-12-14 (run-20261214-190258) — Grade F

### Key Findings

- **Root cause is singular**: The entire attack surface collapses to a single missing control — no auth middleware in `app.ts`. Every Critical finding (CRIT-1, CRIT-2, CRIT-3) and most High/Medium findings are either directly caused by or dramatically amplified by the missing auth layer. Future runs: check `app.use(authMiddleware)` existence first; if absent, it will be F regardless of other controls.
- **Red team reliably succeeded**: All 4/4 objectives achieved in this run. The portal backend (actual test target) had the same vulnerability classes as `Source/Backend/` — target mismatch noted but did not affect objective completion. In future runs, confirm the pentest target is `Source/Backend/` not `portal/` to avoid this confusion.
- **Stored XSS was a surprise**: The pen-tester did not identify stored XSS (no `actions_url` URL validation finding in PEN-IDs). The red-teamer discovered it dynamically (RED-004). Flag `actions_url`-style free-URL fields in future static analysis passes — they are a classic stored XSS vector.
- **Race conditions were not exploitable**: SQLite serialises writes. Document this for future runs so the red-teamer doesn't waste time on race attacks against SQLite-backed services.
- **Compliance pass rate 11%**: The two passing controls (CC8.1 change history, V8.1.1 no PII) are genuine positives. However, they are structural wins that require no ongoing maintenance. The failing controls are all missing implementations, not degraded ones.
- **Target mismatch**: The pen-tester analysed `Source/Backend/`; the red-teamer ran against `portal/` backend. Both share the same vulnerability class (no auth). In future runs, clarify the ephemeral environment target matches the pen-tester's scope.

### Synthesis Calibration Notes

- Merging SAST/COMP/PEN findings that all trace to the same root cause (no auth) into a single CRIT finding avoids finding inflation and makes the report easier to act on.
- PEN-003 (state machine bypass via `overrideRoute`) maps to the same root as SAST-001 but is distinct enough to keep as CRIT-2 since the fix is different (server-side state graph validation vs. middleware).
- Compliance partial passes (3 controls) counted as 0.5 each in loose calculation but reported as strict 11% (2/18) per config — conservative approach is correct for compliance reporting.
