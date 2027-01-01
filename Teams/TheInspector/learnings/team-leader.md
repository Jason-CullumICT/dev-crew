# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

---

## 2027-01-01 — First Audit Run

### Services
- Services (backend :3001, frontend :5173) were offline in this audit environment.
- performance-profiler and chaos-monkey require live services — both were skipped.
- Always check service availability first (curl -sf {health} > /dev/null 2>&1) before determining specialist mode.

### Grading
- The grading thresholds in inspector.config.yml apply to the **combined** P1/P2 count across ALL specialists.
- This audit: 9 P1s total (2 spec-drift from quality-oracle + 7 critical CVEs from dependency-auditor) → D grade.
- F-threshold conditions (exploitable access control bypass DEP-003 + multiple RCE vectors) were present — all escalated to TheGuardians. The app's lack of an auth layer prevents automatic F classification, but TheGuardians should confirm.

### Traceability Tool Limitation (Critical Finding)
- `tools/traceability-enforcer.py` auto-selects the most-recently-modified `Plans/*/requirements.md`.
- In this repo that resolves to `Plans/self-judging-workflow/requirements.md` (13 FRs only).
- 94+ FRs from other active specs are entirely unenrolled — PASS gives false assurance.
- Flag this in future audits and in the Executive Summary every time until fixed.

### Dependency Audit Pattern
- The dependency-auditor produced findings with 21 critical CVEs across 6 npm workspaces.
- cross-spawn affects 5 packages simultaneously — a single `npm update` at repo root fixes all.
- Vite + Vitest affect the same workspaces — bundle their updates together.
- Always tag RCE + access control bypass findings with [ESCALATE → TheGuardians].

### Report Generation
- HTML report path: `Teams/TheInspector/findings/audit-{date}-{grade}.html`
- Bug backlog path: `Teams/TheInspector/findings/bug-backlog-{date}.json`
- Summary path: `inspector-report.md` (repo root, for easy discovery)
- All 3 files should be written in every run.

### Cross-Reference Map (Section 8)
- The cross-ref map is the highest-value synthesis section — explicitly mapping root causes to multiple findings reduces remediation effort.
- Key cross-refs this run: QO-001+QO-002 share traceability root cause; DEP-001 spans 5 packages; DEP-005+DEP-007 share a Vite/Vitest update.

### Escalation
- No GitHub PR was open on this branch — escalation was printed to stdout.
- Next run: check `gh pr view` first; if PR exists, post the escalation comment there.
