---

## Quality Oracle Findings — 2026-12-22

**Grade: D** (3 P1 findings; enforcer misconfigured; major spec untrace)

---

### Spec Coverage: 22% overall / 89% for Source/'s own spec

| Specification | Requirements | Traced | Coverage |
|---|---|---|---|
| `workflow-engine.md` (FR-WF-*) | 13 | 13 | **100%** |
| `dependency-linking/requirements.md` | 15 | 12 | **80%** |
| `dev-workflow-platform.md` (FR-001–FR-069+) | 76 | 0 | **0%** |
| `tiered-merge-pipeline.md` (FR-TMP-*) | 10 | 0 | **0%** |
| **TOTAL** | **114** | **25** | **22%** |

> Source/ correctly implements its own spec (FR-WF-* + most FR-dependency-*) at **89%**. The 0% rows are for separate systems (`portal/` and `platform/`) whose FRs are not in scope for Source/.

---

### QO-001 — Traceability Enforcer Silently Misses 90% of Specs
- **Severity:** P1 | **Category:** tool-misconfiguration
- **File:** `tools/traceability-enforcer.py:49-57`
- **Detail:** The enforcer auto-detects the **most recently modified** `requirements.md` in `Plans/`. It picked up `Plans/self-judging-workflow/requirements.md` (13 FRs) and reported PASSED — while `Specifications/dev-workflow-platform.md` (76 FRs) and `Specifications/tiered-merge-pipeline.md` (10 FRs) were silently ignored. Every pipeline agent running the gate as written gets a false green on 86 untraced requirements.
- **Recommendation:** Update CLAUDE.md's verification gate to `python3 tools/traceability-enforcer.py --plan self-judging-workflow`, or extend the enforcer to scan all `Specifications/*.md` files.

---

### QO-002 — dev-workflow-platform.md: 76 Requirements Untraced
- **Severity:** P1 | **Category:** spec-drift
- **File:** `Specifications/dev-workflow-platform.md`
- **Detail:** FR-001 through FR-069 (the entire platform spec) have zero `// Verifies:` references in `Source/`. Source/ implements the workflow-engine spec instead. `Specifications/` is documented as "domain truth" but most of it has no implementation pointer. Confirmed by enforcer: `TRACEABILITY FAILURE: 76 requirements`.
- **Recommendation:** Mark `dev-workflow-platform.md` with an explicit status header (`<!-- Status: Future — implemented in portal/ -->`), or split `Specifications/` into `active/` and `planned/` subdirs.

---

### QO-003 — tiered-merge-pipeline.md: 10 FR-TMP-* Untraced
- **Severity:** P1 | **Category:** spec-drift
- **File:** `Specifications/tiered-merge-pipeline.md`
- **Detail:** FR-TMP-001 through FR-TMP-010 (Playwright E2E, auto-PR, AI review, auto-merge) have no `// Verifies:` references in `Source/` or `E2E/`. Implementation likely lives in `platform/` (orchestrator), which the enforcer never scans.
- **Recommendation:** Extend the enforcer to scan `platform/`, or annotate the spec to indicate its implementation location.

---

### QO-004 — Direct Store Imports in Route Handlers (Architecture Violation)
- **Severity:** P2 | **Category:** architecture-violation
- **Files:** `routes/workflow.ts:15`, `routes/workItems.ts:12`, `routes/intake.ts:4`
- **Detail:** All three route files `import * as store from '../store/workItemStore'` and call it directly — violating CLAUDE.md's rule "No direct DB calls from route handlers — use the service layer." Business logic is mixed with store access in route handlers, bypassing service-layer invariants.
- **Recommendation:** Extract store-touching logic into service functions. Routes should call services only. → **[ESCALATE → TheFixer]**

---

### QO-005 — 3 dependency-linking FRs Explicitly Open (Self-Documented)
- **Severity:** P2 | **Category:** spec-drift / untested
- **File:** `Plans/dependency-linking/requirements.md` (Implementation Delta)
- **Detail:** Three items documented as ❌ Missing: `FR-dependency-api-types` (unsafe `as any` cast in DependencyPicker), `FR-dependency-seed` (no seed.ts; missing dependency data on startup), `FR-dependency-frontend-tests` (DependencySection.test.tsx + BlockedBadge.test.tsx absent).
- **Recommendation:** Dispatch to TheFixer; all are S/M weight. → **[ESCALATE → TheFixer]**

---

### QO-006 — eslint-disable for react-hooks/exhaustive-deps (P3)
- **Files:** `DependencyPicker.tsx:82`, `hooks/useWorkItems.ts:63`
- **Detail:** Inline suppression of `react-hooks/exhaustive-deps` without documented rationale. Risk of stale closure bugs.

---

### QO-007 — DebugPortalPage.tsx Has Non-Standard Verifies Comment (P3)
- **File:** `Source/Frontend/src/pages/DebugPortalPage.tsx:1`
- **Detail:** `// Verifies: dev-crew debug portal — embedded container-test viewer` — not an `FR-XXX` ID. Cannot be traced to any spec requirement. Invisible to the enforcer.

---

**Pattern checks:** No `console.log`, no empty catch blocks, no hardcoded secrets, no `@ts-ignore`. No files > 500 lines. Two `eslint-disable` suppressions.

Full report saved to `Teams/TheInspector/findings/audit-2026-12-22-D.md`. Learnings updated at `Teams/TheInspector/learnings/quality-oracle.md`.
