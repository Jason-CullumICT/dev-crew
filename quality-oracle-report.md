---

## Quality Oracle Findings

### Spec Coverage: 15.7%
- **83 total requirements** across all specs
- **13 traced to source code** (FR-WF-001..FR-WF-013 from active plan)
- **70 untraced** (FR-001..FR-069 from `Specifications/dev-workflow-platform.md`)

---

### QO-001: Main-Spec Requirements Have Zero Implementation Traceability
- **Severity:** P1
- **Category:** spec-drift
- **File:** `Specifications/dev-workflow-platform.md`
- **Detail:** `Specifications/dev-workflow-platform.md` defines 70 functional requirements (FR-001 through FR-069) covering the full dev-workflow platform — Feature Request APIs, Bug Reports, Development Cycles, Pipeline Orchestration, Frontend pages, and Observability. Zero `// Verifies: FR-0XX` comments exist anywhere in `Source/`. The codebase implements a *self-judging workflow engine* (FR-WF-001..FR-WF-013) which covers a subset of the domain but uses an entirely different ID namespace. Either (a) the main spec has been superseded by the Plans-level requirements and the Specifications/ docs need archiving/updating, or (b) 70 requirements are genuinely unimplemented and invisible to all traceability tooling.
- **Recommendation:** Decision required: if the self-judging-workflow plan IS the current implementation target, formally update `Specifications/dev-workflow-platform.md` to reference the FR-WF-* namespace and mark superseded sections. If FR-001..FR-069 are still active requirements, every implemented feature needs `// Verifies: FR-0XX` comments added and the enforcer must be extended to scan `Specifications/`.
- **Cross-ref:** TheATeam (spec update), requirements-reviewer

---

### QO-002: Traceability Enforcer Has Blind Spot on Specifications/ Directory
- **Severity:** P2
- **Category:** spec-drift / pattern-violation
- **File:** `tools/traceability-enforcer.py:49`
- **Detail:** The enforcer selects only the most-recently-modified `Plans/*/requirements.md` file. It never reads from `Specifications/`. Running `python3 tools/traceability-enforcer.py` reports "TRACEABILITY PASSED" even though 70 of 83 total requirements have zero coverage. The CLAUDE.md verification gate (`python3 tools/traceability-enforcer.py`) is therefore misleading — it passes while 84% of spec requirements are untraced. Any agent running the gate will falsely believe the codebase is trace-compliant.
- **Recommendation:** Extend the enforcer to also scan `Specifications/*.md` for requirement IDs, or add a second enforcement mode (`--specs`). At minimum, add a prominent warning when `Specifications/` FRs exist but are excluded from the scan.
- **Cross-ref:** TheFixer (tool fix)

---

### QO-003: Architecture Violation — Direct Store Access From Route Handlers
- **Severity:** P2
- **Category:** architecture-violation
- **File:** `Source/Backend/src/routes/workItems.ts:44`, `Source/Backend/src/routes/workflow.ts:44`, `Source/Backend/src/routes/intake.ts:19`
- **Detail:** CLAUDE.md explicitly states "No direct DB calls from route handlers — use the service layer." All three route files (`workItems.ts`, `workflow.ts`, `intake.ts`) call `store.createWorkItem()`, `store.findById()`, `store.updateWorkItem()`, `store.softDelete()` directly in Express request handlers. The in-memory store IS the data layer. Services exist (`router.ts`, `assessment.ts`, `dependency.ts`, `changeHistory.ts`, `dashboard.ts`) but are not used for CRUD operations — routes bypass them entirely. Additionally, `workflow.ts` (374 lines) contains the full state-transition validation logic inline, violating "Business logic has no framework imports — keep domain logic in pure functions/services."
- **Recommendation:** Create service-layer wrappers for work item CRUD (`workItemService.ts`) that encapsulate `store.*` calls; routes call the service. Extract state-machine validation from `workflow.ts` into a pure `workflowService.ts`. This makes the business rules testable independently of HTTP layer.
- **Cross-ref:** TheFixer (refactor)

---

### QO-004: Duplicate Test Files for Same Frontend Components
- **Severity:** P2
- **Category:** test-coverage / pattern-violation
- **File:** `Source/Frontend/tests/WorkItemDetailPage.test.tsx` and `Source/Frontend/tests/pages/WorkItemDetailPage.test.tsx`
- **Detail:** Two separate test files cover `WorkItemDetailPage.tsx` (58 assertions vs 50 assertions), and two cover `WorkItemListPage.tsx` (48 vs 30 assertions). The files in `tests/pages/` have more `// Verifies:` comments and cover additional scenarios, but the top-level files also carry coverage. With both running in the test suite, there is duplicated setup overhead, and future maintainers will face confusion about which file is authoritative. Coverage overlap masks which scenarios are genuinely covered vs duplicated.
- **Recommendation:** Consolidate into one authoritative test file per component (use `tests/pages/` as the canonical location to match directory structure). Delete the top-level duplicates after migrating any unique test cases.
- **Cross-ref:** TheFixer (cleanup)

---

### QO-005: Silent Error Swallowing in API Client
- **Severity:** P3
- **Category:** pattern-violation
- **File:** `Source/Frontend/src/api/client.ts:26`
- **Detail:** `const body = await response.json().catch(() => ({}))` silently swallows JSON parse errors with no logging, re-throw, or comment explaining why suppression is intentional. CLAUDE.md states: "Never swallow errors silently — every catch block must either re-throw, log with full context, or explicitly document why the error is intentionally suppressed." A malformed API response body will silently produce an empty object `{}`, propagating as a successful-but-empty result to callers with no diagnostic signal.
- **Recommendation:** Log the parse error or add an explicit comment: `// Intentionally suppress: non-2xx error bodies may not be valid JSON; fallback to {}`. Prefer logging: `response.json().catch((e) => { logger.warn('Failed to parse error body', e); return {}; })`.

---

### QO-006: Frontend Components With No Tests
- **Severity:** P3
- **Category:** test-coverage
- **File:** `Source/Frontend/src/components/StatusBadge.tsx`, `PriorityBadge.tsx`, `TypeBadge.tsx`, `Layout.tsx`
- **Detail:** All four component files were modified in the last 14 days (all source files are recent) and have no corresponding test files. `BlockedBadge.tsx`, `DependencyPicker.tsx`, and `DependencySection.tsx` all have tests; the remaining four badges and the layout shell do not. CLAUDE.md requires "Every FR needs a test" — these components implement FR-WF-010 and FR-WF-011 UI requirements without independent unit tests.
- **Recommendation:** Add `StatusBadge.test.tsx`, `PriorityBadge.test.tsx`, `TypeBadge.test.tsx`, and `Layout.test.tsx` with rendering assertions and edge-case inputs.

---

### QO-007: ESLint Rules Silenced Without Justification
- **Severity:** P3
- **Category:** pattern-violation
- **File:** `Source/Frontend/src/hooks/useWorkItems.ts:63`, `Source/Frontend/src/components/DependencyPicker.tsx:82`
- **Detail:** Both files carry `// eslint-disable-next-line react-hooks/exhaustive-deps` with no explanation of why the dependency is intentionally excluded. CLAUDE.md lists "Disabled linting rules (eslint-disable, nolint)" as a code-pattern-enforcement concern. Suppressing exhaustive-deps silently without justification can mask stale-closure bugs.
- **Recommendation:** Either fix the hook dependencies (use `useCallback`/`useRef` patterns), or add a comment explaining the intentional omission: `// eslint-disable-next-line react-hooks/exhaustive-deps -- intentionally runs once on mount`.

---

```json
{
  "audit_date": "2026-12-07",
  "spec_coverage": {
    "total_requirements": 83,
    "traced_requirements": 13,
    "coverage_pct": 15.7,
    "namespaces": {
      "FR-WF-*": { "total": 13, "traced": 13, "coverage_pct": 100 },
      "FR-001-069": { "total": 70, "traced": 0, "coverage_pct": 0 }
    }
  },
  "findings": [
    { "id": "QO-001", "severity": "P1", "category": "spec-drift", "title": "70 main-spec FRs have zero implementation traceability" },
    { "id": "QO-002", "severity": "P2", "category": "spec-drift", "title": "Traceability enforcer blind spot: never scans Specifications/" },
    { "id": "QO-003", "severity": "P2", "category": "architecture-violation", "title": "Direct store access from route handlers bypasses service layer" },
    { "id": "QO-004", "severity": "P2", "category": "test-coverage", "title": "Duplicate test files for WorkItemDetailPage and WorkItemListPage" },
    { "id": "QO-005", "severity": "P3", "category": "pattern-violation", "title": "Silent error swallowing in api/client.ts catch block" },
    { "id": "QO-006", "severity": "P3", "category": "test-coverage", "title": "4 frontend components (StatusBadge, PriorityBadge, TypeBadge, Layout) have no tests" },
    { "id": "QO-007", "severity": "P3", "category": "pattern-violation", "title": "ESLint rules silenced without justification in 2 files" }
  ],
  "grade": "D",
  "grade_rationale": "1 P1 finding (spec drift covers 84% of main spec) + 3 P2 findings exceeds grade-B threshold; spec coverage 15.7% is below every grade tier's minimum (40%). Grade D per grading config.",
  "escalation": null
}
```

---

**Grade: D**

The active-plan traceability (FR-WF-* namespace) is 100% — the team has been diligent within the scope of the self-judging-workflow plan. The D grade is driven entirely by the **spec namespace split**: 70 requirements in the primary `Specifications/` document have no coverage, and the verification gate silently ignores them. Resolving QO-001 (decide: archive vs. implement) and QO-002 (fix enforcer scope) would likely move the grade to A/B on the next audit if the main spec is confirmed superseded.
