# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

## Learnings

### 2026-12-30 — First Full Combined Audit

**Run ID:** inspector-2026-12-30  
**Grade:** D  
**Specialists run:** quality-oracle (static), dependency-auditor (static)  
**Specialists skipped:** performance-profiler, chaos-monkey (services offline)

#### Key Discoveries

1. **Services offline on this project during CI** — backend (localhost:3001) and frontend (localhost:5173) are not running during static audit cycles. Plan for static-only analysis in automated contexts; flag explicitly in report scope.

2. **Traceability enforcer is a false positive gate** — `tools/traceability-enforcer.py` only scans `Plans/*/requirements.md` using most-recently-modified fallback. `Specifications/` (77 FRs, declared "most critical docs" in CLAUDE.md) is never scanned. This causes the traceability gate to pass while 85.6% of combined FRs are untraced.

3. **Quality-oracle grade (C) ≠ combined grade (D)** — The dependency-auditor revealed 18 critical CVEs that quality-oracle cannot detect. Always run both before assigning a final grade. Grade inflation happens when specialists are skipped.

4. **portal/Backend is the highest-risk workspace** — 63 of 127 CVEs, 6 of 18 critical. When resources are limited, prioritize that workspace for patching.

5. **P1 count determines grade floor** — With 18 P1 findings, the combined grade is D regardless of quality or spec coverage scores. The grading config requires max_p1 ≤ 2 for grade C. Document this clearly in synthesized reports.

6. **Cross-reference map is high-value** — Found 3 root-cause clusters where a single fix resolves findings from 2 different specialists (traceability gap, service layer absence, test tooling hardening). This is the most actionable output for remediation teams.

7. **Escalation should happen even without a PR** — No open PR was found (branch: audit/inspector-2026-12-30-8c2b89). Used the console escalation path. Document finding in report and direct team to TheGuardians/team-leader.md.

#### Grading Thresholds (from inspector.config.yml)
- A: max_p1=0, max_p2=3, min_coverage=80%
- B: max_p1=0, max_p2=8, min_coverage=60%
- C: max_p1=2, max_p2=15, min_coverage=40%
- D: max_p1=999 (any P1 count > 2 falls here)
- F: reserved for exploitable auth bypass + critical domain failure (not triggered)

#### Report Files Generated
- `Teams/TheInspector/findings/audit-2026-12-30-D.html` — full 16-section HTML report
- `Teams/TheInspector/findings/bug-backlog-2026-12-30.json` — machine-readable backlog with `escalations` array
- `inspector-report.md` — markdown summary at repo root
