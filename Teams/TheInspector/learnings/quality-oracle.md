# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

## Learnings

### 2026-12-07 — First Audit Run

#### Spec Namespace Split
The project uses **two separate FR namespace systems** that must both be checked:
- `Specifications/dev-workflow-platform.md` → FR-001..FR-069 (70 requirements, old-style)
- `Plans/self-judging-workflow/requirements.md` → FR-WF-001..FR-WF-013 (13 requirements, active)

The traceability enforcer (`tools/traceability-enforcer.py`) only scans the most-recently-modified `Plans/*/requirements.md`. It **never touches `Specifications/`**. Running the enforcer and seeing "PASSED" is misleading — it only covers 13/83 total requirements.

#### Useful File Paths for Future Audits
- Main spec: `Specifications/dev-workflow-platform.md` (70 FRs)
- Active plan reqs: `Plans/self-judging-workflow/requirements.md` (13 FRs)
- Enforcer: `tools/traceability-enforcer.py` (scope: Plans only)
- Backend routes with direct store access: `Source/Backend/src/routes/workItems.ts`, `workflow.ts`, `intake.ts`
- Duplicate test files: `Source/Frontend/tests/WorkItemDetailPage.test.tsx` vs `Source/Frontend/tests/pages/WorkItemDetailPage.test.tsx` (same for WorkItemListPage)
- Untested components: `StatusBadge.tsx`, `PriorityBadge.tsx`, `TypeBadge.tsx`, `Layout.tsx`

#### Pattern Violations Found
1. Direct store calls from route handlers — `workItems.ts`, `workflow.ts`, `intake.ts` all bypass service layer
2. Business logic (state transition validation) lives inside `workflow.ts` route handler (374 lines)
3. Silent error suppression in `Source/Frontend/src/api/client.ts:26` — `.catch(() => ({}))`
4. `eslint-disable-next-line react-hooks/exhaustive-deps` with no justification comment in 2 files

#### Spec Coverage Trend
- FR-WF-* (active plan): 13/13 = **100%** ✅
- FR-001..FR-069 (main spec): 0/70 = **0%** ❌
- Overall: 13/83 = **15.7%**

#### Architecture Violation — Service Layer Bypass
The CLAUDE.md rule "No direct DB calls from route handlers — use the service layer" is violated in 3 route files. The store IS the in-memory data layer; calling it from routes without a service intermediary is an architecture violation.
