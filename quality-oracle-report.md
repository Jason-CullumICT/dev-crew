---

## Quality Oracle Findings

### Spec Coverage: 100% (enforcer scope) / ~15% (full spec inventory)

The official traceability enforcer targets `Plans/self-judging-workflow/requirements.md` → **13 FRs, all 13 traced** ✅

However, `Specifications/dev-workflow-platform.md` defines **87 additional FRs** (FR-001–FR-087) for a completely different product (Express+SQLite feature-request/bug/dev-cycle system). **0 of these appear anywhere in `Source/`.**

---

### QO-001: Ghost Spec — dev-workflow-platform.md defines 87 FRs with zero source coverage

- **Severity:** P2
- **Category:** spec-drift
- **File:** `Specifications/dev-workflow-platform.md:341`
- **Detail:** This file defines FR-001 through FR-087 for a SQLite-backed feature-request/bug-report/dev-cycle application (completely different domain from the in-memory Self-Judging Workflow Engine in `Source/`). The traceability enforcer never targets this file — the gap is invisible to the official gate. There are two possibilities: (a) this spec describes future work not yet started, or (b) it was written for a different codebase and is now stale. Either way it creates confusion about what `Source/` is supposed to implement.
- **Recommendation:** Add a header to `dev-workflow-platform.md` marking it as `[FUTURE/DEFERRED]` or `[ARCHIVED — different product]`, or extend the traceability enforcer to scan this file and explicitly track 0% coverage. If it describes future work, create a tracking entry in `Plans/`.
- **Cross-ref:** TheATeam (if implementation is intended)

---

### QO-002: FR-dependency-search — search route exists as tests but is NOT wired into app.ts

- **Severity:** P2
- **Category:** spec-drift / untested
- **File:** `Source/Backend/src/app.ts:1` / `Source/Backend/tests/routes/search.test.ts:1`
- **Detail:** `GET /api/search` is specified in `Plans/dependency-linking/requirements.md` as `FR-dependency-search`. The test file explicitly notes: *"NOTE: As of this review cycle the GET /api/search endpoint is NOT wired into Source/Backend/src/app.ts. These tests document the expected contract and will FAIL until the route is implemented."* No `search.ts` route file exists in `Source/Backend/src/routes/`. The dependency picker typeahead in the frontend (`DependencyPicker.tsx`) calls this endpoint and will fail at runtime.
- **Recommendation:** Implement `Source/Backend/src/routes/search.ts` and wire it in `app.ts` via `app.use('/api/search', searchRouter)`. The test contract is already specified.
- **Cross-ref:** TheFixer (implementation gap)

---

### QO-003: Architecture violation — route handlers import directly from workItemStore (bypasses service layer)

- **Severity:** P2
- **Category:** architecture-violation
- **File:** `Source/Backend/src/routes/workItems.ts:12`, `workflow.ts:15`, `intake.ts:4`
- **Detail:** Three route files import `* as store from '../store/workItemStore'` directly. CLAUDE.md rule: *"No direct DB calls from route handlers — use the service layer."* The in-memory store is the data-access layer. Routes should go through services (like `assessment.ts`, `router.ts`, `dependency.ts` do correctly). The pattern is inconsistent within the same codebase.
- **Recommendation:** Create a `workItemService.ts` that wraps the store CRUD operations; update `workItems.ts`, `workflow.ts`, and `intake.ts` to import from the service rather than the store directly.
- **Cross-ref:** TheFixer (refactor)

---

### QO-004: Silent error swallow in api/client.ts catch block

- **Severity:** P2
- **Category:** pattern-violation
- **File:** `Source/Frontend/src/api/client.ts:26`
- **Detail:** `const body = await response.json().catch(() => ({}))` silently swallows JSON parse errors, returning an empty object. If the server returns a non-JSON error body, the catch produces `{}`, then `body.message` is `undefined`, and the thrown error becomes `"Request failed: <status>"` — losing the actual server error text. CLAUDE.md rule: *"Never swallow errors silently — every catch block must either re-throw, log with full context, or explicitly document why the error is intentionally suppressed."*
- **Recommendation:** Add a comment documenting the intentional suppression: `// Server may return non-JSON on 5xx; fall back to empty to let status code drive the error message.` Or log it: `catch((e) => { console.error('Non-JSON error body', e); return {}; })` (using the logger abstraction in a frontend context).

---

### QO-005: Duplicate test files for WorkItemDetailPage and WorkItemListPage

- **Severity:** P3
- **Category:** test-coverage
- **File:** `Source/Frontend/tests/WorkItemDetailPage.test.tsx` + `Source/Frontend/tests/pages/WorkItemDetailPage.test.tsx`
- **Detail:** Two parallel test files exist for both `WorkItemDetailPage` and `WorkItemListPage` — one at `tests/` root and one under `tests/pages/`. They cover overlapping scenarios (both `Verifies: FR-WF-011`). This creates maintenance burden: a change to the page requires updating two sets of tests, and coverage data is split across files. The `tests/pages/` versions appear to be newer/more comprehensive (use `within`, import more types).
- **Recommendation:** Consolidate into the `tests/pages/` versions. Remove `tests/WorkItemDetailPage.test.tsx` and `tests/WorkItemListPage.test.tsx` once their unique cases are merged.

---

### QO-006: eslint-disable-next-line in two production hook/component files

- **Severity:** P3
- **Category:** pattern-violation
- **File:** `Source/Frontend/src/hooks/useWorkItems.ts:63`, `Source/Frontend/src/components/DependencyPicker.tsx:82`
- **Detail:** Both files suppress `react-hooks/exhaustive-deps` with inline `eslint-disable-next-line`. CLAUDE.md lists this as a code pattern to flag. While these suppressions are common for intentional stale-closure patterns, they should have documented explanations for why the dep is intentionally omitted — right now neither comment explains the rationale.
- **Recommendation:** Add a comment above each suppression explaining the deliberate dep exclusion (e.g., `// fetchData is stable across renders — intentionally omitting to avoid re-fetch on unrelated state changes`).

---

### QO-007: FR-dependency-api-types — marked ❌ Missing in plan status table

- **Severity:** P3
- **Category:** spec-drift
- **File:** `Plans/dependency-linking/requirements.md:39`
- **Detail:** The dependency-linking plan status table marks `FR-dependency-api-types` as *"❌ Missing — UpdateBugInput and UpdateFeatureRequestInput lack blocked_by; frontend uses as any cast."* However, the current `Source/` codebase implements the Workflow Engine (not the portal/bugs/feature-requests system described in that plan). The plan status table was written for a different codebase path (`portal/`). Needs re-verification for the current `Source/` scope.
- **Recommendation:** Verify whether `FR-dependency-api-types` applies to the current `Source/Shared/types/workflow.ts` implementation. If it does, check for `as any` casts in `DependencyPicker.tsx`. If the plan status table is stale (references old `portal/` path), annotate it accordingly.

---

### QO-008: Traceability enforcer scope is too narrow — doesn't cover dependency-linking FRs

- **Severity:** P3
- **Category:** spec-drift
- **File:** `tools/traceability-enforcer.py` (targets `Plans/self-judging-workflow/requirements.md`)
- **Detail:** The enforcer validates only 13 FRs (FR-WF-001–013). It does not check the 16 `FR-dependency-*` requirements from `Plans/dependency-linking/requirements.md`. This means the failing search route (`QO-002`) and any other dependency-linking gaps pass the gate silently.
- **Recommendation:** Extend the enforcer to also scan `Plans/dependency-linking/requirements.md`, or add a second enforcer invocation targeting that file. The failing search test already documents the gap, but it won't surface as a gate failure.

---

### JSON Summary

```json
{
  "audit_date": "2026-12-14",
  "spec_coverage": {
    "enforcer_scope_pct": 100,
    "enforcer_scope_frids": 13,
    "total_spec_frids": 116,
    "source_traced_frids": 29,
    "broad_coverage_pct": 25,
    "ghost_spec_frids": 87
  },
  "findings": [
    {"id": "QO-001", "severity": "P2", "category": "spec-drift", "title": "dev-workflow-platform.md defines 87 unimplemented FRs"},
    {"id": "QO-002", "severity": "P2", "category": "spec-drift", "title": "FR-dependency-search route not wired — tests will fail"},
    {"id": "QO-003", "severity": "P2", "category": "architecture-violation", "title": "3 route files bypass service layer, import store directly"},
    {"id": "QO-004", "severity": "P2", "category": "pattern-violation", "title": "Silent error swallow in api/client.ts catch"},
    {"id": "QO-005", "severity": "P3", "category": "test-coverage", "title": "Duplicate test files for WorkItemDetailPage and WorkItemListPage"},
    {"id": "QO-006", "severity": "P3", "category": "pattern-violation", "title": "eslint-disable-next-line without rationale in 2 files"},
    {"id": "QO-007", "severity": "P3", "category": "spec-drift", "title": "FR-dependency-api-types plan status table stale/unverified"},
    {"id": "QO-008", "severity": "P3", "category": "spec-drift", "title": "Traceability enforcer doesn't cover FR-dependency-* IDs"}
  ],
  "grade": "B",
  "gate_passes": ["python3 tools/traceability-enforcer.py → PASSED (13/13 FR-WF-* covered)"],
  "gate_fails": ["search.test.ts will fail — route not wired"],
  "escalations": []
}
```

---

**Grade: B** — 0 P1s, 4 P2s, 4 P3s. The implemented system (FR-WF-001–013 + dependency linking) is well-traced and observability is in place. The two dominant issues are the unimplemented search route (runtime breakage for `DependencyPicker`) and the route-layer/service-layer bypass. The ghost spec (`dev-workflow-platform.md`) inflates the apparent drift but doesn't affect runtime behavior.
