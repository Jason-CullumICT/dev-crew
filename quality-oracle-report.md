## Quality Oracle Audit — 2026-12-01 · Grade: **C**

---

### Spec Coverage: 96.6%
29 FRs in scope for `Source/` (FR-WF-001…013 + FR-dependency-*), 28 effectively implemented. The traceability enforcer reports a green pass but masks two structural gaps (see QO-002, QO-004).

---

### QO-001 · P1 · `GET /api/search` route is unwired — DependencyPicker typeahead broken
**File:** `Source/Backend/src/app.ts` (route missing) | `Source/Backend/tests/routes/search.test.ts:3`

The backend test file explicitly documents this: *"the GET /api/search endpoint is NOT wired into app.ts — these tests will FAIL until the route is implemented."* The frontend `DependencyPicker` calls `searchItems()` → `GET /search` → 404 in production. Users cannot search for dependencies to add to any work item. **[Route → TheFixer]**

---

### QO-002 · P2 · Traceability enforcer blindspot — only validates the most-recently-modified plan; `portal/` never scanned
**File:** `tools/traceability-enforcer.py:35,70`

The enforcer picks one `requirements.md` by mtime and hardcodes `source_dirs = ["Source", "E2E"]`. The `portal/` app (~1,073 Verifies comments, 77 spec FRs from `Specifications/dev-workflow-platform.md`) is **never** checked. If another plan file is touched, enforcement silently shifts. The CI gate appears green but validates only ~27% of all defined FRs across the project.

---

### QO-003 · P2 · `pending_dependencies` WorkItemStatus never added — FR-dependency-dispatch-gating partially implemented
**File:** `Source/Shared/types/workflow.ts:5` (enum) | `Source/Backend/src/routes/workflow.ts:231`

Spec requires: *"transition to `approved` → if unresolved blockers → set status to `pending_dependencies` instead."* Implementation deviates: blocks at **dispatch time** with HTTP 400, never sets `pending_dependencies`. `WorkItemStatus` enum has no `PendingDependencies` member. The cascade `onItemResolved()` only auto-dispatches items already in `Approved` status — items that never reached `Approved` due to the gate are stranded. Traceability comment at line 213 claims to verify this FR but the transitions table has no `pending_dependencies` entry.

---

### QO-004 · P2 · Specification files carry no FR IDs — traceability anchors live only in Plans (inverts "specs are source of truth")
**File:** `Specifications/workflow-engine.md` (no FR-WF-* IDs) | `Plans/self-judging-workflow/requirements.md` (source of FR-WF-001…013)

CLAUDE.md rule: *"Specs are source of truth — implementation traces to specs, never the other way around."* All FR-WF-* IDs used in source `// Verifies:` comments exist only in a Plan file. `Specifications/workflow-engine.md` is prose with no requirement IDs. Deleting or superseding the Plan breaks all traceability anchors.

---

### QO-005 · P3 · Duplicate test files for `WorkItemDetailPage` and `WorkItemListPage`
Both `Source/Frontend/tests/WorkItemDetailPage.test.tsx` (368 lines) **and** `Source/Frontend/tests/pages/WorkItemDetailPage.test.tsx` (393 lines) exist simultaneously. Same for WorkItemListPage (286 vs. 262 lines). Both run in CI. The diverged sizes indicate independent evolution — a maintenance hazard on every component change.

---

### QO-006 · P3 · Silent `.catch(() => ({}))` in `api/client.ts` not documented
**File:** `Source/Frontend/src/api/client.ts:26`

Swallows JSON parse errors with no inline explanation. Violates *"every catch block must either re-throw, log with full context, or explicitly document why the error is intentionally suppressed."* Fix: add one-line comment explaining the fallback intent.

---

### QO-007 · P3 · `eslint-disable-next-line react-hooks/exhaustive-deps` without rationale (×2)
**Files:** `Source/Frontend/src/hooks/useWorkItems.ts:63` | `Source/Frontend/src/components/DependencyPicker.tsx:82`

Bare suppression comments with no explanation. Future maintainers cannot distinguish intentional from inadvertent. Fix: append rationale to each comment.

---

Findings written to `Teams/TheInspector/findings/audit-2026-12-01-C.md`. Learnings updated at `Teams/TheInspector/learnings/quality-oracle.md`.
