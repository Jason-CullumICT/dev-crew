# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

## Learnings

## 2026-12-18 — First Audit Run

- **Services are offline in CI** — both backend (3001) and frontend (5173) were down. performance-profiler and chaos-monkey always skip. Document this upfront in scope rather than treating as anomaly.
- **Dependency auditor grades its own component (C) but the combined grade drops to D** when its P1 findings are rolled into the global count. The specialist grade and the team-leader synthesis grade will often differ — always use the global count against `grading:` thresholds.
- **All 4 P1s came from transitive CVEs**, not from application code. The dependency auditor is the single highest-value specialist for this project's current state.
- **Cross-reference map** requires explicit `[CROSS-REF: specialist]` tags in specialist reports. DEP-005/006 had cross-refs to performance-profiler which didn't run — document as "pending dynamic re-run".
- **Spec coverage 10%** is misleading without context: the active plan (self-judging-workflow) is 100%; all other plans are unstarted future work. Always split "active plan coverage" from "all-plans coverage" in the scorecard.
- **No PR open** at synthesis time — escalation went to console. If a PR exists, use `gh pr comment` path.
- **Grade D recovery path**: 0 P1s + ≤15 P2s + spec coverage ≥40% → Grade C. Realistic in 1 sprint if CVEs are patched via `npm update`.
