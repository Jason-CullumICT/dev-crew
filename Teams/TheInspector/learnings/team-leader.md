# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

## Learnings

## 2026-12-07 — First Audit Run

**Spec namespace split is a recurring pattern to watch.** The active plan uses `FR-WF-*` IDs while the main spec uses `FR-001..FR-069`. The traceability enforcer only scans Plans/*/requirements.md, so Specifications/ FRs are silently excluded. This produced a false-PASSED gate and a D grade. Future audits: check for namespace mismatches between Specifications/ and Plans/ early in scoping.

**Services will often be offline in CI.** Both backend (3001) and frontend (5173) were offline. Skip performance-profiler and chaos-monkey gracefully; note in report as "Pending — services offline" rather than failing. The two static specialists (quality-oracle, dependency-auditor) provide full value without services.

**proxy-addr vulnerability deduplication.** The same CVE appeared in two workspaces (Backend + Orchestrator) with separate DEP IDs. Always cross-ref multi-workspace findings and present them as a single cross-reference (XR row) with a single fix command (`--workspaces` flag).

**Escalation block location.** When no PR exists, the escalation block prints to stdout. This is correct — the team leader's stdout is captured in the audit log. Document clearly in the report's escalation banner which findings are escalated and why.

**Grade D → remediation path.** The D grade here is entirely driven by (1) 7 critical CVEs and (2) 15.7% spec coverage. If the main spec is confirmed superseded (FR-001..069 archived), spec coverage jumps to 100% for the active plan. If CVEs are patched, P1 drops to 1 (QO-001). That would likely produce a B grade on re-audit. The grade is recoverable in one sprint.
