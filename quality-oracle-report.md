---

## Quality Oracle Findings

### Spec Coverage: **0%** against formal Specifications

The source code does **not** trace to any requirement in `Specifications/`. It traces instead to `Plans/self-judging-workflow` (FR-WF-001–013, 100% covered) and `Plans/dependency-linking` (FR-dependency-*, 80% covered). The two namespaces are disconnected.

---

### QO-001: Specifications and source code operate on disconnected requirement namespaces
- **Severity:** P1
- **Category:** spec-drift
- **Files:** `Specifications/dev-workflow-platform.md` (FR-001–069), `Specifications/tiered-merge-pipeline.md` (FR-TMP-001+)
- **Detail:** `Specifications/dev-workflow-platform.md` formally defines **69 requirements** (feature-request APIs, bug report APIs, development cycles, pipeline orchestration FR-033–049, dev-cycle traceability FR-050–069). **Zero** source files reference any of these IDs. Similarly, `Specifications/tiered-merge-pipeline.md` defines FR-TMP-001 through FR-TMP-009 (risk classification, Playwright E2E generation, auto-PR, AI review, auto-merge). Again, **zero** source references. The source instead traces to `Plans/` (FR-WF-XXX and FR-dependency-XXX), which are for a different product — a work-item workflow engine. The formal Specifications describe one product; the implementation is a different, narrower product.
- **Recommendation:** Either (a) reconcile Specifications to describe what's actually been built (the workflow engine), retiring FR-001–069 to a "planned but not implemented" section, or (b) add a explicit note in CLAUDE.md identifying which Specifications are active vs. future-state. The traceability enforcer must be updated to verify against `Specifications/` once reconciled.
- **Cross-ref:** TheFixer should not start any FR-001–069 work without first clarifying which platform the team is building.

---

### QO-002: Traceability enforcer is blind to the dependency-linking plan — two open FRs go undetected
- **Severity:** P2
- **Category:** spec-drift
- **File:** `tools/traceability-enforcer.py` (auto-selects most-recently-modified plan)
- **Detail:** `python3 tools/traceability-enforcer.py` auto-selects `Plans/self-judging-workflow/requirements.md` (the most recently modified). The `Plans/dependency-linking/requirements.md` plan is **never enforced** by the default gate. That plan's own status table marks two items as ❌ Missing:
  - `FR-dependency-api-types`: `blocked_by` field absent from `UpdateBugInput`/`UpdateFeatureRequestInput` typed inputs; frontend uses type casts as a workaround.
  - `FR-dependency-seed`: No idempotent seed data implementation for the known dependency relationships (BUG-0010 blocked_by BUG-0003/0004/0005/0006/0007, etc.).
  These gaps are invisible to the CI verification gate.
- **Recommendation:** Update `tools/traceability-enforcer.py` to either: (a) scan ALL plans under `Plans/` and merge their FR IDs, or (b) accept a config list of plans to enforce. Add `--plan dependency-linking` to the CLAUDE.md verification gate command.

---

### QO-003: Route handlers bypass the service layer — direct store access in 3 files
- **Severity:** P2
- **Category:** architecture-violation
- **Files:** `Source/Backend/src/routes/workItems.ts`, `Source/Backend/src/routes/workflow.ts`, `Source/Backend/src/routes/intake.ts`
- **Detail:** Architecture rule: *"No direct DB calls from route handlers — use the service layer."* All three route files import `* as store from '../store/workItemStore'` and call data operations directly:
  - `workItems.ts`: `store.createWorkItem()`, `store.findAll()`, `store.findById()`, `store.updateWorkItem()`, `store.softDelete()`
  - `workflow.ts`: `store.findById()`, `store.updateWorkItem()` (10 direct call sites)
  - `intake.ts`: `store.createWorkItem()`
  Business logic (enum validation, change tracking, dependency checks) is interspersed across both routes and services, violating separation of concerns.
- **Failure scenario:** A new coder adds a business rule to the route handler instead of a service. The rule is missed by unit tests that test the service directly. The store coupling also makes route handlers harder to mock in isolation.
- **Recommendation:** Extract all store calls from route handlers into service functions. Routes should only: validate HTTP input → call service → serialize response.

---

### QO-004: `FR-dependency-api-types` — `blocked_by` missing from typed API input types
- **Severity:** P2
- **Category:** spec-drift
- **File:** `Source/Shared/types/workflow.ts` (inferred — dependency input types)
- **Detail:** The dependency-linking plan marks `FR-dependency-api-types` as **❌ Missing**: the `UpdateWorkItemRequest` or equivalent input types lack a formally typed `blocked_by?: string[]` field. The frontend works around this with type casts. This breaks the "Shared types are single source of truth" architecture rule — the workaround duplicates type intent informally.
- **Recommendation:** Add `blockedBy?: string[]` to `UpdateWorkItemRequest` in `Source/Shared/types/workflow.ts` and remove the cast workaround. Mark FR-dependency-api-types as ✅ in the plan status.

---

### QO-005: `FR-dependency-seed` — seed data not implemented
- **Severity:** P2
- **Category:** spec-drift
- **File:** *(missing)* — expected at `Source/Backend/src/` or similar
- **Detail:** The dependency-linking plan marks `FR-dependency-seed` as **❌ Missing**. The requirement calls for idempotent seed data establishing 8 known dependency relationships after startup. Without it, the development environment lacks the expected dependency graph, making manual testing and demos unreliable.
- **Recommendation:** Implement idempotent seed function called on server startup; add `// Verifies: FR-dependency-seed` comment; mark plan status as ✅.

---

### QO-006: `eslint-disable` suppresses `react-hooks/exhaustive-deps` in 2 files
- **Severity:** P3
- **Category:** pattern-violation
- **Files:** `Source/Frontend/src/hooks/useWorkItems.ts:63`, `Source/Frontend/src/components/DependencyPicker.tsx:82`
- **Detail:** Two `// eslint-disable-next-line react-hooks/exhaustive-deps` suppressions silence hook dependency warnings. These may mask stale closures where a `useEffect` captures an outdated value.
- **Recommendation:** Audit each suppression — either fix the missing dependency or add an explicit comment explaining why the suppression is intentional (per the architecture rule: "every suppression must document why it's intentionally suppressed").

---

### QO-007: Traceability enforcer regex produces false positives when run against `dependency-linking` plan
- **Severity:** P3
- **Category:** pattern-violation
- **File:** `tools/traceability-enforcer.py:64`
- **Detail:** The enforcer extracts all matches of `FR-[A-Z0-9-]+` from the requirements file. The `dependency-linking/requirements.md` contains data entity IDs in prose descriptions (e.g., "FR-0004 blocked_by FR-0003") which the enforcer treats as requirement IDs. Running `python3 tools/traceability-enforcer.py --file Plans/dependency-linking/requirements.md` erroneously reports `FR-0002`, `FR-0003`, `FR-0004`, `FR-0005`, `FR-0007`, `FR-070`, `FR-085` as missing — none of these are actual requirements.
- **Failure scenario:** A developer runs the enforcer against the dependency plan and sees 7 "failures" for items that don't exist as requirements, eroding trust in the tool.
- **Recommendation:** Narrow the enforcer regex to require the FR ID to appear in a table row (pipe-delimited or as a row-start anchor), or add a prefix convention like `FR-dep-*` to avoid collisions with entity IDs in prose.

---

### QO-008: `FR-TMP-XXX` (tiered-merge-pipeline) entirely absent from Source/
- **Severity:** P3
- **Category:** spec-drift
- **File:** `Specifications/tiered-merge-pipeline.md`
- **Detail:** The tiered-merge-pipeline spec defines 9+ requirements (FR-TMP-001 through FR-TMP-009+) covering risk classification, Playwright E2E test generation, live E2E runner, auto-PR creation, AI PR review, and auto-merge. Source code has zero traces to any FR-TMP-XXX ID. The E2E config files (`Source/E2E/playwright.config.ts`, `Source/E2E/playwright.pipeline.config.ts`) exist but carry no traceability comments linking them to these requirements.
- **Recommendation:** If the tiered-merge pipeline is planned work, add it to a `Plans/tiered-merge-pipeline/requirements.md` and enforce via the enforcer. If it's platform infrastructure (not Source/), document that explicitly and remove from the Specifications scope.

---

### JSON Summary

```json
{
  "audit_date": "2026-12-09",
  "spec_coverage": {
    "specifications_formal": "0%",
    "plans_self_judging_workflow": "100%",
    "plans_dependency_linking": "80%"
  },
  "grade": "D",
  "grade_rationale": "1 P1 finding (spec-draft: Specifications entirely disconnected from implementation), plus 4 P2 findings exceeds grade C threshold (max_p1: 2, max_p2: 15, min_spec_coverage: 40) — the 0% formal spec coverage alone would prevent any grade above D per config grading.A/B/C thresholds all require min_spec_coverage ≥ 40%.",
  "findings": [
    {"id": "QO-001", "severity": "P1", "category": "spec-drift", "summary": "Specifications FR-001–069 and FR-TMP-XXX have 0% source coverage; source traces to Plans namespace only"},
    {"id": "QO-002", "severity": "P2", "category": "spec-drift", "summary": "Traceability enforcer never checks dependency-linking plan; FR-dependency-api-types and FR-dependency-seed are open but undetected"},
    {"id": "QO-003", "severity": "P2", "category": "architecture-violation", "summary": "Routes bypass service layer — 3 route files call store directly"},
    {"id": "QO-004", "severity": "P2", "category": "spec-drift", "summary": "FR-dependency-api-types: blocked_by missing from typed input types"},
    {"id": "QO-005", "severity": "P2", "category": "spec-drift", "summary": "FR-dependency-seed: seed data not implemented"},
    {"id": "QO-006", "severity": "P3", "category": "pattern-violation", "summary": "eslint-disable suppresses react-hooks/exhaustive-deps warnings in 2 files"},
    {"id": "QO-007", "severity": "P3", "category": "pattern-violation", "summary": "Enforcer regex false positives on dependency plan (data entity IDs match as requirement IDs)"},
    {"id": "QO-008", "severity": "P3", "category": "spec-drift", "summary": "FR-TMP-XXX tiered-merge-pipeline spec has zero implementation in Source/"}
  ],
  "open_p1": 1,
  "open_p2": 4,
  "open_p3": 3,
  "escalate": []
}
```

---

**Overall Grade: D** — The P1 finding alone (Specifications at 0% source coverage) prevents any higher grade per the configured `grading.A/B/C` thresholds (all require `min_spec_coverage ≥ 40%`). The root cause is that the product built in `Source/` is a *work-item workflow engine* that traces to `Plans/`, while `Specifications/` describes a *dev-workflow platform* with feature-request and bug-report pipelines — two different products sharing one repo. Reconciling these namespaces is the single highest-leverage action.
