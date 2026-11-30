# Team Leader — Learnings

<!-- Updated after each Guardian run. Record surprises, scope decisions that paid off, scoping mistakes to avoid. -->

## Run: 2026-11-30 — Grade F

### Key Findings Synthesis
- All four specialists confirmed the same root cause independently: absent authentication. MERGE-C1 (AUTH bypass) is the master finding that enables every other exploit chain. This is systemic, not a single bug.
- The red-team achieved 3/4 critical objectives, triggering an automatic Grade F. The only objective not achieved was soft-delete bypass — that control works correctly.
- The pen-tester analyzed the wrong codebase (`Source/Backend/`) while the actual running service is `portal/Backend/`. Both have the same vulnerability class (no auth), so the grade is unaffected, but future runs must derive target path from `docker-compose.test.yml → build.context`. Add a scoping note at the start of each pen-tester dispatch.

### Deduplication Notes
- PEN-001 / SAST-001 / COMP-001 / COMP-002 / COMP-003 all describe facets of "no auth" — merged into MERGE-C1.
- PEN-005 / SAST-003 / PEN-010 / PEN-012 all describe pagination defects — merged into MERGE-H1 (confirmed) with PEN-010/PEN-012 as sub-bullets.
- SAST-006 / PEN-009 / COMP-009 / RED-007 describe the same /metrics exposure — merged into MERGE-M1 (confirmed).
- COMP-006 and PEN-015 are the same CORS finding at different severity calls; treated as Medium.

### Calibration Notes
- The compliance auditor called 18% pass rate → "Projected Grade D" in isolation. That is correct per compliance-only grading. The team-leader grade is F (overrides) because of red-team confirmed breach of a critical objective. Record this: compliance-auditor grade is an input, not the output.
- The grading rubric is clear: any confirmed red-team breach of a critical objective = F, regardless of other scores. This correctly dominated here.
- Static analyzer correctly graded current state as "Grade B (SAST-only)" with 1 High and 0 Critical in the Source/Backend scan. SAST-only view is misleading because it misses confirmed live exploits in portal/Backend.

### Process Improvements for Next Run
1. **Pen-tester must receive the correct target path**: derive from `docker-compose.test.yml` and pass explicitly as scope. Add: "Scan portal/Backend/ not Source/Backend/".
2. **Red-teamer confirmed 6 live exploits**: all from the portal/Backend codebase. The chain between pen-tester's theoretical findings and red-team confirmation was consistent on the main vulnerability class (no auth) even with the target mismatch.
3. **Positive observations worth preserving**: structured JSON logger, changeHistory audit trail, soft-delete, and no hardcoded secrets are solid foundations. These help with CC8.1 and form the basis for the eventual compliance remediation sprint.
4. **Top 3 remediation priority**: (1) Auth middleware + RBAC sprint, (2) State-machine server-side enforcement, (3) Pagination bounds. Everything else follows from (1).
5. **TheFixer routing**: confirmed breaches require operator decision before merge — do not auto-route to TheFixer backlog. Only theoretical/unconfirmed findings are TheFixer candidates.
