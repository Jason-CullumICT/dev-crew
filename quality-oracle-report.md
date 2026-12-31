---

## Quality Oracle Findings

**Audit Date:** 2026-12-31  
**Project:** dev-crew Source App (Self-Judging Workflow Engine)  
**Enforcer result:** ✅ PASSED (self-judging-workflow plan — the only plan enforcer targets by default)

---

### Spec Coverage

| Plan / Spec | FRs Defined | Traced in Source | Coverage |
|---|---|---|---|
| `Plans/self-judging-workflow/requirements.md` | 13 (FR-WF-001..013) | 13 | **100%** |
| `Plans/dependency-linking/requirements.md` | 16 (FR-dependency-*) | ~16 (via Source/) | ~100% |
| `Specifications/workflow-engine.md` | 13 requirements (prose, **no FR-IDs**) | — | ⚠️ unmeasurable |
| `Specifications/tiered-merge-pipeline.md` | 10 (FR-TMP-001..010) | 0 in Source/ (platform/ scope) | out-of-scope |

---

### QO-001: Routes Bypass the Service Layer — Architecture Rule Violated
- **Severity:** P1
- **Category:** architecture-violation
- **Files:**
  - `Source/Backend/src/routes/workItems.ts:12` — `import * as store from '../store/workItemStore'`
  - `Source/Backend/src/routes/workflow.ts:15` — same
  - `Source/Backend/src/routes/intake.ts:4` — same
- **Detail:** All three route files call store methods directly (`store.createWorkItem`, `store.findById`, `store.updateWorkItem`, `store.softDelete`, `store.findAll`). The CLAUDE.md architecture rule is unambiguous: *"No direct DB calls from route handlers — use the service layer."* The router service (`services/router.ts`) and assessment service (`services/assessment.ts`) correctly abstract business logic, but CRUD and intake routes bypass this discipline entirely. This tightly couples HTTP handling to the storage implementation, making both harder to test in isolation and harder to swap to a persistent store later.
- **Recommendation:** Introduce a `WorkItemService` (or expand `router.ts`) that wraps store operations. Route handlers should call service functions only. The store becomes an internal detail of the service layer.
- **Cross-ref:** TheFixer for the fix; re-run architecture check after.

---

### QO-002: Traceability Enforcer Has Blind Spots — dependency-linking Plan Never Enforced
- **Severity:** P2
- **Category:** spec-drift
- **File:** `tools/traceability-enforcer.py`
- **Detail:** The enforcer selects the **most-recently-modified** `requirements.md` automatically. In practice this is always `Plans/self-judging-workflow/requirements.md`. The `Plans/dependency-linking/requirements.md` (16 requirements) is never checked in CI or by the default gate command. When manually run against `dependency-linking`, the enforcer reports 7 failures — but all are **false positives**: the regex `FR-[A-Z0-9-]+` matches seed data item IDs (`FR-0002`, `FR-0003`, `FR-0004`, `FR-0005`, `FR-0007`) embedded in prose text, plus a range reference (`FR-070 — FR-085`) that is not a requirement ID in this plan.
- **Recommendation:**
  1. Add a CI step that runs the enforcer against **every plan** with a `requirements.md`: `for f in Plans/*/requirements.md; do python3 tools/traceability-enforcer.py --file $f; done`
  2. Fix the enforcer regex to only match IDs on clearly delimited boundaries (table cells / list items), not arbitrary prose.
- **Cross-ref:** solo-session owns `tools/`

---

### QO-003: dependency-linking Requirements Reference Stale `portal/` Paths
- **Severity:** P2
- **Category:** spec-drift
- **File:** `Plans/dependency-linking/requirements.md`
- **Detail:** Every FR in this plan references `portal/Backend/`, `portal/Frontend/`, `portal/Shared/` — an older directory layout. The actual implementation lives in `Source/Backend/`, `Source/Frontend/`, `Source/Shared/`. The "Implementation Delta" table at the bottom still marks FR-dependency-api-types, FR-dependency-seed, and FR-dependency-frontend-tests as ❌ Missing, but:
  - `Source/Frontend/tests/components/BlockedBadge.test.tsx` **exists**
  - `Source/Frontend/tests/components/DependencySection.test.tsx` **exists**
  - `Source/Frontend/tests/components/DependencyPicker.test.tsx` **exists**
  - FR-dependency-seed (seed data) is **not applicable** to this in-memory store implementation
  The plan document is misleading to future agents who may re-implement already-complete features.
- **Recommendation:** Update `Plans/dependency-linking/requirements.md` to reflect `Source/` paths and mark all implemented items as ✅ Done. Flag FR-dependency-seed as N/A for the in-memory architecture.
- **Cross-ref:** requirements-reviewer owns spec docs; solo-session may update Plans/

---

### QO-004: Domain Spec (`workflow-engine.md`) Has No Traceable FR-IDs
- **Severity:** P2
- **Category:** spec-drift
- **File:** `Specifications/workflow-engine.md`
- **Detail:** The spec describes 13 requirements in prose tables without any `FR-XXX` identifiers. The IDs (`FR-WF-001..013`) were invented in `Plans/self-judging-workflow/requirements.md` with no cross-reference back to the spec. This violates *"Specs are source of truth — implementation traces to specs, never the other way around."* Currently the traceability chain is: **Plans → Source** but the required chain is **Specs → Plans → Source**. If the spec is updated, there is no mechanism to detect which plan requirements and code comments become stale.
- **Recommendation:** Add FR-IDs to `Specifications/workflow-engine.md` rows and link them to the plan requirements. Alternatively, establish a convention where every plan requirement includes a `Spec-ref:` field pointing to the spec section.
- **Cross-ref:** requirements-reviewer owns Specifications/

---

### QO-005: `DebugPortalPage.tsx` Has No Test Coverage
- **Severity:** P3
- **Category:** untested
- **File:** `Source/Frontend/src/pages/DebugPortalPage.tsx`
- **Detail:** Every other page in `Source/Frontend/src/pages/` has at least one test file (WorkItemListPage, WorkItemDetailPage, CreateWorkItemPage, DashboardPage all covered). DebugPortalPage has zero. The file was modified in the last 14 days (all Source/ files are recent per git log). Per CLAUDE.md: "Every FR needs a test" and test file absence for a recently-modified page is a P3 by policy.
- **Recommendation:** Create `Source/Frontend/tests/pages/DebugPortalPage.test.tsx` covering at minimum: renders the iframe, sets the correct src URL, renders the page title.
- **Cross-ref:** TheFixer / frontend-coder

---

### QO-006: `eslint-disable` in Production Source — Two Instances
- **Severity:** P3
- **Category:** pattern-violation
- **Files:**
  - `Source/Frontend/src/components/DependencyPicker.tsx:82` — `// eslint-disable-next-line react-hooks/exhaustive-deps`
  - `Source/Frontend/src/hooks/useWorkItems.ts:63` — same rule
- **Detail:** The `react-hooks/exhaustive-deps` rule is disabled without explaining what prop would cause an infinite loop or why the dependency is intentionally omitted. CLAUDE.md flags `eslint-disable` as a code-pattern red flag. These suppressed rules can mask real hook dependency bugs.
- **Recommendation:** Add an inline comment explaining the intentional omission (e.g. "omitting X — adding it causes infinite refetch because the reference changes on every render"). If the dependency truly should be included, fix the hook instead.

---

### QO-007: Silent JSON Parse Error in `api/client.ts`
- **Severity:** P3
- **Category:** pattern-violation
- **File:** `Source/Frontend/src/api/client.ts:26`
- **Detail:** `const body = await response.json().catch(() => ({}))` silently converts a JSON parse failure to an empty object. If the server returns a non-JSON error body, the error message falls back to `"Request failed: ${status}"` which is acceptable, but the suppression is not documented per CLAUDE.md: *"every catch block must either re-throw, log with full context, or explicitly document why the error is intentionally suppressed."*
- **Recommendation:** Add a one-line comment: `// Intentional: non-JSON error bodies fall back to status code message`.

---

### JSON Summary

```json
{
  "audit_date": "2026-12-31",
  "spec_coverage": {
    "self_judging_workflow": "13/13 (100%)",
    "dependency_linking": "~16/16 (~100% in Source/, plan docs stale)",
    "workflow_engine_spec": "unmeasurable — no FR-IDs in spec",
    "tiered_merge_pipeline_spec": "out-of-scope (platform/)"
  },
  "enforcer_result": "PASSED (self-judging-workflow only)",
  "findings": [
    {"id": "QO-001", "severity": "P1", "category": "architecture-violation", "title": "Routes bypass service layer — direct store imports in 3 route files"},
    {"id": "QO-002", "severity": "P2", "category": "spec-drift", "title": "Traceability enforcer never checks dependency-linking plan; regex has false positives"},
    {"id": "QO-003", "severity": "P2", "category": "spec-drift", "title": "dependency-linking requirements.md references stale portal/ paths; delta table outdated"},
    {"id": "QO-004", "severity": "P2", "category": "spec-drift", "title": "workflow-engine.md domain spec has no FR-IDs — spec-to-plan traceability chain broken"},
    {"id": "QO-005", "severity": "P3", "category": "untested", "title": "DebugPortalPage.tsx has no test file"},
    {"id": "QO-006", "severity": "P3", "category": "pattern-violation", "title": "eslint-disable in DependencyPicker.tsx and useWorkItems.ts without explanation"},
    {"id": "QO-007", "severity": "P3", "category": "pattern-violation", "title": "Silent .catch(() => ({})) in api/client.ts not documented"}
  ],
  "grade_estimate": "B",
  "escalations": []
}
```

---

**Grade Estimate: B** — 1 P1 (architecture violation), 3 P2 (spec drift), 3 P3 (quality hygiene). No auth, injection, or data integrity issues found. No hardcoded secrets. All 13 FR-WF requirements covered and enforcer passes. The P1 is structural but contained — the in-memory store is not a database and no data leaves the service boundary — but it sets a precedent that will compound if the store is ever replaced.
