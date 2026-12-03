# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

## Learnings

### 2026-12-03 — First Audit Run (run-20261203-001940)

- **Services were offline** — backend (localhost:3001) and frontend (localhost:5173) did not respond. Performance-profiler and chaos-monkey were not dispatched. Always check service health early in scoping; note which specialists are skipped in the report.
- **Dependency debt dominates grade** — 119 CVEs across 6 projects drove the grade from C (quality-oracle alone) to D. The portal/Backend is the highest-risk project (62 vulns). Prioritise dependency patching in next sprint before re-running.
- **Traceability enforcer has a scope gap** — it only reads the most-recently-modified plan file (13 FRs), missing 79 FRs in Specifications/. The gate showing green is misleading. Flag this as QO-005 and route to solo-session.
- **Grading config in inspector.config.yml is authoritative** — quality-oracle self-assessed "grade C"; but dependency P1s pushed to D per config thresholds. Always apply config.grading after collecting all specialist findings.
- **Escalation path when no PR exists** — emit the escalation block to stdout and document it in inspector-report.md. TheGuardians must be triggered manually by reading their team-leader.md.
- **Cross-reference map is high-value** — the three root causes (OTel gap, enforcer gap, dependency debt) each span 2+ findings. Surfacing them as a single-fix cluster saves remediation time.
- **Report deliverables convention** — HTML report at `Teams/TheInspector/findings/audit-{date}-{grade}.html`, JSON backlog at `Teams/TheInspector/findings/bug-backlog-{date}.json`, markdown summary at `inspector-report.md` in repo root.
