# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

## Learnings

### 2026-12-06 — First Audit Run

**Specialist availability:** Both performance-profiler and chaos-monkey were skipped because backend/frontend services were offline. This is expected in CI environments. Always note which specialists ran in static vs dynamic mode and flag the latency/chaos gaps clearly in the report.

**Spec coverage trap:** This project has a **product/spec mismatch** (QO-001) — the formal `Specifications/` directory describes a system that was never built. Future team-leader runs should detect this early in scoping by cross-checking if any source files have `// Verifies: FR-0XX` comments matching IDs in `Specifications/`. If none match, flag immediately as P1 spec-drift before dispatching quality-oracle.

**Traceability enforcer scope:** The enforcer (`tools/traceability-enforcer.py`) only reads `Plans/*/requirements.md` (most recently modified). It does **not** scan `Specifications/`. This means 69 FRs are outside the enforcement perimeter and CI gives a false-green signal. The fix (QO-002) is to extend the enforcer.

**Grading with CVEs:** When dependency-auditor returns critical CVEs, the grade falls to D or F regardless of code quality grades. The 5 critical CVEs in this audit alone would force D. The combined grade from both specialists was D (6 P1s, 14 P2s, 0% formal spec coverage).

**npm audit --fix is a guided process:** Do not blindly run `npm audit --fix`. Some CVE fixes involve breaking major version upgrades. TheGuardians or TheFixer should review the changes after running it.

**Escalation routing:** 7 findings were escalated to TheGuardians. The remaining non-security P2/P3 findings route to TheFixer. Keep the two backlog categories separate — security findings must not go into TheFixer's queue directly.

**Cross-reference map value:** The cross-reference map (Section 8) was the most useful synthesis step. Five distinct root causes were identified that resolve 20+ individual findings each. Present this early in the HTML report for maximum operator value.

**Report file naming:** Follow the config pattern: `audit-{date}-{grade}.html` and `bug-backlog-{date}.json`. Both saved to `Teams/TheInspector/findings/`.
