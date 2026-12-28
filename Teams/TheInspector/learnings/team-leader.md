# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

---

## Audit: 2026-12-28 · Grade D · run-20261228-094418

### Scoping discoveries

- **Services were offline for this audit.** Neither `http://localhost:3001/` nor `http://localhost:5173` responded. performance-profiler and chaos-monkey were skipped. Always confirm service state at scope time and note it prominently in the report header.
- **Two disconnected traceability systems exist.** `Specifications/dev-workflow-platform.md` uses FR-001–FR-069. Plan files use FR-WF-* and FR-dependency-*. The enforcer only checks Plans. This is a recurring synthesis problem — always check both systems when reading quality-oracle output.
- **npm audit produces a large signal.** 127 CVEs across 6 workspaces. Many are transitive and affect dev tooling (vite, vitest). Distinguish prod-path CVEs from dev-only carefully in future runs; proxy-addr (prod) is more urgent than vitest (dev-time only).

### Synthesis patterns that worked

- Grouping CVE-004/005/006 (Vite/Vitest/Tinypool chain) into one card reduced noise — they share the same fix path.
- The Cross-Reference Map (Section 8) cleanly surfaced that QO-001 + QO-002 share the same root cause (traceability system split), so one enforcer fix resolves both.
- Grading is mechanical once P1 count is confirmed: 8 P1 findings → D per config thresholds (C requires max_p1 = 2).

### What to watch next audit

- **Did the Vite/Vitest/Tinypool chain get updated?** This is the highest-volume CVE group (16 CVEs across 4 workspaces).
- **Did QO-001 get resolved?** The traceability system split is the root cause of the D grade for quality. If still unresolved, it blocks an A or B grade permanently.
- **Did QO-003 get fixed?** Route handlers calling store directly is the second architecture violation — check workItems.ts, workflow.ts, intake.ts for new service layer extraction.
- **Were performance-profiler and chaos-monkey able to run?** If services are online next audit, include their results for a full picture.
- **Was npm audit gate added to CI?** Prevents future CVE accumulation silently.

### Escalation notes

- No PR was open on this branch; escalation was printed to console only.
- If a PR exists on future runs, the escalation gh pr comment block should fire automatically.
- TheGuardians must be triggered before production deployment due to the 7 P1 CVEs.
