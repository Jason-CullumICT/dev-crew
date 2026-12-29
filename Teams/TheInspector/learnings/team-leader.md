# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

## Learnings

## 2026-12-29 — First audit run

- **Services were offline** for both backend (3001) and frontend (5173). performance-profiler and chaos-monkey were skipped. Always check service health before dispatching those two specialists; include a note in the audit scope plan if skipping them.
- **Dependency auditor produces the highest raw finding counts** by far (127 CVEs vs 7 from quality-oracle). Grade heavily influenced by P1 CVE count. Consider whether dev-only packages (vite, vitest) should be graded separately from prod dependencies in future config.
- **The traceability enforcer scope gap (QO-002)** means the enforcer falsely reports "PASSED" when it only covers 12% of requirements. Add `portal/` to the enforcer config as part of TheFixer backlog; note this in the scoping phase of future audits so quality-oracle knows to caveat its coverage number.
- **proxy-addr escalation:** The app has no auth layer, so the IP spoofing risk from proxy-addr is currently latent. TheGuardians still need to verify no Express `trust proxy` misconfiguration exists that would make it immediately exploitable.
- **Cross-reference map** was most useful for QO-003 + QO-001: implementing the search route inside a new `workItemService.ts` resolves both findings simultaneously (service layer + missing route). Highlight this link in the executive summary next time.
- **Grade D criteria:** 19 P1s far exceed the C threshold (max 2). Most P1s are CVEs; after patching all P1 CVEs, the remaining app-level P1 (QO-001) + P2s (QO-002, QO-003, QO-004) would likely yield a B or C. The dependency remediation sprint is the highest-leverage action.
- **No prior audit baseline:** All findings marked NEW. The next audit will be the first one with FIXED/STILL OPEN/REGRESSED deltas — make sure to persist this audit's finding IDs in the learnings file or a findings index so comparison is automatic.
