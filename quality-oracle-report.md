---

## Quality Oracle Audit: 2026-12-30 — Grade **C**

---

### Spec Coverage

| Scope | FRs | Traced | Coverage |
|-------|-----|--------|----------|
| `Plans/self-judging-workflow/requirements.md` *(enforcer target)* | 13 | 13 | **100%** ✅ |
| `Specifications/dev-workflow-platform.md` *(CLAUDE.md "most critical docs")* | 77 | 0 | **0%** ❌ |
| **Combined** | **90** | **13** | **14.4%** |

---

### Findings

#### QO-001 · P2 · spec-drift — Specifications/ FRs Have Zero Implementation Coverage
`Specifications/dev-workflow-platform.md` defines 77 FRs (FR-001–069) for a **SQLite-backed feature request + bug report platform**. The actual codebase implements an entirely different system: an **in-memory work item workflow engine** (FR-WF-001–013). These are two different products. No source file contains a `// Verifies: FR-NNN` comment that maps to any Specifications/ requirement. CLAUDE.md says `Specifications/` is "The most critical documents" and the invariant "implementation traces to specs" is broken.

**Root cause**: `tools/traceability-enforcer.py` only scans `Plans/**/requirements.md`, never `Specifications/`. The traceability gate passes but is measuring the wrong target.

**Fix options**: (1) Update/archive `Specifications/dev-workflow-platform.md` to reflect the pivot to the workflow engine, (2) add enforcer support for `--specs-dir Specifications/`.

---

#### QO-002 · P2 · architecture-violation — Route Handlers Access Store Directly
Three route files violate the **"No direct DB calls from route handlers"** rule:
- `Source/Backend/src/routes/workItems.ts:12` — `import * as store from '../store/workItemStore'`
- `Source/Backend/src/routes/workflow.ts:15` — same
- `Source/Backend/src/routes/intake.ts:4` — same

The `workItemStore` is the persistence layer. Routes that call it bypass the service abstraction (compare: `router.ts`, `assessment.ts`, `dependency.ts` correctly abstract over the store). Business logic mixed into route handlers becomes impossible to test or reuse in isolation.

---

#### QO-003 · P3 · test-coverage — Duplicate Test Files
Four test files exist for two components:
- `tests/WorkItemDetailPage.test.tsx` (368 lines) **and** `tests/pages/WorkItemDetailPage.test.tsx` (393 lines)
- `tests/WorkItemListPage.test.tsx` (286 lines) **and** `tests/pages/WorkItemListPage.test.tsx` (262 lines)

The `tests/pages/` versions are newer and broader. Canonicalize on those; delete the root-level duplicates.

---

#### QO-004 · P3 · pattern-violation — ESLint Suppressions Without Rationale
- `Source/Frontend/src/components/DependencyPicker.tsx:82`
- `Source/Frontend/src/hooks/useWorkItems.ts:63`

Both use `// eslint-disable-next-line react-hooks/exhaustive-deps` without explaining why the dep is excluded. These are common sources of stale-closure bugs.

---

#### QO-005 · P3 · pattern-violation — Silent JSON Parse Error in API Client
`Source/Frontend/src/api/client.ts:26`:
```ts
const body = await response.json().catch(() => ({}));
```
Swallows parse errors silently. Per CLAUDE.md: *"Never swallow errors silently."* A malformed error response (e.g., HTML 502) becomes an empty object with no log trace.

---

#### QO-006 · P3 · spec-drift — Traceability Enforcer Scope Blindspot
`tools/traceability-enforcer.py` has a `most-recently-modified` fallback: whichever `Plans/*/requirements.md` was touched last becomes the active target. With 7+ plan requirement files, CI coverage silently shifts without any explicit configuration. The enforcer has no awareness of `Specifications/`.

---

### Architecture Rule Checklist

| Rule | Status |
|------|--------|
| Specs are source of truth | ❌ Specifications/ untraced |
| No direct DB calls from route handlers | ❌ 3 route files |
| Shared types single source of truth | ✅ |
| Every FR needs a test with Verifies comment | ✅ (Plans-level) |
| No hardcoded secrets | ✅ |
| No `console.log` in production source | ✅ |
| New routes have observability | ✅ |
| Never swallow errors silently | ⚠️ api/client.ts:26 |

**Findings saved to:** `Teams/TheInspector/findings/audit-2026-12-30-C.md`  
**Learnings updated:** `Teams/TheInspector/learnings/quality-oracle.md`
