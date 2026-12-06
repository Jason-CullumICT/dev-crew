---

## Quality Oracle Findings

### Spec Coverage: ~15% (Plan-scoped) | 0% (Specification-scoped)

| Spec Source | FRs Found | Covered | % |
|---|---|---|---|
| `Specifications/dev-workflow-platform.md` | 69 FRs | 0 | **0%** |
| `Specifications/workflow-engine.md` | 0 (prose only) | — | aligned |
| `Plans/self-judging-workflow/requirements.md` | 13 FRs | 13 | **100%** |
| `Plans/dependency-linking/requirements.md` | ~16 FRs | ~9 | **~56%** |

**Overall Grade: C** _(1 P1, 3 P2s, 0% spec coverage from formal `Specifications/` dir)_

---

### QO-001: Specification vs. Implementation Product Mismatch
- **Severity:** P1
- **Category:** spec-drift
- **File:** `Specifications/dev-workflow-platform.md`
- **Detail:** `Specifications/dev-workflow-platform.md` defines **69 functional requirements** (FR-001 — FR-069) for a full SDLC management platform with SQLite, feature requests, bug reports, development cycles, pipeline orchestration, and cycle-traceability. The actual implementation in `Source/` is an entirely different product — a **Self-Judging Work Item Workflow Engine** with an in-memory store, tracing to `Plans/self-judging-workflow/requirements.md`. Running the enforcer against the spec yields **34 missing FRs immediately** (the remaining 35 aren't even found as plan requirements). Zero traceability comments in source reference any `FR-001` through `FR-069` ID. The `Specifications/` directory is supposed to be the domain truth, but the system built does not correspond to it.
- **Recommendation:** Either (a) update `Specifications/dev-workflow-platform.md` to reflect the workflow engine that was actually built, or (b) acknowledge that the platform spec is a future/aspirational spec and add a header making that explicit. Add the active spec (`Specifications/workflow-engine.md`) FR IDs in Plan format so the enforcer can track them.
- **Cross-ref:** TheFixer (if spec needs to be updated); requirements-reviewer (if spec needs to be re-scoped)

---

### QO-002: Traceability Enforcer is Blind to `Specifications/` FR IDs
- **Severity:** P2
- **Category:** spec-drift
- **File:** `tools/traceability-enforcer.py`
- **Detail:** The enforcer (`python3 tools/traceability-enforcer.py`) only scans `Plans/*/requirements.md` (picking the most recently modified file). It never reads `Specifications/` for FR IDs. This means 69 requirements in `Specifications/dev-workflow-platform.md` and 3 NFRs in `Specifications/tiered-merge-pipeline.md` are completely outside the enforcement perimeter. The passing CI gate is a **false positive** — the system looks green while the formal spec is 0% covered. Running the enforcer manually against `Plans/dev-workflow-platform/requirements.md` immediately surfaces 34 missing FRs.
- **Recommendation:** Extend the enforcer to also scan files in `Specifications/` and cross-reference all discovered FR IDs against source. Alternatively, update the enforcer's scope config to include `Specifications/` as a first-class source of truth. Add a CI check that runs `python3 tools/traceability-enforcer.py --file Plans/dependency-linking/requirements.md` as well.
- **Cross-ref:** TheFixer (enforcer improvement)

---

### QO-003: Route Handlers Bypass Service Layer (Architecture Violation)
- **Severity:** P2
- **Category:** architecture-violation
- **File:** `Source/Backend/src/routes/workItems.ts:12`, `Source/Backend/src/routes/intake.ts:4`, `Source/Backend/src/routes/workflow.ts:15`
- **Detail:** The CLAUDE.md architecture rule states: **"No direct DB calls from route handlers — use the service layer."** Three route files import and call `workItemStore` directly:
  - `workItems.ts` — `store.createWorkItem()`, `store.findAll()`, `store.findById()`, `store.updateWorkItem()`, `store.softDelete()`
  - `intake.ts` — `store.createWorkItem()` (twice)
  - `workflow.ts` — `store.findById()` and `store.updateWorkItem()` (multiple times)
  
  Services exist for assessment, routing, dashboard, change history, and dependency — but there is **no WorkItemService** to encapsulate the basic CRUD store operations. The store is effectively the "database layer" and routes access it directly.
- **Recommendation:** Create `Source/Backend/src/services/workItemService.ts` wrapping all store operations. Have route handlers call the service, not the store. This also makes testing easier (mock the service, not the store).
- **Cross-ref:** TheFixer (refactor); backend-coder

---

### QO-004: `Plans/dependency-linking/requirements.md` — 7 FRs Without Source Traceability
- **Severity:** P2
- **Category:** spec-drift
- **File:** `Plans/dependency-linking/requirements.md`
- **Detail:** Running `python3 tools/traceability-enforcer.py --file Plans/dependency-linking/requirements.md` reports 7 missing implementations: `FR-0002`, `FR-0003`, `FR-0004`, `FR-0005`, `FR-0007`, `FR-070`, `FR-085`. These IDs are defined in the dependency-linking plan but lack `// Verifies: <id>` comments in `Source/`. Note that the plan references `portal/` paths (e.g., `portal/Backend/`, `portal/Frontend/`) which are outside the standard `Source/` scan directory — the missing coverage may be in `portal/` which the enforcer does not scan.
- **Recommendation:** Confirm whether `portal/` contains the implementations for these FRs and extend the enforcer's scan paths to include `portal/`. If the portal implementation is the canonical one, update the enforcer config's `source.dirs` to include `portal/`.
- **Cross-ref:** TheFixer (enforcer config), backend-coder

---

### QO-005: `eslint-disable` Comments Without Documentation
- **Severity:** P3
- **Category:** pattern-violation
- **File:** `Source/Frontend/src/hooks/useWorkItems.ts:63`, `Source/Frontend/src/components/DependencyPicker.tsx:82`
- **Detail:** Two `eslint-disable-next-line react-hooks/exhaustive-deps` comments suppress React hook dependency warnings without any accompanying explanation of why the suppression is intentional. CLAUDE.md lists "Disabled linting rules (`eslint-disable`, `nolint`)" as a code-pattern violation.
- **Recommendation:** Either fix the hooks to include proper dependencies, or add a comment documenting why the dependency is intentionally excluded (e.g., `// intentionally excluding 'fetchItems' — stable ref, re-adding causes infinite loop`).

---

### QO-006: Swallowed JSON Parse Error in API Client
- **Severity:** P3
- **Category:** pattern-violation
- **File:** `Source/Frontend/src/api/client.ts:26`
- **Detail:** `const body = await response.json().catch(() => ({}))` silently discards the JSON parse failure. While the function still throws an `Error` for the HTTP failure, the specific parse error (which could indicate a malformed or unexpected response) is lost with no logging. Architecture rule: "Never swallow errors silently — every catch block must either re-throw, log with full context, or explicitly document why the error is intentionally suppressed."
- **Recommendation:** Add a comment explaining the intentional suppression: `// JSON parse failure is intentional fallback — HTTP error already captured above` or add `console.debug`/`logger.debug` for the parse failure before returning `{}`.

---

### QO-007: Duplicate `WorkItemDetailPage` Test Files
- **Severity:** P3
- **Category:** test-coverage
- **File:** `Source/Frontend/tests/WorkItemDetailPage.test.tsx` and `Source/Frontend/tests/pages/WorkItemDetailPage.test.tsx`
- **Detail:** Two test files target the same `WorkItemDetailPage` component. The root-level file (`tests/WorkItemDetailPage.test.tsx`) appears to be an older/legacy copy; the canonical location should be `tests/pages/`. Both have traceability (`// Verifies: FR-WF-011`) but they may diverge over time and create maintenance confusion.
- **Recommendation:** Consolidate into one file at `tests/pages/WorkItemDetailPage.test.tsx` and remove the root-level duplicate. Verify no unique test cases exist only in the root-level file before deleting.

---

### QO-008: `Specifications/tiered-merge-pipeline.md` NFRs Not Enforced
- **Severity:** P4
- **Category:** spec-drift
- **File:** `Specifications/tiered-merge-pipeline.md:136-138`
- **Detail:** Three non-functional requirements (NFR-1: E2E phase ≤5 min, NFR-2: additive phases, NFR-3: graceful degradation) exist in the spec with no corresponding tests or enforcement mechanisms. No `// Verifies: NFR-*` comments appear anywhere in source.
- **Recommendation:** Add at minimum a comment in the E2E config acknowledging the NFR budget, and add a performance gate to CI if pipeline timing becomes a concern.

---

```json
{
  "audit_date": "2026-12-06",
  "grade": "C",
  "spec_coverage": {
    "specifications_dev_workflow_platform": "0%",
    "plans_self_judging_workflow": "100%",
    "plans_dependency_linking": "~56%"
  },
  "findings": [
    {"id": "QO-001", "severity": "P1", "category": "spec-drift", "title": "Specifications/dev-workflow-platform.md 69 FRs at 0% source coverage"},
    {"id": "QO-002", "severity": "P2", "category": "spec-drift", "title": "Traceability enforcer blind to Specifications/ FR IDs"},
    {"id": "QO-003", "severity": "P2", "category": "architecture-violation", "title": "Route handlers call workItemStore directly (bypass service layer)"},
    {"id": "QO-004", "severity": "P2", "category": "spec-drift", "title": "7 FRs missing from Plans/dependency-linking/requirements.md coverage"},
    {"id": "QO-005", "severity": "P3", "category": "pattern-violation", "title": "eslint-disable without documentation in 2 source files"},
    {"id": "QO-006", "severity": "P3", "category": "pattern-violation", "title": "Swallowed JSON parse error in api/client.ts"},
    {"id": "QO-007", "severity": "P3", "category": "test-coverage", "title": "Duplicate WorkItemDetailPage test files"},
    {"id": "QO-008", "severity": "P4", "category": "spec-drift", "title": "tiered-merge-pipeline NFRs have no enforcement"}
  ],
  "totals": {"P1": 1, "P2": 3, "P3": 3, "P4": 1},
  "escalate": []
}
```

---

**Summary for routing:** QO-001 and QO-002 require coordination between the requirements-reviewer (to reconcile `Specifications/dev-workflow-platform.md`) and TheFixer (to extend the enforcer). QO-003 is a clean refactor task for backend-coder via TheFixer pipeline. QO-004 may resolve itself once the enforcer is configured to scan `portal/`.
