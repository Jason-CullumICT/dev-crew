---

## Quality Oracle Findings

### Spec Coverage Summary

| Requirement Set | Total | Traced in Source | Coverage |
|----------------|-------|-----------------|----------|
| `Specifications/dev-workflow-platform.md` (FR-000–FR-069) | **70** | **0** | **0%** |
| `Plans/self-judging-workflow/requirements.md` (FR-WF-*) | 13 | 13 | 100% ✅ |
| `Specifications/` (FR-dependency-*) | 15 | ~14 | ~93% |

---

### QO-001: Specification Directory Is Completely Unimplemented — 70 Requirements at 0% Coverage
- **Severity:** P1
- **Category:** spec-drift
- **File:** `Specifications/dev-workflow-platform.md` (lines 337–482)
- **Detail:** `Specifications/dev-workflow-platform.md` defines **70 canonical requirement IDs** (FR-000 through FR-069) for a system encompassing feature request APIs, bug report APIs, development cycle management, pipeline orchestration, dashboard APIs, frontend pages, and OpenTelemetry tracing. **Not a single one of these FR-NNN IDs appears in any `// Verifies:` comment in `Source/`**. The source code instead implements a *different* product — a work-item routing/assessment workflow — traced to FR-WF-001–013 from `Plans/`. CLAUDE.md declares: *"Specifications are source of truth — implementation traces to specs, never the other way around."* That rule is violated for the entire Specifications/ tree.
- **Recommendation:** Either (a) write a `Plans/dev-workflow-platform/requirements.md` that maps FR-001–069 to source implementation and confirm they are truly implemented under different IDs, or (b) update `Specifications/dev-workflow-platform.md` to reflect what was actually built and retire the old FRs. The traceability enforcer must also be extended to check `Specifications/` FRs, not just Plans/.
- **Cross-ref:** TheFixer should evaluate whether `Specifications/dev-workflow-platform.md` is an aspirational/future-state spec or a spec for a product that was never built.

---

### QO-002: Traceability Enforcer Scope Blindspot — Specifications/ Is Never Checked
- **Severity:** P1
- **Category:** spec-drift / architecture-violation
- **File:** `tools/traceability-enforcer.py` (line 10–15, `get_active_requirements`)
- **Detail:** The enforcer targets `Plans/*/requirements.md` (most-recently-modified). It never reads `Specifications/`. When run as the CLAUDE.md verification gate, it emits **TRACEABILITY PASSED** while 70 specification FRs have zero source references. This creates a false green signal. Agents relying on the gate believe the system is fully traced when it is not.
- **Recommendation:** Add a second scan mode to the enforcer: extract FR-NNN IDs from all files in `Specifications/` and cross-reference against `Source/`. Report them separately as "spec-level coverage" vs "plan-level coverage."

---

### QO-003: Duplicate Logger Abstraction — Two Implementations, One Wrapper
- **Severity:** P2
- **Category:** architecture-violation
- **File:** `Source/Backend/src/logger.ts:1` and `Source/Backend/src/utils/logger.ts:1`
- **Detail:** Two logger files coexist: `src/utils/logger.ts` is the real structured JSON logger implementation; `src/logger.ts` wraps it with an adapter interface (`LoggerCompat`) to satisfy a different import signature used by workflow routes. This violates the architecture rule *"Shared types are single source of truth — no inline type re-definitions across layers."* Any routes/services that import from `src/logger.ts` get the wrapped version while others get the native one, risking inconsistent log format.
- **Recommendation:** Consolidate to a single logger module. If the wrapper interface is needed for compatibility, make the canonical module export both; delete the wrapper file and update all imports.

---

### QO-004: E2E Test Package Registered but Entirely Empty
- **Severity:** P2
- **Category:** untested
- **File:** `Source/E2E/package.json:10`
- **Detail:** `Source/E2E/package.json` declares `"test": "echo \"Error: no test specified\" && exit 1"`. Playwright is a dependency (`@playwright/test@^1.58.2`), and config files (`playwright.config.ts`, `playwright.pipeline.config.ts`) exist. But there are **no `.test.ts` or `.spec.ts` files** anywhere in `Source/E2E/`. The `design-qa-report.md` in the plan claims *"E2E tests cover all pages and the full workflow"* — this is false. Running `npm test` in the E2E workspace would fail.
- **Failure scenario:** CI runs `npm test --workspaces` → E2E workspace exits with error code 1. Or, more dangerously: CI skips E2E with `--if-present` and no one notices the gap.
- **Recommendation:** Either write Playwright tests for the documented E2E scenarios, or remove the package from the workspace and document the gap in the spec.

---

### QO-005: `FR-dependency-seed` Has No Source Traceability
- **Severity:** P2
- **Category:** spec-drift
- **File:** `Specifications/dev-workflow-platform.md:475`
- **Detail:** `FR-dependency-seed` requires idempotent seed data (BUG-0010 blocked-by dependencies, FR-0004–FR-0007 blocked-by chains). All other 14 `FR-dependency-*` IDs have corresponding `// Verifies:` comments in source. This one does not. Either the seed data was never implemented, or it was implemented without a traceability comment.
- **Recommendation:** Grep for seed logic in `Source/Backend/`; if found, add `// Verifies: FR-dependency-seed`; if not found, file a task with TheFixer.

---

### QO-006: `eslint-disable` Suppressions in Production Hooks — Potential Stale Closure Bugs
- **Severity:** P2
- **Category:** pattern-violation
- **File:** `Source/Frontend/src/hooks/useWorkItems.ts:63` and `Source/Frontend/src/components/DependencyPicker.tsx:82`
- **Detail:** Both files suppress `react-hooks/exhaustive-deps`. The rule catches stale closures — when a `useEffect` captures an outdated variable because a dependency was omitted. The suppress comment is used here with partial dep arrays, which means changes to omitted dependencies (e.g., callbacks, context values) won't retrigger the effect. This is the most common class of React data-staleness bugs.
- **Failure scenario:** A parent passes a new filter callback to `useWorkItems`. The hook's effect still holds a reference to the old callback because `filters` object identity changes but the array lists only primitive fields. Data displayed may be stale.
- **Recommendation:** Restructure the dependency arrays to be exhaustive, or memoize the relevant callbacks with `useCallback`. Do not suppress the warning.

---

### QO-007: Five Frontend Components/Pages Have No Test Files
- **Severity:** P3
- **Category:** untested
- **File:** `Source/Frontend/src/components/Layout.tsx`, `PriorityBadge.tsx`, `StatusBadge.tsx`, `TypeBadge.tsx`, `Source/Frontend/src/pages/DebugPortalPage.tsx`
- **Detail:** Four components and one page have no corresponding test file. These files are recently modified (all files in the repo were modified in the last 14 days). Architecture rule: *"Every FR needs a test with `// Verifies: FR-XXX` traceability comments."* These components map to FR-WF-009/010/011 (badge displays, layout shell, portal) but are unverified.
- **Recommendation:** Add RTL tests for each component. Priority: `StatusBadge` and `PriorityBadge` (used throughout list views and are visible to end users on every page load).

---

### QO-008: `Source/Shared/api-contracts.md` References FR-070–FR-085 — IDs That Don't Exist
- **Severity:** P3
- **Category:** spec-drift
- **File:** `Source/Shared/api-contracts.md:5`
- **Detail:** The file header states *"Status: WIP — dependency tracking feature [FR-070 through FR-085]"*. No spec file defines FR-070 through FR-085. These are dangling requirement references to a spec that was never written, or references to future work that was never formally specified.
- **Recommendation:** Either write the missing FR-070–085 requirements in `Specifications/` or update the api-contracts.md to reference the correct FR-dependency-* IDs.

---

### QO-009: `vite-env.d.ts` Has No Verifies Comment (P4 — Boilerplate File)
- **Severity:** P4
- **Category:** untested
- **File:** `Source/Frontend/src/vite-env.d.ts`
- **Detail:** Only production source file found with no `// Verifies:` comment. However, this is a standard Vite boilerplate type declaration file with no domain logic. The rule is technically violated but the risk is minimal.
- **Recommendation:** Either add `// Boilerplate — no business logic, traceability not applicable` or exempt `.d.ts` files in the traceability enforcer.

---

### Overall Grade: **D**

| Criterion | Threshold | Actual | Result |
|-----------|-----------|--------|--------|
| P1 findings | 0 | **2** | ❌ FAIL |
| P2 findings | ≤3 | 4 | ❌ FAIL |
| Spec coverage (Specifications/) | ≥80% | **0%** | ❌ FAIL |
| Spec coverage (Plans/) | ≥80% | 100% | ✅ PASS |

The plan-level implementation is clean and well-traced. The critical failure is the **complete absence of traceability between `Specifications/` and `Source/`** — the two requirement systems are disconnected, and the enforcer doesn't catch it.

---

```json
{
  "audit_date": "2026-12-11",
  "grade": "D",
  "spec_coverage": {
    "specifications_dir_fr_nnn": { "total": 70, "traced": 0, "pct": 0 },
    "plans_fr_wf": { "total": 13, "traced": 13, "pct": 100 },
    "fr_dependency": { "total": 15, "traced": 14, "pct": 93 }
  },
  "findings": [
    { "id": "QO-001", "severity": "P1", "category": "spec-drift", "title": "Specifications/ 70 FRs at 0% source coverage" },
    { "id": "QO-002", "severity": "P1", "category": "spec-drift", "title": "Traceability enforcer never checks Specifications/" },
    { "id": "QO-003", "severity": "P2", "category": "architecture-violation", "title": "Duplicate logger abstraction" },
    { "id": "QO-004", "severity": "P2", "category": "untested", "title": "E2E package empty — no test files" },
    { "id": "QO-005", "severity": "P2", "category": "spec-drift", "title": "FR-dependency-seed untraced in source" },
    { "id": "QO-006", "severity": "P2", "category": "pattern-violation", "title": "eslint-disable in hooks — stale closure risk" },
    { "id": "QO-007", "severity": "P3", "category": "untested", "title": "5 frontend components/pages with no tests" },
    { "id": "QO-008", "severity": "P3", "category": "spec-drift", "title": "api-contracts.md references nonexistent FR-070–085" },
    { "id": "QO-009", "severity": "P4", "category": "pattern-violation", "title": "vite-env.d.ts lacks Verifies comment (boilerplate)" }
  ],
  "escalations": []
}
```
