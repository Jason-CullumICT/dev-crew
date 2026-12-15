---

## Quality Oracle Findings

**Audit date:** 2026-12-15  
**Config:** `Teams/TheInspector/inspector.config.yml`  
**Mode:** Full static audit

---

### Spec Coverage: ~26%

| Specification | FR Count | Traced | Coverage |
|---|---|---|---|
| `Plans/self-judging-workflow/requirements.md` | 13 (FR-WF-*) | 13 | ✅ 100% |
| `Plans/dependency-linking/requirements.md` | ~16 (FR-dependency-*) | ~12 | ⚠️ ~75% |
| `Specifications/dev-workflow-platform.md` | 69 (FR-001–FR-049+) | 0 | ❌ **0%** |

> The traceability enforcer (`python3 tools/traceability-enforcer.py`) reports **PASSED** — but only scans `Plans/self-judging-workflow/requirements.md` (the most-recently-modified plan). It never touches `Specifications/`. This is false confidence at the gate.

---

### QO-001 — Route Handlers Bypass the Service Layer
- **Severity:** P1
- **Category:** architecture-violation
- **Files:**
  - `Source/Backend/src/routes/workItems.ts:12` — `import * as store` → 6 direct `store.*` calls
  - `Source/Backend/src/routes/workflow.ts:15` — `import * as store` → 10 direct `store.*` calls
  - `Source/Backend/src/routes/intake.ts:4` — `import * as store`
- **Detail:** CLAUDE.md states _"No direct DB calls from route handlers — use the service layer."_ All three route files import `workItemStore` directly and call `store.get`, `store.set`, `store.list`, etc. Business logic and store mutation live inside request handlers rather than in services. This violates the layering contract and makes isolated unit testing of logic impossible.
- **Recommendation:** Introduce or extend a `WorkItemService` (analogous to `assessment.ts`, `router.ts`) that wraps all store operations. Route handlers should call service functions only.
- **Cross-ref:** TheFixer for remediation

---

### QO-002 — Traceability Enforcer Has a Blind Scope
- **Severity:** P1
- **Category:** spec-drift
- **File:** `tools/traceability-enforcer.py:49`
- **Detail:** The enforcer selects requirements via _"most recently modified `requirements.md` in `Plans/`"_. It never reads `Specifications/*.md`. Running it shows `PASSED` while 69 requirements in `Specifications/dev-workflow-platform.md` and 0 requirements in `Specifications/workflow-engine.md` go completely unchecked. The verification gate is structurally incomplete.
- **Recommendation:** Extend the enforcer to also accept a `--specs-dir` flag (or hardcode `Specifications/` as a secondary scan target). At minimum, add a warning when `Specifications/` FR IDs exist that have no `Verifies:` counterpart anywhere in `Source/`.
- **Cross-ref:** solo-session owns `tools/`

---

### QO-003 — `Specifications/dev-workflow-platform.md` Describes an Unimplemented Product
- **Severity:** P1
- **Category:** spec-drift
- **File:** `Specifications/dev-workflow-platform.md`
- **Detail:** This spec (69 requirements, FR-001 through FR-049+) describes a different product: a full dev-platform with FeatureRequest APIs, BugReport CRUD, DevelopmentCycle management, CI/CD simulation, Learnings, Features, and Approvals. **None of these subsystems exist in `Source/`**. The actual implementation is the Self-Judging Workflow Engine (`Specifications/workflow-engine.md` + `Plans/self-judging-workflow/`). The original spec was superseded but was never marked `[SUPERSEDED]`, archived, or replaced. Any agent reading `Specifications/` as _domain truth_ will plan work for a product that is not being built.
- **Recommendation:** Mark the spec superseded at the top (e.g., `> **STATUS: SUPERSEDED — replaced by Specifications/workflow-engine.md**`) or move it to `docs/archive/`. Ensure `Specifications/` only contains specs that apply to the _current_ product.
- **Cross-ref:** requirements-reviewer for ownership; this is a P1 spec-integrity issue

---

### QO-004 — Duplicate Frontend Test Files for Two Page Components
- **Severity:** P2
- **Category:** test-coverage
- **Files:**
  - `Source/Frontend/tests/WorkItemDetailPage.test.tsx` ← older version
  - `Source/Frontend/tests/pages/WorkItemDetailPage.test.tsx` ← newer, more comprehensive
  - `Source/Frontend/tests/WorkItemListPage.test.tsx` ← older version
  - `Source/Frontend/tests/pages/WorkItemListPage.test.tsx` ← newer
- **Detail:** Both root-level files and `pages/` subdirectory files `describe('WorkItemDetailPage', …)` / `describe('WorkItemListPage', …)`. Both run in the test suite. The root-level files use fewer type imports and older mock patterns; the `pages/` versions import proper `WorkItem` types and cover more cases. Having duplicates inflates reported test count, may produce conflicting coverage data, and creates confusion about which file is authoritative.
- **Recommendation:** Delete the older root-level test files (`tests/WorkItemDetailPage.test.tsx`, `tests/WorkItemListPage.test.tsx`) and keep only the `tests/pages/` versions.
- **Cross-ref:** TheFixer

---

### QO-005 — E2E `npm test` Script Fails by Design
- **Severity:** P2
- **Category:** test-coverage
- **File:** `Source/E2E/package.json:10`
- **Detail:** The E2E workspace has `"test": "echo \"Error: no test specified\" && exit 1"`. The CLAUDE.md verification gate runs `npm test --workspaces --if-present`. The `--if-present` flag does NOT suppress packages that have a `test` script already defined — the E2E script exists, so it runs and exits non-zero. This breaks the verification gate every time it is executed. Playwright config exists at `playwright.config.ts` and has E2E tests wired, but the `package.json` script doesn't invoke them.
- **Recommendation:** Change the E2E `test` script to `"playwright test"` (or `"npx playwright test"`) so it actually runs the Playwright suite, or remove the script key entirely to let `--if-present` skip it.
- **Cross-ref:** solo-session (owns `platform/` and infrastructure scripts); E2E belongs to the full-stack scope

---

### QO-006 — `Plans/dependency-linking/requirements.md` Implementation Delta Is Stale
- **Severity:** P2
- **Category:** spec-drift
- **File:** `Plans/dependency-linking/requirements.md` (Implementation Delta table)
- **Detail:** The delta table marks `FR-dependency-frontend-tests` as `❌ Missing` ("DependencySection.test.tsx and BlockedBadge.test.tsx do not exist"). In fact both files now exist at `Source/Frontend/tests/components/DependencySection.test.tsx` and `Source/Frontend/tests/components/BlockedBadge.test.tsx`. The table also references `portal/` paths throughout (e.g., `portal/Frontend/src/api/client.ts`) — that directory does not exist; the implementation lives under `Source/`. A stale delta misleads agents picking up this plan about what work remains.
- **Recommendation:** Update the Implementation Delta table: mark `FR-dependency-frontend-tests` as ✅ Done, correct all `portal/` path references to `Source/`, and audit each remaining `❌ Missing` row against current `Source/` contents.
- **Cross-ref:** requirements-reviewer

---

### QO-007 — Two `eslint-disable-next-line react-hooks/exhaustive-deps` Suppressions
- **Severity:** P3
- **Category:** pattern-violation
- **Files:**
  - `Source/Frontend/src/hooks/useWorkItems.ts:63`
  - `Source/Frontend/src/components/DependencyPicker.tsx:82`
- **Detail:** Both suppress `react-hooks/exhaustive-deps`, the React rule that catches stale closures and missing effect dependencies. These are intentional suppressions (no comment explaining why), which may hide subtle bugs where effects or callbacks do not re-run when their dependencies change.
- **Recommendation:** Add an inline comment explaining why the dep is intentionally excluded. If the exclusion is not intentional, fix the missing dependency properly.
- **Cross-ref:** TheFixer for cleanup

---

### JSON Summary

```json
{
  "audit_date": "2026-12-15",
  "spec_coverage": {
    "self_judging_workflow": "100%",
    "dependency_linking": "~75%",
    "dev_workflow_platform_spec": "0%",
    "effective_overall": "~26%"
  },
  "findings": [
    {
      "id": "QO-001",
      "title": "Route handlers bypass service layer",
      "severity": "P1",
      "category": "architecture-violation",
      "files": ["Source/Backend/src/routes/workItems.ts", "Source/Backend/src/routes/workflow.ts", "Source/Backend/src/routes/intake.ts"],
      "escalate_to": "TheFixer"
    },
    {
      "id": "QO-002",
      "title": "Traceability enforcer never scans Specifications/",
      "severity": "P1",
      "category": "spec-drift",
      "files": ["tools/traceability-enforcer.py"],
      "escalate_to": "solo-session"
    },
    {
      "id": "QO-003",
      "title": "dev-workflow-platform.md describes superseded/unimplemented product",
      "severity": "P1",
      "category": "spec-drift",
      "files": ["Specifications/dev-workflow-platform.md"],
      "escalate_to": "requirements-reviewer"
    },
    {
      "id": "QO-004",
      "title": "Duplicate test files for WorkItemDetailPage and WorkItemListPage",
      "severity": "P2",
      "category": "test-coverage",
      "files": ["Source/Frontend/tests/WorkItemDetailPage.test.tsx", "Source/Frontend/tests/WorkItemListPage.test.tsx"],
      "escalate_to": "TheFixer"
    },
    {
      "id": "QO-005",
      "title": "E2E package.json test script exits with error — breaks verification gate",
      "severity": "P2",
      "category": "test-coverage",
      "files": ["Source/E2E/package.json"],
      "escalate_to": "solo-session"
    },
    {
      "id": "QO-006",
      "title": "dependency-linking plan implementation delta is stale (wrong paths, wrong status)",
      "severity": "P2",
      "category": "spec-drift",
      "files": ["Plans/dependency-linking/requirements.md"],
      "escalate_to": "requirements-reviewer"
    },
    {
      "id": "QO-007",
      "title": "Two eslint-disable-next-line suppressions in production source",
      "severity": "P3",
      "category": "pattern-violation",
      "files": ["Source/Frontend/src/hooks/useWorkItems.ts", "Source/Frontend/src/components/DependencyPicker.tsx"],
      "escalate_to": "TheFixer"
    }
  ],
  "architecture_rules_checked": [
    {"rule": "No direct DB calls from route handlers", "status": "VIOLATED — QO-001"},
    {"rule": "Every FR needs a test with Verifies: comment", "status": "PARTIAL — FR-WF-* 100%, FR-001+ 0%"},
    {"rule": "No console.log in production source", "status": "PASS"},
    {"rule": "No hardcoded secrets", "status": "PASS"},
    {"rule": "All list endpoints return {data: T[]} wrappers", "status": "PASS (verified in routes)"},
    {"rule": "New routes must have observability", "status": "PASS (FR-WF-013 observability present)"},
    {"rule": "Never swallow errors silently", "status": "PASS (all catch blocks log or rethrow)"}
  ],
  "grade_estimate": "C",
  "grade_rationale": "3 P1 findings (exceeds grade-A/B P1 budget of 0); 3 P2 findings; spec coverage 26% (below B-grade minimum of 60%)"
}
```

---

**Learnings file updated:** `Teams/TheInspector/learnings/quality-oracle.md`

**Escalation routing:**
- QO-001, QO-004, QO-007 → **TheFixer** (code quality / test cleanup)
- QO-002, QO-005 → **solo-session** (tool and infrastructure scripts)
- QO-003, QO-006 → **requirements-reviewer** (spec ownership)
