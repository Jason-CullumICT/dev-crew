---

## Quality Oracle Findings — 2026-12-10

### Spec Coverage

| Scope | Requirements | Traced | Coverage |
|-------|-------------|--------|----------|
| Self-judging-workflow (FR-WF-*) | 13 | 13 | **100%** ✅ |
| Dependency-linking (FR-dependency-*) in `Source/` | 11 | 11 | **100%** ✅ |
| Tiered Merge Pipeline (FR-TMP-*) in `Source/` | 10 | 0 | **0%** ⚠️ (expected — lives in `platform/`) |
| Dev-workflow-platform (FR-001–069) in `Source/` | 69 | 0 | **0%** (correct — implemented in `portal/`) |

**Traceability enforcer gate: PASSED** (checks self-judging-workflow plan, 13/13).

---

### QO-001 — Missing `dependencyCheckDuration` Histogram in Source Backend Metrics
- **Severity:** P2
- **Category:** spec-drift
- **File:** `Source/Backend/src/metrics.ts`
- **Detail:** `FR-dependency-metrics` requires 4 metrics: `dependencyOperations` counter ✅, `dispatchGatingEvents` counter ✅, `cycleDetectionEvents` counter ✅, **`dependencyCheckDuration` histogram ❌**. The histogram exists in `portal/Backend/src/metrics.ts` (line 23) but is absent from the `Source/` backend, which also implements FR-dependency-* routes and services. The test at `Source/Backend/tests/routes/metrics.test.ts` doesn't assert for it either.
- **Recommendation:** Add `dependencyCheckDuration` Histogram to `Source/Backend/src/metrics.ts` and instrument it in `Source/Backend/src/services/dependency.ts`. Add a test assertion in the metrics test.
- **Cross-ref:** TheFixer for implementation

---

### QO-002 — `FR-dependency-api-types` Still Open (portal `as any` cast)
- **Severity:** P2
- **Category:** spec-drift
- **File:** `portal/Frontend/src/components/shared/DependencyPicker.tsx:291-293`
- **Detail:** The dependency-linking plan explicitly marks `FR-dependency-api-types` as `❌ Missing`. Confirmed: `portal/Shared/api.ts` `UpdateFeatureRequestInput` and `UpdateBugInput` interfaces do not include `blocked_by?: string[]`. The frontend works around this with `as any` casts on lines 291 and 293 of `DependencyPicker.tsx`. This breaks end-to-end TypeScript safety for PATCH `blocked_by` operations.
- **Recommendation:** Add `blocked_by?: string[]` to both update input interfaces in `portal/Shared/api.ts`. Remove the `as any` casts.
- **Cross-ref:** TheFixer (api-contract owner for portal)

---

### QO-003 — Traceability Enforcer Only Checks Most-Recent Plan (Silent Coverage Gap)
- **Severity:** P2
- **Category:** architecture-violation
- **File:** `tools/traceability-enforcer.py`
- **Detail:** The enforcer selects the most-recently-modified `requirements.md` as its target. With 20 plans, 19 are silently unverified unless explicitly named. Running `--plan dependency-linking` also produces 7 false-positive failures (FR-0002, FR-0003, etc.) because the regex `FR-\d+` matches seed-data IDs and spec range text in the plan prose, not actual requirement IDs.
- **Recommendation:** (1) Add a CI step or Makefile target that runs the enforcer against all plans or at minimum a named list. (2) Consider narrowing the enforcer regex to only match requirement IDs defined in the `| ID |` column of the requirements table.
- **Cross-ref:** Escalate discovery to pipeline maintainer (solo-session territory)

---

### QO-004 — Non-Standard Traceability Comment in DebugPortalPage
- **Severity:** P3
- **Category:** architecture-violation
- **File:** `Source/Frontend/src/pages/DebugPortalPage.tsx:1`
- **Detail:** The file uses `// Verifies: dev-crew debug portal` which does not match the required `FR-XXX` pattern. The traceability enforcer would not detect this as a valid link. The debug portal page has no corresponding FR in any spec.
- **Recommendation:** Either add a formal FR to the spec covering the debug portal feature, or add a `// NOTE: dev-crew internal tooling — no spec FR` annotation instead of misusing the Verifies format.

---

### QO-005 — Utility Frontend Components Lack Unit Tests
- **Severity:** P3
- **Category:** untested
- **Files:** `Source/Frontend/src/components/Layout.tsx`, `PriorityBadge.tsx`, `StatusBadge.tsx`, `TypeBadge.tsx`
- **Detail:** Four production components have no dedicated test files. They are exercised indirectly by App.test.tsx and page tests, but props edge-cases (e.g., unknown status/priority values, missing fields) are not validated. All four files were modified in the last 14 days.
- **Recommendation:** Add a `Source/Frontend/tests/components/badges.test.tsx` covering prop-driven rendering for all badge variants and Layout structure.

---

### QO-006 — `eslint-disable` Suppressions in Production Source (Nit)
- **Severity:** P4
- **Category:** pattern-violation
- **Files:** `Source/Frontend/src/hooks/useWorkItems.ts:63`, `Source/Frontend/src/components/DependencyPicker.tsx:82`
- **Detail:** Two `eslint-disable-next-line react-hooks/exhaustive-deps` suppressions exist. This masks potential stale-closure bugs and violates the spirit of the hooks exhaustive-deps rule.
- **Recommendation:** Audit both suppression sites. If the deps truly should not trigger re-runs, use `useCallback`/`useRef` patterns instead of silencing the linter.

---

### JSON Summary

```json
{
  "audit_date": "2026-12-10",
  "grade": "B",
  "spec_coverage": {
    "self_judging_workflow": "100%",
    "dependency_linking_source": "100%",
    "tiered_merge_pipeline": "0% (platform layer, not Source)",
    "dev_workflow_platform": "0% (portal layer, not Source)"
  },
  "traceability_enforcer": "PASSED (self-judging-workflow plan, 13/13)",
  "findings": [
    {"id": "QO-001", "severity": "P2", "category": "spec-drift", "file": "Source/Backend/src/metrics.ts", "summary": "dependencyCheckDuration Histogram missing from Source backend metrics"},
    {"id": "QO-002", "severity": "P2", "category": "spec-drift", "file": "portal/Frontend/src/components/shared/DependencyPicker.tsx:291-293", "summary": "FR-dependency-api-types open: blocked_by absent from portal API types, as any cast persists"},
    {"id": "QO-003", "severity": "P2", "category": "architecture-violation", "file": "tools/traceability-enforcer.py", "summary": "Enforcer only checks most-recently-modified plan; 19/20 plans silently unverified"},
    {"id": "QO-004", "severity": "P3", "category": "architecture-violation", "file": "Source/Frontend/src/pages/DebugPortalPage.tsx:1", "summary": "Non-FR-XXX traceability comment pattern"},
    {"id": "QO-005", "severity": "P3", "category": "untested", "files": ["Layout.tsx", "PriorityBadge.tsx", "StatusBadge.tsx", "TypeBadge.tsx"], "summary": "Four utility components lack dedicated unit tests"},
    {"id": "QO-006", "severity": "P4", "category": "pattern-violation", "files": ["useWorkItems.ts:63", "DependencyPicker.tsx:82"], "summary": "eslint-disable-next-line react-hooks/exhaustive-deps in 2 production files"}
  ],
  "p1_count": 0,
  "p2_count": 3,
  "p3_count": 2,
  "p4_count": 1
}
```

---

**Grade: B** (0 P1s, 3 P2s — within B threshold of ≤8 P2s; spec coverage 100% for active plan).

**Prior learnings:** No prior findings to re-verify (first audit run). Findings and key file paths recorded in `Teams/TheInspector/learnings/quality-oracle.md`.
