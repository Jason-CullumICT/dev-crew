# Quality Oracle Audit — 2026-12-17

**Auditor:** quality-oracle  
**Scope:** Full audit — spec-drift, traceability, architecture compliance, test quality, pattern enforcement  
**Config:** `Teams/TheInspector/inspector.config.yml`

---

## Spec Coverage Summary

| Plan / Spec | FRs Defined | FRs Traced | Coverage |
|-------------|------------|-----------|----------|
| Plans/self-judging-workflow | 13 (FR-WF-001 to FR-WF-013) | 13 | **100%** |
| Plans/dependency-linking | 16 (FR-dependency-\*) | 15 | **94%** (1 open: FR-dependency-seed) |
| Plans/dev-workflow-platform | 32 (FR-001 to FR-032) | 32 (in `portal/`) | **100%** in portal — **0%** in enforcer scan ⚠ |
| Specifications/workflow-engine.md | 0 (no FR IDs) | n/a | n/a — domain narrative only |
| Specifications/tiered-merge-pipeline.md | see spec | not scanned | n/a |

**Traceability enforcer verdict (default run):** PASSED ✅ (against Plans/self-judging-workflow — 13/13)  
**Traceability enforcer verdict (dev-workflow-platform):** ❌ FAIL — reports 34 missing; root cause is enforcer does not scan `portal/`

---

## Findings

### QO-001: Traceability Enforcer Blind to `portal/` — False Failure on Platform Plan

- **Severity:** P2
- **Category:** spec-drift / tool-misconfiguration
- **File:** `tools/traceability-enforcer.py` (line 76), `Teams/TheInspector/inspector.config.yml` (line 42)
- **Detail:**  
  `tools/traceability-enforcer.py` hardcodes `source_dirs = ["Source", "E2E"]`. The `portal/` directory is a fully separate application that implements `FR-001` through `FR-095+` (1074 `Verifies:` comments confirmed). When the enforcer is run against `Plans/dev-workflow-platform/requirements.md` it reports 34 requirements as `[MISSING]`, all of which are actually traced in `portal/`. This is a **false failure** that:
  - Erodes trust in the traceability gate
  - Would cause any CI pipeline running `--plan dev-workflow-platform` to report incorrect failures
  - Hides the true coverage number for the portal app
- **Recommendation:** Add `"portal"` to `source_dirs` in `traceability-enforcer.py` (line 77), and reflect this in `inspector.config.yml` `source.dirs`. Alternatively, store a `portal.inspector.config.yml` with its own enforcer invocation for the portal app.
- **Cross-ref:** TheFixer for the `traceability-enforcer.py` fix

---

### QO-002: Architecture Violation — Route Handlers Directly Access the Data Store

- **Severity:** P2
- **Category:** architecture-violation
- **Files:**
  - `Source/Backend/src/routes/workItems.ts` — lines 44, 73, 79, 89, 134, 142
  - `Source/Backend/src/routes/workflow.ts` — lines 44, 71, 99, 119, 155, 175, 217, 269, 317, 359
  - `Source/Backend/src/routes/intake.ts` — lines 19, 42
- **Detail:**  
  CLAUDE.md rule states: *"No direct DB calls from route handlers — use the service layer."* All three route files import `* as store from '../store/workItemStore'` and call methods such as `store.findById()`, `store.updateWorkItem()`, `store.createWorkItem()`, and `store.softDelete()` directly. The `workItemStore` is the in-memory data layer (analogous to a database). Business logic (approve, reject, dispatch state transitions, soft-delete) is scattered across route handlers instead of being encapsulated in services.
  
  `workflow.ts` partially uses services (`routeWorkItem`, `assessWorkItem`, `assignTeam`, `setDependencies`) but falls back to direct store writes for approve/reject/dispatch state updates — the most critical state machine transitions.
  
- **Failure scenario:** A developer adds a new approve pathway. Because approval logic is scattered across the route handler rather than in `approvalService`, the new path skips change-history recording (`buildChangeEntry`) and metrics emission — creating invisible state corruption.
- **Recommendation:** Create thin service wrappers (`approveWorkItem`, `rejectWorkItem`, `dispatchWorkItem`) that encapsulate store + metric + history calls. Route handlers should call services only.
- **Cross-ref:** TheFixer for refactor

---

### QO-003: FR-dependency-seed Unimplemented — Open Requirement with No Trace

- **Severity:** P2
- **Category:** spec-drift
- **File:** `Plans/dependency-linking/requirements.md` (status table, FR-dependency-seed row)
- **Detail:**  
  `FR-dependency-seed` requires an idempotent seeding script at `portal/Backend/src/database/seed.ts` that inserts 9 known dependency relationships on server startup. No `seed.ts` file exists in `portal/Backend/src/database/` or anywhere else in the repository. The requirements.md status table has marked this as `❌ Missing` and it was noted as remaining work in the scoping plan.
  
  Without seed data, a fresh environment has no dependency links — making the dependency feature untestable end-to-end without manual setup.
- **Recommendation:** Implement `portal/Backend/src/database/seed.ts` with the 9 relationships listed in the FR-dependency-seed spec. Add `// Verifies: FR-dependency-seed` comments.
- **Cross-ref:** TheFixer (backend coder, estimated S-weight)

---

### QO-004: Requirements Status Table Stale — False Backlog Items

- **Severity:** P3
- **Category:** spec-drift / documentation-stale
- **File:** `Plans/dependency-linking/requirements.md` (lines ~39, 53)
- **Detail:**  
  The requirements status table marks two FRs as `❌ Missing` that ARE implemented:
  
  1. **FR-dependency-api-types** — marked Missing (`UpdateBugInput`/`UpdateFeatureRequestInput` lack `blocked_by`; `as any` cast). However `Source/Backend/tests/services/types.test.ts:1` has `// Verifies: FR-dependency-types, FR-dependency-schema, FR-dependency-api-types` with 3 test cases. The status table was written against `portal/` paths and hasn't been updated to reflect the `Source/` implementation.
  
  2. **FR-dependency-frontend-tests** — marked Missing (DependencySection.test.tsx and BlockedBadge.test.tsx do not exist). Both files NOW EXIST at `Source/Frontend/tests/components/DependencySection.test.tsx` and `Source/Frontend/tests/components/BlockedBadge.test.tsx`. `Source/Frontend/tests/integration.test.tsx:1` also carries `// Verifies: FR-dependency-frontend-tests`.
  
  Stale status tables create false backlog items and mislead future agents into re-implementing already-done work.
- **Recommendation:** Update the requirements status table rows for FR-dependency-api-types and FR-dependency-frontend-tests to `✅ Done` with current file paths. Add a note that implementation landed in `Source/` (not the original `portal/` target).

---

### QO-005: Traceability Config Regex Does Not Match Actual Code Patterns

- **Severity:** P3
- **Category:** spec-drift / tool-misconfiguration
- **File:** `Teams/TheInspector/inspector.config.yml` (line 36)
- **Detail:**  
  `inspector.config.yml` configures `traceability: "FR-\\d+"` as the pattern for requirement IDs. The actual `Verifies:` comments in `Source/` use:
  - `FR-WF-001` through `FR-WF-013` (self-judging workflow)
  - `FR-dependency-*` (dependency linking, non-numeric)
  
  The regex `FR-\d+` matches only bare `FR-123` patterns (which belong to `portal/`) but would not match `FR-WF-\d+` or `FR-dependency-*`. Any tooling or regex-based grep scan that relies on the config's pattern to find traceability comments in `Source/` will return zero matches, incorrectly implying zero coverage.
- **Recommendation:** Update `inspector.config.yml` traceability pattern to `FR-[A-Z0-9-]+` (or `FR-[A-Za-z0-9-]+`) to cover all in-use FR ID formats. Consider maintaining separate patterns per app:
  - `portal/` → `FR-\d+`
  - `Source/` → `FR-WF-\d+` and `FR-dependency-\w+`

---

### QO-006: `eslint-disable-next-line` in Production Frontend Code

- **Severity:** P3
- **Category:** pattern-violation
- **Files:**
  - `Source/Frontend/src/hooks/useWorkItems.ts:63`
  - `Source/Frontend/src/components/DependencyPicker.tsx:82`
- **Detail:**  
  Both files suppress `react-hooks/exhaustive-deps` with `// eslint-disable-next-line`. This lint rule exists to prevent stale closure bugs in React — missing dependencies can cause hooks to reference outdated values silently.
  
  Suppression comments indicate the dependency arrays are knowingly incomplete. This is a code smell that should either be:
  - Fixed properly (add the missing dependency and handle the effect correctly), or
  - Accompanied by a detailed comment explaining why the suppression is intentional and safe
- **Recommendation:** Audit both suppressions. If the dependency genuinely cannot be added (e.g., a function reference that changes on every render), extract it with `useCallback`; otherwise add it to the deps array.

---

### QO-007: E2E Test Suite Has No Working `npm test` Command

- **Severity:** P4
- **Category:** test-coverage
- **File:** `Source/E2E/package.json` (line 10)
- **Detail:**  
  `Source/E2E/package.json` defines `"test": "echo \"Error: no test specified\" && exit 1"`. When `npm test --workspaces` is run (the verification gate from CLAUDE.md), this command will exit with code 1 and suppress the workspace's E2E test execution. While E2E tests are configured via `playwright.config.ts` and `playwright.pipeline.config.ts`, they are not reachable via the standard `npm test` pipeline gate.
- **Recommendation:** Update `Source/E2E/package.json` test script to `"test": "playwright test"` (or `npx playwright test`). Ensure the gate considers Playwright's exit code.

---

## Pattern Enforcement Results

| Check | Result |
|-------|--------|
| `console.log` in production source | ✅ CLEAN — only `logger.ts:1` has it as a comment explaining the rule |
| Hardcoded secrets / credentials | ✅ CLEAN — none found |
| Empty catch blocks | ✅ CLEAN — all catch blocks log with full context |
| `eslint-disable` suppressions | ⚠ 2 instances (QO-006) |
| `@ts-ignore` / `@ts-nocheck` | ✅ CLEAN |
| Files > 500 lines | ✅ CLEAN — largest is `WorkItemDetailPage.tsx` at 426 lines |
| TODO/FIXME/HACK in production | ✅ CLEAN — none found |

---

## Traceability Summary

```
Source/ app (FR-WF-* + FR-dependency-*):
  Plans/self-judging-workflow:   13/13 = 100% ✅
  Plans/dependency-linking:      15/16 = 94%  (FR-dependency-seed missing)

portal/ app (FR-NNN):
  Plans/dev-workflow-platform:   32/32 = 100% ✅ (enforcer cannot verify — QO-001)

Overall estimated coverage:  ~97% of actively-planned requirements
```

---

## Suggested Escalation

| Finding | Route To |
|---------|---------|
| QO-001 (enforcer scan fix) | TheFixer — small code change to `traceability-enforcer.py` |
| QO-002 (architecture violation) | TheFixer — backend service layer refactor |
| QO-003 (FR-dependency-seed) | TheFixer — backend coder, portal app |
| QO-004 (stale status table) | Solo session — docs-only update |
| QO-005 (config regex) | Solo session — config update |

---

```json
{
  "audit_date": "2026-12-17",
  "auditor": "quality-oracle",
  "grade": "B",
  "spec_coverage_pct": 97,
  "findings": [
    {"id": "QO-001", "severity": "P2", "category": "tool-misconfiguration", "title": "Enforcer blind to portal/ — false failures on dev-workflow-platform plan"},
    {"id": "QO-002", "severity": "P2", "category": "architecture-violation", "title": "Route handlers call store directly (3 files, 20+ violations)"},
    {"id": "QO-003", "severity": "P2", "category": "spec-drift", "title": "FR-dependency-seed unimplemented"},
    {"id": "QO-004", "severity": "P3", "category": "doc-stale", "title": "Dependency-linking requirements status table stale (2 false negatives)"},
    {"id": "QO-005", "severity": "P3", "category": "tool-misconfiguration", "title": "Config traceability regex FR-\\d+ mismatches actual FR-WF-* / FR-dependency-* patterns"},
    {"id": "QO-006", "severity": "P3", "category": "pattern-violation", "title": "eslint-disable-next-line in 2 production frontend files"},
    {"id": "QO-007", "severity": "P4", "category": "test-coverage", "title": "E2E test suite has no working npm test command"}
  ],
  "p1_count": 0,
  "p2_count": 3,
  "p3_count": 3,
  "p4_count": 1,
  "grading_basis": "0 P1, 3 P2 → grade B per inspector.config.yml (max_p2: 8)"
}
```
