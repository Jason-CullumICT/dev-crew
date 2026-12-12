---

## Quality Oracle Findings

### Spec Coverage Summary

| Spec Domain | FRs Defined | FRs Traced in Source/ | Coverage |
|-------------|-------------|----------------------|----------|
| `workflow-engine.md` / `Plans/self-judging-workflow` | 13 (FR-WF-001–013) | 13 | **100%** ✅ |
| `Plans/dependency-linking` (FR-dependency-*) | 16 | 15 (search unwired) | **94%** ⚠️ |
| `Specifications/dev-workflow-platform.md` (FR-001–069) | 74 | 0 | **0%** (portal/ scope, not Source/) |

> **Context:** This repo has two separate apps. `Source/` implements the workflow-engine. `portal/` implements the dev-workflow-platform. The 0% coverage for FR-001–069 in Source/ is by design — those FRs target `portal/`. The inspector config scopes Source/ only. All findings below are within that scope.

---

### QO-001: `GET /api/search` not registered in Express app — DependencyPicker is broken
- **Severity:** P1
- **Category:** spec-drift / untested
- **File:** `Source/Backend/src/app.ts:22–31`
- **Detail:** `FR-dependency-search` requires `GET /api/search`. The route handler exists in `Source/Backend/src/routes/workflow.ts` (lines 354+), and `Source/Frontend/src/api/client.ts` calls `/search` from the `DependencyPicker`. However, **no `app.use('/api/search', …)` or equivalent is registered in `app.ts`**. The test file `Source/Backend/tests/routes/search.test.ts` even self-documents this: *"As of this review cycle the GET /api/search endpoint is NOT wired into app.ts. These tests … will FAIL until the route is implemented."* Users who open the DependencyPicker modal in the frontend get a 404 on every search.
- **Recommendation:** Add `import searchRouter from './routes/search'` (or wire the existing handler) to `app.ts` with `app.use('/api/search', searchRouter)`. Re-run `npm test` to confirm the 6 tests in `search.test.ts` pass.
- **Cross-ref:** TheFixer should own this — it is a one-line registration gap.

---

### QO-002: Route handlers import store directly — service-layer architecture rule violated
- **Severity:** P2
- **Category:** architecture-violation
- **File:** `Source/Backend/src/routes/workItems.ts:12`, `Source/Backend/src/routes/workflow.ts:15`
- **Detail:** CLAUDE.md explicitly states: *"No direct DB calls from route handlers — use the service layer."* Both `workItems.ts` and `workflow.ts` import and call `workItemStore` directly (`store.createWorkItem`, `store.findById`, `store.updateWorkItem`, `store.softDelete`). Business logic (pagination, field validation, change tracking) is embedded in route handlers rather than delegated to a service. This couples routing to persistence and makes the logic untestable in isolation.
- **Recommendation:** Introduce a `WorkItemService` that wraps store calls. Route handlers should call service methods only. Services in `services/` already exist (assessment, router, dashboard, dependency, changeHistory) — the CRUD path is the missing piece.
- **Cross-ref:** TheFixer for extraction, TheATeam if refactor scope requires coordination.

---

### QO-003: Traceability enforcer has a blind spot — only checks active plan, not all specs
- **Severity:** P2
- **Category:** spec-drift
- **File:** `tools/traceability-enforcer.py` / `Plans/dependency-linking/requirements.md`
- **Detail:** The enforcer picks the **most recently modified** `Plans/*/requirements.md`. It currently targets `self-judging-workflow/requirements.md` (FR-WF-001–013) and passes. But `Plans/dependency-linking/requirements.md` (16 FR-dependency-* IDs) is **not automatically checked**. The enforcer would need to be run with `--plan dependency-linking` to surface those gaps. As a result, `FR-dependency-search` (unwired — see QO-001) passes the default gate silently.
- **Recommendation:** Either configure the enforcer to check all plans (or add a CI step per plan), or update the verification gate in CLAUDE.md to run `python3 tools/traceability-enforcer.py --plan dependency-linking` explicitly.

---

### QO-004 (Portal): `blocked_by` missing from `UpdateBugInput` / `UpdateFeatureRequestInput`
- **Severity:** P2
- **Category:** spec-drift
- **File:** `portal/Shared/api.ts:32–45`, `portal/Shared/api.ts:59–70`
- **Detail:** `FR-dependency-api-types` requires `blocked_by?: string[]` in both `UpdateBugInput` and `UpdateFeatureRequestInput`. Neither interface contains this field. The plan delta (`Plans/dependency-linking/requirements.md`) confirms: **"❌ Missing — UpdateBugInput and UpdateFeatureRequestInput lack `blocked_by`; frontend uses `as any` cast."** This means every PATCH call from `DependencyPicker` saves dependencies via an untyped cast.
- **Recommendation:** Add `blocked_by?: string[]` to both interfaces in `portal/Shared/api.ts`. Remove `as any` casts from `portal/Frontend/src/components/shared/DependencyPicker.tsx`.

---

### QO-005 (Portal): Dependency seed data missing — FR-dependency-seed unimplemented
- **Severity:** P2
- **Category:** spec-drift
- **File:** `portal/Backend/src/database/` (no `seed.ts` exists)
- **Detail:** `FR-dependency-seed` requires an idempotent seed that creates known dependency relationships on startup (BUG-0010 blocked by 5 bugs; FR-0004, FR-0005, FR-0007 blocked by named FRs). No `seed.ts` exists in `portal/Backend/src/database/`. The plan delta confirms: **"❌ Missing."** Without this, the dependency tracking feature starts with no example data, making the portal UI appear empty on a fresh deployment.
- **Recommendation:** Implement `portal/Backend/src/database/seed.ts` with idempotent insert logic. Call it from the server startup sequence after base seed data exists.

---

### QO-006 (Portal): `DependencySection.test.tsx` and `BlockedBadge.test.tsx` missing
- **Severity:** P2
- **Category:** untested
- **File:** `portal/Frontend/tests/` (DependencySection.test.tsx absent, BlockedBadge.test.tsx absent)
- **Detail:** `FR-dependency-frontend-tests` requires test files for both `DependencySection` and `BlockedBadge`. Only `DependencyPicker.test.tsx` exists. The components themselves exist (`portal/Frontend/src/components/shared/DependencySection.tsx`, `BlockedBadge.tsx`) but are untested. The plan delta confirms both as missing.
- **Recommendation:** Create both test files in `portal/Frontend/tests/`. Each test should carry `// Verifies: FR-dependency-section` or `FR-dependency-blocked-badge` comments per the architecture rules.

---

### QO-007: Dual-logger architecture creates import inconsistency
- **Severity:** P3
- **Category:** architecture-violation
- **File:** `Source/Backend/src/utils/logger.ts` and `Source/Backend/src/logger.ts`
- **Detail:** Two logger files coexist. `src/utils/logger.ts` is the actual implementation; `src/logger.ts` is a compatibility re-export wrapper created because "Backend-coder-2's workflow routes import `logger` as default." The store uses `utils/logger` directly while all routes use the wrapper. This creates two import paths for the same logger, adding confusion and a maintenance burden.
- **Recommendation:** Standardize on a single import path. Either promote `src/logger.ts` to the canonical entry and have `utils/logger.ts` import from it, or update all route imports to use `utils/logger` directly and delete the wrapper.

---

### QO-008: `eslint-disable-next-line react-hooks/exhaustive-deps` suppressed in two files
- **Severity:** P3  
- **Category:** pattern-violation
- **File:** `Source/Frontend/src/hooks/useWorkItems.ts:63`, `Source/Frontend/src/components/DependencyPicker.tsx:82`
- **Detail:** Two suppressed exhaustive-deps warnings. These can mask stale closure bugs — especially in `useWorkItems.ts` where the dependency array omits `filters.status` and siblings (the hook re-fetches on those changes but the `useEffect` closure may hold stale references). The `DependencyPicker.tsx` suppression similarly bypasses the hook linter for the `selectedIdSet` / `blocksIdSet` comparison.
- **Recommendation:** Audit each suppressed line. Use `useCallback` with correct deps or restructure to avoid the suppression. If intentional, document why the dependency is safe to omit.

---

### JSON Summary

```json
{
  "audit_date": "2026-12-12",
  "spec_coverage": {
    "workflow_engine_FRs": { "total": 13, "traced": 13, "pct": 100 },
    "dependency_FRs": { "total": 16, "traced": 15, "pct": 94 },
    "dev_workflow_platform_FRs": { "total": 74, "traced": 0, "pct": 0, "note": "targets portal/ not Source/" }
  },
  "enforcer_result": "PASSED (FR-WF-001–013 only)",
  "findings": [
    { "id": "QO-001", "severity": "P1", "category": "spec-drift", "title": "GET /api/search not wired into app.ts — DependencyPicker broken" },
    { "id": "QO-002", "severity": "P2", "category": "architecture-violation", "title": "Route handlers bypass service layer — direct store access" },
    { "id": "QO-003", "severity": "P2", "category": "spec-drift", "title": "Traceability enforcer blind spot — dependency plan not auto-checked" },
    { "id": "QO-004", "severity": "P2", "category": "spec-drift", "title": "Portal: blocked_by missing from UpdateBugInput/UpdateFeatureRequestInput" },
    { "id": "QO-005", "severity": "P2", "category": "spec-drift", "title": "Portal: FR-dependency-seed unimplemented — no seed.ts" },
    { "id": "QO-006", "severity": "P2", "category": "untested", "title": "Portal: DependencySection.test.tsx and BlockedBadge.test.tsx missing" },
    { "id": "QO-007", "severity": "P3", "category": "architecture-violation", "title": "Dual-logger architecture — two import paths for same logger" },
    { "id": "QO-008", "severity": "P3", "category": "pattern-violation", "title": "eslint-disable-next-line react-hooks/exhaustive-deps in 2 files" }
  ],
  "p1_count": 1,
  "p2_count": 5,
  "p3_count": 2,
  "grade": "C",
  "grade_rationale": "1 P1 (broken feature endpoint), 5 P2s including architecture rule violation and spec drift. Grade C per grading config (max_p1: 2, max_p2: 15)."
}
```

---

**Grade: C**  
1 P1 (live feature breakage — DependencyPicker search is a 404), 5 P2s (architecture violation, spec gaps in both apps, missing tests). The workflow engine core (FR-WF-001–013) is clean at 100% traceability. The service-layer bypass and the unwired search route are the highest-priority fixes.
