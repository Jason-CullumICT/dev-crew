## Quality Oracle Audit — 2026-12-17

**Grade: B** (0 P1 · 3 P2 · 3 P3 · 1 P4)

---

### Spec Coverage

| Scope | FRs Defined | Traced | Coverage |
|-------|------------|--------|----------|
| Plans/self-judging-workflow (`Source/`) | 13 | 13 | **100%** ✅ |
| Plans/dependency-linking (`Source/`) | 16 | 15 | **94%** (1 open) |
| Plans/dev-workflow-platform (`portal/`) | 32 | 32 | **100%** in portal ⚠ invisible to enforcer |

**Overall: ~97%** of actively-planned requirements are traced.

---

### Findings

#### QO-001 · P2 · tool-misconfiguration  
**Traceability enforcer blind to `portal/` — false failures on platform plan**  
`traceability-enforcer.py` hardcodes `source_dirs = ["Source", "E2E"]`. The `portal/` app contains 1,074 `Verifies:` comments covering FR-001 through FR-095+. Running the enforcer against `Plans/dev-workflow-platform` reports 34 FRs as `[MISSING]` — all false positives. The CI gate cannot validate the portal app at all.  
*Fix: add `"portal"` to `source_dirs` in the enforcer.*

#### QO-002 · P2 · architecture-violation  
**Route handlers call the data store directly (3 files, 20+ call sites)**  
`workflow.ts`, `workItems.ts`, and `intake.ts` all import `* as store from '../store/workItemStore'` and call `findById`, `updateWorkItem`, `createWorkItem`, `softDelete` directly. CLAUDE.md rule: *"No direct DB calls from route handlers — use the service layer."* The most critical state-machine transitions (approve, reject, dispatch) update the store inline with no service wrapper — no single place to enforce invariants.  
*Fix: extract `approveWorkItem`, `rejectWorkItem`, `dispatchWorkItem` service functions.*

#### QO-003 · P2 · spec-drift  
**FR-dependency-seed unimplemented**  
`Plans/dependency-linking/requirements.md` requires an idempotent `portal/Backend/src/database/seed.ts` that inserts 9 known dependency relationships. No such file exists anywhere. The requirements status table correctly marks it `❌ Missing`.  
*Fix: implement seed.ts in portal/Backend/src/database/.*

#### QO-004 · P3 · doc-stale  
**Dependency-linking requirements status table shows 2 false negatives**  
FR-dependency-api-types and FR-dependency-frontend-tests are marked `❌ Missing` but both are implemented and traced in `Source/` (not the original `portal/` target). The table was written against `portal/` paths and was never updated.

#### QO-005 · P3 · tool-misconfiguration  
**Config traceability regex `FR-\d+` mismatches actual `FR-WF-*` / `FR-dependency-*` patterns**  
`inspector.config.yml` line 36 sets `traceability: "FR-\\d+"`. The Source/ app uses `FR-WF-\d+` and `FR-dependency-\w+`. Any grep/scan using the config regex against `Source/` returns zero matches, incorrectly implying zero coverage.  
*Fix: change pattern to `FR-[A-Z0-9-]+`.*

#### QO-006 · P3 · pattern-violation  
**Two `eslint-disable-next-line react-hooks/exhaustive-deps` suppressions in production code**  
`useWorkItems.ts:63` and `DependencyPicker.tsx:82` suppress the React hook exhaustive-deps rule without explanation, risking stale-closure bugs.

#### QO-007 · P4 · test-coverage  
**E2E `npm test` command exits 1 with no tests run**  
`Source/E2E/package.json` test script is `echo "Error: no test specified" && exit 1`. The `npm test --workspaces` verification gate will fail here even though Playwright configs exist.

---

Report saved: `Teams/TheInspector/findings/audit-2026-12-17-quality-oracle.md`  
Learnings updated: `Teams/TheInspector/learnings/quality-oracle.md`
