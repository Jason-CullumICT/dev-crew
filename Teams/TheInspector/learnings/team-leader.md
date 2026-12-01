# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

## Learnings

### 2026-12-01 — First Audit Run

1. **Grading with CVE counts**: The dependency-auditor produces very high raw finding counts (189 CVEs in this run). These counts are real but should be evaluated by cluster (auto-fixable vs. escalation-worthy) rather than raw count. 4 CVEs drove the P1 count; 54 auto-fixable CVEs drove the P2 count. Grade D was correct per thresholds.

2. **Services offline → 2 specialists skipped**: When backend/frontend services are offline, performance-profiler and chaos-monkey cannot run. The synthesis report should clearly note this in Scope (Section 4) and Latency Baselines (Section 12) with a CTA to re-run with services online.

3. **Cross-reference map is the most valuable section for remediation**: Groups of findings that share a root cause (e.g., broken traceability architecture spanning QO-002 + QO-004) are best addressed together. Identifying the single fix that resolves multiple findings dramatically shortens the TheFixer backlog.

4. **Escalation triggers in this project**: The dependency-auditor reliably surfaces CVEs that match escalation triggers (injection, missing access control). Quality-oracle surfaces spec-drift and architecture violations. The escalation triggers in `inspector.config.yml` are well-matched to the actual findings that appear.

5. **First-audit baseline**: The first audit produces all NEW findings. The trend section is minimal but should still explain what to expect in future audits (FIXED / STILL OPEN / REGRESSED).

6. **Report naming**: Config specifies `audit-{date}-{grade}.html` — use the final combined grade (D), not the quality-oracle's standalone grade (C). The dependency overlay changed the grade.

7. **Spec coverage caveat**: 96.6% looks high but masks the portal/ blindspot (77 FRs unvalidated). Always surface this discrepancy prominently — the enforcer's green exit code is misleading.
