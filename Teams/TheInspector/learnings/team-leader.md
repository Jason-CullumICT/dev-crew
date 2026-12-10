# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

## Learnings

### 2026-12-10 — First Audit Run (inspector-2026-12-10-8b5ec4)

**Synthesis flow worked well:**
- Specialist reports at repo root (`quality-oracle-report.md`, `dependency-auditor-report.md`) — always look here first, then check `Teams/TheInspector/findings/` for detailed JSON.
- Dependency auditor produces both a `.md` summary and a `.json` structured file at `Teams/TheInspector/findings/dependency-audit-{date}.{ext}`.
- Quality oracle embeds its JSON summary inline in the `.md` report.

**Grading applied correctly:**
- 4 P1 CVEs → grade D (exceeds C threshold of max_p1=2).
- All 4 P1s are dependency CVEs, not source-code logic flaws — escalated to TheGuardians, not TheFixer.
- Spec coverage (100% for active plans) did not rescue the grade because P1 count is a hard gate.

**Static-only limitation:**
- Backend (3001) and frontend (5173) were offline. Performance and chaos specialists were skipped.
- Record this in Section 4 (Scope) and Section 12 (Latency Baselines) as "NOT AVAILABLE."
- Always note in the grade commentary that the grade may improve once dynamic testing runs.

**Findings distribution this run:**
- quality-oracle: P1=0, P2=3, P3=2, P4=1 — all code/spec quality, no security escalations
- dependency-auditor: P1=4, P2=6, P3=5, P4=2 — 4 P1s all escalated to TheGuardians

**Cross-reference pattern:**
- DEP-002 (RCE) + DEP-010 (DoS) share the same root package (protobufjs) — single fix resolves both. Always look for same-package findings.
- proxy-addr affects both Backend and Orchestrator via express — check if same package appears in multiple workspaces.

**Traceability note:**
- QO-003 reveals the enforcer blind spot (1 of 20 plans verified per run). Flag this as a solo-session action item (tools/ is not team territory).
- When assigning QO-003 to `solo-session`, note the `tools/` ownership rule from CLAUDE.md.

**Escalation:**
- No PR was open on this branch; used printf escalation path (not gh pr comment).
- Next run: check `gh pr view` before choosing escalation path.

**Report locations (for next run to compare):**
- `inspector-report.md` (root)
- `Teams/TheInspector/findings/bug-backlog-2026-12-10.json`
- `Teams/TheInspector/findings/dependency-audit-2026-12-10.md`
- `Teams/TheInspector/findings/dependency-audit-2026-12-10.json`
