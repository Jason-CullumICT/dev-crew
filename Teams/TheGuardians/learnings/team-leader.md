# Team Leader — Learnings

<!-- Updated after each Guardian run. Record surprises, scope decisions that paid off, scoping mistakes to avoid. -->

## Run: 2026-12-28 (run-20261228-110816) — Grade D

### What We Found
- The app has **zero authentication** everywhere — this was confirmed independently by all three Phase 1 specialists (pen-tester, static-analyzer, compliance-auditor). It is the root cause for most other findings and blocks RBAC, audit logging, and actor-identity features.
- The pen-tester produced 15 findings (2 Critical, 4 High, 6 Medium, 3 Low) with concrete curl-based exploit chains for each — very high-quality handoff for the red-teamer.
- The static-analyzer produced 7 findings (1 High, 4 Medium, 2 Low). Heavy overlap with pen-tester on auth/pagination/enum topics — deduplication merged several pairs.
- The compliance-auditor produced 10 findings across OWASP-ASVS L2, SOC2-Type2, GDPR, ISO27001. Pass rate: 20%. Only 1 hard pass (generic error messages returned to clients, errorHandler.ts).

### Phase 2 Gate Result
- `require_ephemeral_environment: true` — was not confirmed.
- `attack-surface-map.md` was written and contains PEN-ID findings.
- Red-teamer correctly aborted: `http://localhost:3001` returned connection refused.
- **Phase 2 status: Not executed — services unavailable.**
- All findings remain Theoretical. Grade D (not F).

### Deduplication Notes
- PEN-001 + SAST-001 + COMP-001 → merged as F-001 (Critical). The three specialists reached the same root finding from different angles — good calibration signal.
- PEN-004 + SAST-004 + COMP-005 → merged as F-006 (High). Pagination limit issue independently found by all three — high confidence.
- PEN-005 + SAST-003 → merged as F-007. Enum injection in intake independently found by SAST and pen-tester.
- SAST-002 (error messages in 500 responses) + PEN-015 (state machine disclosure in errors) → merged as F-009 Medium. Slightly different angles on the same theme; kept as Medium (SAST-002 was Medium, PEN-015 was Low).
- PEN-010 + SAST-005 + COMP-010 → merged as F-010 Medium (unauthenticated metrics).
- SAST-006 + COMP-004 → merged as F-011 Medium (security headers).

### Grading Calibration
- 2 Critical + 6 High + 20% compliance → Grade D (≤2 Critical rule).
- If the two Criticals had been graded as High by the pen-tester (which would have been defensible for a Theoretical finding with no live confirmation), the grade would have been C (≤1 Critical, ≤12 High, ≥60% — but compliance at 20% would still fail C's 60% threshold). So the grade is correctly D under either interpretation.
- The compliance pass rate is the main driver — even if the Criticals were resolved, 20% would fail B (requires ≥75%) and C (requires ≥60%). The auth system needs to be built before compliance can improve meaningfully.

### What to Do Differently Next Run
- After F-001 (auth) is implemented, most compliance failures will unlock. Re-run the compliance-auditor first to see which controls pass before dispatching the full team.
- Consider dispatching the red-teamer first in a future run (once the environment is available) to quickly confirm or deny the high-confidence exploit chains — particularly Chain B (fast-track auto-approval) and Chain A (full data dump).
- The pen-tester's attack surface map was thorough and well-structured. The curl commands were directly usable. Keep this pattern.
- Watch for PEN-008 (negative page parameter) — this is a subtle JS Array.slice behavior that may survive a "fix" if the developer doesn't add both `> 0` and `isNaN` guards. Flag for QA verification.
