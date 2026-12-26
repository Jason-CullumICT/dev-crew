---

## Quality Oracle Findings

### Spec Coverage: 15.2%
- **87 total requirements** across all spec/plan files
- **13 traced to source** (all FR-WF-NNN from Plans/self-judging-workflow)
- **74 untraced** (FR-001 through FR-069 + extras in Specifications/dev-workflow-platform.md)

> **Traceability enforcer verdict: PASSED** — but the enforcer only checks the 13-FR plan file. The 74-FR main specification is entirely outside its scope.

---

### QO-001: Routes Call Store Directly — Service Layer Bypassed
- **Severity:** P1
- **Category:** architecture-violation
- **Files:**
  - `Source/Backend/src/routes/workItems.ts:44` — `store.createWorkItem()`
  - `Source/Backend/src/routes/workItems.ts:73` — `store.findAll()`
  - `Source/Backend/src/routes/workflow.ts:44,71,99,119,155,175,217,269,317,359` — `store.findById()` / `store.updateWorkItem()`
  - `Source/Backend/src/routes/intake.ts:19,42` — `store.createWorkItem()`
- **Detail:** CLAUDE.md architecture rule: *"No direct DB calls from route handlers — use the service layer."* The in-memory store is the data layer for this app. All three route files call `workItemStore` methods directly in handlers. Service files exist for assessment, router, dashboard, changeHistory, and dependency — but no `WorkItemService` exists. The store is used as the service. This violates the stated separation of concerns and makes the routes tightly coupled to the data layer.
- **Recommendation:** Create `Source/Backend/src/services/workItem.ts` that wraps all `workItemStore` calls. Route handlers should import and call only service functions.
- **Cross-ref:** TheFixer for remediation

---

### QO-002: Spec Drift — dev-workflow-platform.md FR-001–FR-069 Are Unimplemented
- **Severity:** P1
- **Category:** spec-drift
- **File:** `Specifications/dev-workflow-platform.md`
- **Detail:** The primary Specifications/ directory contains a 74-FR document describing a full *Development Workflow Platform* — SQLite-backed, with feature requests, bug reports, development cycles, pipeline orchestration, learnings/features browser, and 7 frontend pages (FR-022–FR-030, FR-033–FR-069). **Zero of these FRs appear in any source file as `// Verifies: FR-NNN` comments.** The actual implementation is an in-memory Self-Judging Workflow Engine (13 FR-WF-NNN requirements from Plans/). CLAUDE.md states "Specs are source of truth — implementation traces to specs, never the other way around." Either the platform spec describes planned work (and must be labelled as such), or it represents massive abandoned scope.
- **Recommendation:** Formally designate `dev-workflow-platform.md` as `[STATUS: PLANNED — not yet implemented]` or `[STATUS: ARCHIVED]`. If it is active, all 74 FRs are P1 unimplemented requirements.
- **Cross-ref:** requirements-reviewer for classification; TheFixer if implementation is required

---

### QO-003: Traceability Enforcer Blind to Specifications/ Directory
- **Severity:** P2
- **Category:** spec-drift
- **File:** `tools/traceability-enforcer.py:40` (`get_active_requirements` function)
- **Detail:** The enforcer uses a "most recently modified `requirements.md` in `Plans/`" heuristic. It never scans `Specifications/`. This means any FR introduced in `Specifications/dev-workflow-platform.md` — whether active or not — receives zero automated coverage enforcement. The tool passes with a green ✅ while 74 FRs from the primary spec directory remain completely untracked. The CLAUDE.md testing rules reference `python3 tools/traceability-enforcer.py` as a gate, so agents trust its green output as proof of full coverage.
- **Recommendation:** Extend the enforcer with a `--specs` flag to scan `Specifications/*.md`. Add a CI step that fails if the enforcer is not run against the main spec file. At minimum, document the scope limitation prominently in `tools/README.md`.
- **Cross-ref:** TheFixer

---

### QO-004: Duplicate Logger Abstraction
- **Severity:** P3
- **Category:** architecture-violation
- **Files:**
  - `Source/Backend/src/utils/logger.ts` — real structured logger
  - `Source/Backend/src/logger.ts` — compatibility shim re-exporting utils/logger
- **Detail:** Two files exist for one concern. `src/logger.ts` was created as a compatibility wrapper because different coder agents used `import logger from '../logger'` vs `import { logger } from '../utils/logger'`. The shim normalizes the call signature (string vs object argument). This creates a two-hop call chain for every log line and makes it unclear which file to maintain. CLAUDE.md requires a single logger abstraction.
- **Recommendation:** Consolidate: update all imports to point to `src/utils/logger.ts` directly. Remove `src/logger.ts`. Adjust the logger to handle both string and object arguments natively.

---

### QO-005: ESLint Exhaustive-Deps Suppressions in Production Code
- **Severity:** P3
- **Category:** pattern-violation
- **Files:**
  - `Source/Frontend/src/hooks/useWorkItems.ts:63`
  - `Source/Frontend/src/components/DependencyPicker.tsx:82`
- **Detail:** Two `eslint-disable-next-line react-hooks/exhaustive-deps` suppressions in production source. CLAUDE.md architecture rule prohibits disabled linting rules. Both suppressions are on `useEffect` dependency arrays — the hooks list individual filter primitives manually instead of including the whole filters object, to avoid infinite re-renders. This is a code smell; the correct fix is to stabilize the dependency reference with `useCallback`/`useMemo`.
- **Recommendation:** Wrap the relevant callbacks/values in `useCallback`/`useMemo` and remove the suppressions.

---

### QO-006: Frontend Custom Hooks Lack Dedicated Unit Tests
- **Severity:** P2
- **Category:** untested
- **Files:**
  - `Source/Frontend/src/hooks/useDashboard.ts` — no test file
  - `Source/Frontend/src/hooks/useWorkItems.ts` — no test file
- **Detail:** Both hooks were modified in the last 14 days (all source is recent) and contain non-trivial logic: pagination state, optimistic refresh, cancellation tokens, and filter composition. They are exercised indirectly by page-level component tests, but have no isolated unit tests. CLAUDE.md requires every FR to have a test with `// Verifies:` comments; the hooks implement FR-WF-009, FR-WF-010, and FR-WF-011 logic without standalone test coverage.
- **Recommendation:** Add `Source/Frontend/tests/hooks/useDashboard.test.ts` and `tests/hooks/useWorkItems.test.ts` using `renderHook` from `@testing-library/react`.

---

### QO-007: api-client.test.ts Only Covers Dependency API Functions
- **Severity:** P3
- **Category:** untested
- **File:** `Source/Frontend/tests/api-client.test.ts`
- **Detail:** The file is tagged `Verifies: FR-dependency-api-client` and only tests the dependency-related methods (`addDependency`, `removeDependency`, `setDependencies`, `checkReadiness`, `searchWorkItems`). The core CRUD functions (create, list, get, patch, delete) and all workflow action functions (route, assess, approve, reject, dispatch) have no direct API client unit tests. These are tested implicitly through component tests, but isolated client tests make refactoring safer.
- **Recommendation:** Extend `api-client.test.ts` with tests for core CRUD and workflow API methods. Add `Verifies: FR-WF-002, FR-WF-006` comments.

---

### QO-008: DebugPortalPage Has No Tests
- **Severity:** P4
- **Category:** untested
- **File:** `Source/Frontend/src/pages/DebugPortalPage.tsx`
- **Detail:** Thin page (renders an iframe with `VITE_PORTAL_URL`), but no test file exists. All other pages have test coverage.
- **Recommendation:** Add a minimal smoke test verifying the iframe renders with the correct `src` attribute.

---

```json
{
  "audit_date": "2026-12-26",
  "grade": "C",
  "spec_coverage_overall_pct": 15.2,
  "spec_coverage_enforcer_pct": 100.0,
  "spec_coverage_specifications_dir_pct": 0.0,
  "total_frs_in_specs": 87,
  "frs_traced_in_source": 13,
  "frs_untraced": 74,
  "findings": [
    { "id": "QO-001", "severity": "P1", "category": "architecture-violation", "title": "Routes call store directly — service layer bypassed", "files": ["Source/Backend/src/routes/workItems.ts", "Source/Backend/src/routes/workflow.ts", "Source/Backend/src/routes/intake.ts"] },
    { "id": "QO-002", "severity": "P1", "category": "spec-drift",             "title": "dev-workflow-platform.md FR-001–FR-069 unimplemented (74 FRs)", "files": ["Specifications/dev-workflow-platform.md"] },
    { "id": "QO-003", "severity": "P2", "category": "spec-drift",             "title": "Traceability enforcer never scans Specifications/ directory", "files": ["tools/traceability-enforcer.py"] },
    { "id": "QO-004", "severity": "P3", "category": "architecture-violation", "title": "Duplicate logger abstraction (utils/logger + compatibility shim)", "files": ["Source/Backend/src/logger.ts", "Source/Backend/src/utils/logger.ts"] },
    { "id": "QO-005", "severity": "P3", "category": "pattern-violation",      "title": "ESLint exhaustive-deps suppressions in production source", "files": ["Source/Frontend/src/hooks/useWorkItems.ts:63", "Source/Frontend/src/components/DependencyPicker.tsx:82"] },
    { "id": "QO-006", "severity": "P2", "category": "untested",               "title": "Custom hooks useDashboard / useWorkItems lack dedicated tests", "files": ["Source/Frontend/src/hooks/useDashboard.ts", "Source/Frontend/src/hooks/useWorkItems.ts"] },
    { "id": "QO-007", "severity": "P3", "category": "untested",               "title": "api-client.test.ts only covers dependency methods", "files": ["Source/Frontend/tests/api-client.test.ts"] },
    { "id": "QO-008", "severity": "P4", "category": "untested",               "title": "DebugPortalPage has no tests", "files": ["Source/Frontend/src/pages/DebugPortalPage.tsx"] }
  ],
  "p1_count": 2,
  "p2_count": 2,
  "p3_count": 3,
  "p4_count": 1,
  "escalations": [],
  "architecture_rules_checked": [
    "No direct DB calls from route handlers",
    "Shared types single source of truth",
    "Every FR needs a test with Verifies comment",
    "No hardcoded secrets",
    "No console.log in production source",
    "No disabled linting rules",
    "Never swallow errors silently",
    "New routes must have observability"
  ],
  "architecture_rules_passed": ["No hardcoded secrets", "No console.log in production source", "Structured logging used", "Prometheus metrics present", "Error handler consistent shape", "No empty catch blocks"],
  "architecture_rules_violated": ["No direct DB calls from route handlers (workItems.ts, workflow.ts, intake.ts)", "No disabled linting rules (2 eslint-disable comments)"]
}
```

---

**Grade: C** — 2 P1s and 2 P2s present. Grading config requires zero P1s for A/B; with 2 P1s the floor is C. Spec coverage at 15% (against full spec inventory) fails the 40% minimum for C, but the enforcer's 100% coverage of its scoped check is acknowledged.

**Routing:**
- QO-001 → **TheFixer** (WorkItemService extraction)
- QO-002 → **requirements-reviewer** (spec status classification)
- QO-003 → **TheFixer** (enforcer extension)
- QO-004/005/007/008 → **TheFixer** (code cleanup)
- QO-006 → **TheFixer** (test coverage)
