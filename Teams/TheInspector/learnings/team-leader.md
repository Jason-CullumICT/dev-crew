# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

---

## 2026-12-19 — First Full Audit Run

### Synthesis Pattern
- Both specialist reports were at repo root (`quality-oracle-report.md`, `dependency-auditor-report.md`) — not in `Teams/TheInspector/findings/`. Check both locations when collecting specialist output.
- The dependency-auditor also wrote detailed output to `Teams/TheInspector/findings/dependency-audit-2026-12-19.md` — always read the detailed file, not just the summary report at root.

### Grading with Dev-Only CVEs
- Dependency CVEs in dev tooling (vite, vitest) count toward the grade even though they're dev-only. This correctly signals "you are running outdated tools." The grading config does not distinguish dev vs prod surfaces.
- 5 P1 CVEs → Grade D per config thresholds (C = max 2 P1). Code quality alone (B) does not raise the overall grade.

### Escalation Triggers Applied
- DEP-004 (Protobufjs code injection) matched "injection" trigger → TheGuardians
- DEP-005 (Proxy-Addr IP spoofing) matched "auth bypass" / "missing access control" → TheGuardians
- Dependency auditor's own assessment said "no escalation needed" but team-leader must independently apply the config's escalation triggers. Trust config, not specialist self-assessment.

### Cross-Reference Map is High-Value
- The cross-reference map revealed that 13 of 17 CVEs (3P1 + 10P2) can be resolved by updating just 3 dependency chains (vite/vitest, express, grpc-js). This dramatically reduces remediation effort from 13 fixes to 3.

### Services Offline Pattern
- If backend (port 3001) and frontend (port 5173) are both offline, skip performance-profiler and chaos-monkey dynamic testing — they add no value with static-only mode when specialists haven't run.
- Note static config hints (unbounded list iteration, etc.) in §12 Latency Baselines and §6 Specialist Reports as "static analysis flags."

### HTML Report Structure
- The 16-section structure works well. Sections 8 (Cross-Reference Map) and 15 (Recommendations) are the most operator-useful.
- Risk matrix (§10) should put Zero-precondition + P1 in the top-left "hot" cell — this is where DEP-001 through DEP-005 landed correctly.

### Trend Section
- First audit: set "First audit — no baseline" in §5. Future runs should compare grade letter and P1/P2 counts, flagging regressions even if absolute count improves.

### License Compliance Gap
- `license-checker` not installed in this environment. Flag it in §4 (Scope caveats) and §15 (backlog recommendation). Do not mark it as a finding since it's a tooling gap, not a confirmed violation.
