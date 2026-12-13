# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

## Learnings

## 2026-12-13 — First full audit run

- **Services were offline** in this run (backend: localhost:3001, frontend: localhost:5173). performance-profiler and chaos-monkey were skipped. Always check service health before dispatching dynamic-mode specialists — save token budget for static-only run when services are down.
- **Dependency auditor dominates P1 count** — 6 of 7 P1s came from CVEs, not code quality. In future runs, check whether a dependency remediation sprint has occurred before the audit to set expectations on grade.
- **5 security escalations** triggered by injection/access-control CVE patterns. The escalation block (no-PR path) printed cleanly to console. When a PR is open, prefer the PR-comment path for visibility.
- **Cross-reference map (Section 8) is valuable**: the vitest toolchain finding (DEP-005, DEP-006, DEP-014) grouped into one fix saved TheFixer from treating them as 3 separate items.
- **Grade thresholds from inspector.config.yml are strict**: A requires 0 P1s and ≤3 P2s. Even after resolving all CVEs, the QO-001 architecture violation must be fixed to reach A. Communicate this to TheFixer as a compound goal: fix QO-001 + all CVEs to escape grade D → target B.
- **First audit baseline** is grade D. Set target of B for next audit cycle (requires: 0 P1s, ≤8 P2s, ≥60% spec coverage — achievable after one focused TheFixer sprint + TheGuardians security audit).
