# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

## Learnings

### 2026-11-30 — First audit run

**Grading is dominated by dependency-auditor when services are offline.**
quality-oracle alone would have scored A (0 P1, 3 P2, 98.9% coverage). Dependency CVEs pushed the grade to D.
When synthesising, always weight P1s from any specialist equally regardless of source.

**Static-only audits miss runtime risk.**
performance-profiler and chaos-monkey did not run because services were offline. The final grade reflects dependency risk + code quality only. Mark this explicitly in the Executive Summary and Section 4 caveats so the reader knows the runtime security posture is unverified.

**portal/Backend is the highest-risk module in this codebase.**
61 of 117 total CVEs are concentrated there. When scoping future audits, prioritise portal/Backend in specialist focus areas and flag it in the Executive Summary regardless of other findings.

**Cross-reference map is high-value.**
Four separate P1/P2 findings collapsed into two npm update commands via the cross-reference map (vitest chain + portal/Backend combined update). Always build Section 8 before writing Section 15 Recommendations — it sharpens the action plan significantly.

**Traceability enforcer has a scope gap that silences 69 FRs.**
`tools/traceability-enforcer.py` hard-codes `source_dirs = ["Source", "E2E"]`, which means portal/ FRs are never checked in CI. This is a P2 architecture violation, not just a nit. Raise it prominently in the Executive Summary (top-5 findings slot).

**Escalation triggers to watch for in this codebase:**
- `injection` (code injection, prototype pollution, AST confusion) → TheGuardians
- `auth bypass` or `IP spoofing` involving proxy trust → TheGuardians
- Hardcoded secrets or missing access control → TheGuardians
- All other P1/P2 → TheFixer backlog

**No PR open → escalation goes to console, not PR comment.**
The escalation bash block correctly falls back to console output when `gh pr view` returns no PR. Document the branch name and audit ID in the console output so the operator knows what to pass to TheGuardians.

**First audit: establish baseline explicitly.**
Sections 5, 7, 14 all say "First audit — no baseline." This is correct behaviour; do not fake prior data. The HTML report itself becomes the baseline for the next run.
