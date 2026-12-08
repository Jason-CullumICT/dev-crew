---

## Quality Oracle Findings

### Spec Coverage Summary

| Requirement Set | Count | Traced to Source | Enforced by Tool | Status |
|----------------|-------|-----------------|-----------------|--------|
| FR-WF-001–013 (workflow engine) | 13 | 13 (100%) | ✅ Yes | PASS |
| FR-dependency-* in Source/ | 15 | 14 (~93%) | ❌ No | PARTIAL |
| FR-dependency-* in portal/ | 15 | 12 (80%) | ❌ No | GAPS |
| FR-TMP-001–010 (tiered-merge-pipeline) | 10 | 10 (in platform/) | ❌ No | PASS but blind |
| FR-001–069 (dev-workflow-platform) | 69 | Unknown | ❌ No | UNAUDITED |

**Overall enforced coverage: 13 / 107+ requirements = ~12%**

---

### QO-001: Traceability Enforcer Only Covers One Plan at a Time
- **Severity:** P2
- **Category:** spec-drift / tooling
- **File:** `tools/traceability-enforcer.py:49-57`
- **Detail:** The enforcer uses `max(req_files, key=os.path.getmtime)` — it auto-selects the **single most recently modified** `requirements.md`. Today it ran against `Plans/self-judging-workflow/requirements.md` (13 FRs) and ignored all other plans. `FR-dependency-*`, `FR-001–069`, `FR-TMP-*`, and several other plans are **never enforced**. The enforcer reports PASS while 94+ requirements go unchecked.
- **Recommendation:** Extend the enforcer to scan all `Plans/*/requirements.md` files and union their FR IDs, or add a `--all-plans` flag; update CI to call it once per plan or once globally.
- **Cross-ref:** TheFixer for tooling fix

---

### QO-002: `dependencyCheckDuration` Histogram Missing from Source/Backend Metrics
- **Severity:** P2
- **Category:** spec-drift
- **File:** `Source/Backend/src/metrics.ts:1`
- **Detail:** `FR-dependency-metrics` requires 4 Prometheus metrics: `dependencyOperations` counter, `dispatchGatingEvents` counter, `dependencyCheckDuration` Histogram, and `cycleDetectionEvents` counter. `Source/Backend/src/metrics.ts` has the 3 counters but **no histogram**. The file even carries `// Verifies: FR-dependency-metrics` traceability comments, creating a false sense of compliance. (The `portal/Backend/src/metrics.ts` correctly implements all 4.) The spec acceptance criterion states "All 4 metrics visible at `GET /metrics`; labels correct."
- **Recommendation:** Add a `dependencyCheckDuration` Histogram to `Source/Backend/src/metrics.ts`; instrument `Source/Backend/src/services/dependency.ts` readiness/cascade checks (following the pattern in `portal/Backend/src/services/dependencyService.ts:147,209`).
- **Cross-ref:** TheFixer → backend-coder

---

### QO-003: FR-dependency-api-types — `as any` Cast in Portal DependencyPicker
- **Severity:** P2
- **Category:** spec-drift / type-safety
- **File:** `portal/Frontend/src/components/shared/DependencyPicker.tsx:291-293`
- **Detail:** `FR-dependency-api-types` requires `UpdateBugInput` and `UpdateFeatureRequestInput` to include `blocked_by?: string[]` so PATCH calls are type-safe end-to-end with no `as any` casts. The plan delta confirms: `portal/Shared/api.ts` does NOT have this field, so the picker uses `as any` workaround. TypeScript cannot catch incorrect PATCH payloads.
- **Recommendation:** Add `blocked_by?: string[]` to `UpdateBugInput` and `UpdateFeatureRequestInput` in `portal/Shared/api.ts`; remove `as any` on lines 291-293 of DependencyPicker.tsx.
- **Cross-ref:** TheFixer → api-contract / backend-coder

---

### QO-004: FR-dependency-seed Missing in Portal Backend
- **Severity:** P2
- **Category:** spec-drift / incomplete-implementation
- **File:** `portal/Backend/src/database/` (missing `seed.ts`)
- **Detail:** `FR-dependency-seed` requires an idempotent seeding function that creates 8 known dependency relationships on startup (BUG-0010 blocked by 5 bugs; FR-0004, FR-0005, FR-0007 blocked by FRs). No `seed.ts` exists in `portal/Backend/src/database/`. The plan delta confirmed this as "❌ Missing." The acceptance criterion — "`GET /api/bugs/BUG-0010` returns 5 items in `blocked_by`" — cannot be met.
- **Recommendation:** Create `portal/Backend/src/database/seed.ts` per the plan spec; wire into startup.
- **Cross-ref:** TheFixer → backend-coder

---

### QO-005: FR-dependency-frontend-tests Missing in Portal
- **Severity:** P2
- **Category:** untested
- **File:** `portal/Frontend/tests/` (missing `DependencySection.test.tsx`, `BlockedBadge.test.tsx`)
- **Detail:** `FR-dependency-frontend-tests` requires two test files. `portal/Frontend/tests/DependencySection.test.tsx` and `portal/Frontend/tests/BlockedBadge.test.tsx` do not exist. Only `DependencyPicker.test.tsx` exists. The `DependencySection` and `BlockedBadge` components are therefore untested in the portal app.
- **Recommendation:** Create the two missing test files per the plan spec (`portal/Frontend/tests/DependencySection.test.tsx`, `portal/Frontend/tests/BlockedBadge.test.tsx`) with `// Verifies: FR-dependency-section` and `FR-dependency-blocked-badge` comments respectively.
- **Cross-ref:** TheFixer → frontend-coder

---

### QO-006: Duplicate Test Files in Source/Frontend
- **Severity:** P3
- **Category:** test-coverage / maintenance
- **File:** `Source/Frontend/tests/WorkItemDetailPage.test.tsx` and `Source/Frontend/tests/pages/WorkItemDetailPage.test.tsx`
- **Detail:** Two near-identical test files exist for the same component (FR-WF-011):
  - `tests/WorkItemDetailPage.test.tsx` — 368 lines
  - `tests/pages/WorkItemDetailPage.test.tsx` — 393 lines
  Similarly for `WorkItemListPage.test.tsx` (286 lines) vs `tests/pages/WorkItemListPage.test.tsx` (262 lines). Both versions run on `npm test`, inflating pass counts and creating two maintenance targets. If one drifts, the other may mask failures.
- **Recommendation:** Consolidate to `tests/pages/` (which appears more comprehensive); delete the top-level duplicates.
- **Cross-ref:** TheFixer → frontend-coder

---

### QO-007: `eslint-disable` Comments Suppressing Dependency Array Warnings
- **Severity:** P3
- **Category:** pattern-violation
- **File:** `Source/Frontend/src/hooks/useWorkItems.ts:63`, `Source/Frontend/src/components/DependencyPicker.tsx:82`
- **Detail:** Two recently-modified files suppress `react-hooks/exhaustive-deps` lint warnings. CLAUDE.md architecture rules prohibit suppressing linting rules without explicit documentation. These suppressions may mask stale-closure bugs where effect dependencies are genuinely missing.
- **Recommendation:** Audit both suppressions; either add the missing deps correctly or add a detailed inline comment explaining why suppression is intentional (e.g., truly intentional one-time effect).

---

### QO-008: FR-TMP-* Requirements Not Reachable by Traceability Enforcer
- **Severity:** P3
- **Category:** spec-drift / tooling
- **File:** `Specifications/tiered-merge-pipeline.md`, `tools/traceability-enforcer.py`
- **Detail:** 10 requirements (FR-TMP-001–010) are implemented in `platform/orchestrator/` with `// Verifies: FR-TMP-*` comments. However, `platform/` is listed in `inspector.config.yml` exclude patterns and is not a scan dir. The enforcer can never verify these FRs. The traceability links exist in the code but can never be validated by tooling.
- **Recommendation:** Either add `platform/orchestrator/` as a scan dir (with appropriate exclude patterns), or note in the enforcer config that platform/ is exempt with an explanation.

---

### JSON Summary

```json
{
  "audit_date": "2026-12-08",
  "spec_coverage": {
    "enforced_requirements": 13,
    "total_requirements_across_all_plans": "107+",
    "enforced_coverage_pct": 12,
    "note": "Enforcer only checks one plan (self-judging-workflow) at a time"
  },
  "findings": [
    {"id": "QO-001", "severity": "P2", "category": "tooling", "title": "Enforcer covers only 1 of 6+ plans"},
    {"id": "QO-002", "severity": "P2", "category": "spec-drift", "title": "dependencyCheckDuration histogram missing from Source/Backend"},
    {"id": "QO-003", "severity": "P2", "category": "type-safety", "title": "as any cast in portal DependencyPicker — FR-dependency-api-types open"},
    {"id": "QO-004", "severity": "P2", "category": "incomplete", "title": "FR-dependency-seed not implemented in portal/Backend"},
    {"id": "QO-005", "severity": "P2", "category": "untested", "title": "DependencySection and BlockedBadge portal tests missing"},
    {"id": "QO-006", "severity": "P3", "category": "maintenance", "title": "Duplicate test files in Source/Frontend/tests/"},
    {"id": "QO-007", "severity": "P3", "category": "pattern-violation", "title": "eslint-disable suppressing react-hooks/exhaustive-deps in 2 files"},
    {"id": "QO-008", "severity": "P3", "category": "tooling", "title": "platform/ excluded from traceability scan; FR-TMP-* unenforceable"}
  ],
  "grade": "C",
  "grade_rationale": "0 P1s, 4 P2s — fits grade C per grading config (max_p2:15, min_spec_coverage:40); spec coverage is well below 40% when all plans considered"
}
```

---

**Grade: C**

The core workflow engine (`Source/`) is well-traced and all 13 FR-WF-* requirements pass the enforcer. However, the enforcer's single-plan limitation means 94+ requirements across other plans go unvalidated. Four P2 findings remain open in the portal app from a prior implementation delta that was never fully closed (`FR-dependency-api-types`, `FR-dependency-seed`, `FR-dependency-frontend-tests`, and the missing histogram metric in Source/). Route to **TheFixer** for the portal gaps (QO-003–005) and to the solo session for the tooling fix (QO-001).
