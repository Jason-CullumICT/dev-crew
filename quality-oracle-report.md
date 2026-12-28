## Quality Oracle Findings — Grade: **D**

Full report saved to `Teams/TheInspector/findings/audit-2026-12-28-D.md`.

---

### Spec Coverage

| Scope | FRs | Traced | Coverage |
|-------|-----|--------|----------|
| `Specifications/dev-workflow-platform.md` (FR-001–FR-069) | 69 | 0 | **0%** |
| `Plans/*/requirements.md` (FR-WF-*, FR-dependency-*) | 25 | 25 | **100%** |

The traceability enforcer reports PASS, but it only checks Plans. The canonical Specifications have **zero traceability links** in source.

---

### Findings

#### QO-001 · P1 · spec-drift
**Specifications FR-001–FR-069 entirely untraced in source**  
`Specifications/dev-workflow-platform.md` defines 69 domain FRs. Source code uses a parallel numbering scheme (`FR-WF-*`, `FR-dependency-*`) invented in plan files. The two systems never intersect — specs are functionally dead documents.  
*Fix: Converge IDs or formally deprecate Specifications as the requirements source and update CLAUDE.md.*

#### QO-002 · P2 · spec-drift
**Traceability enforcer ignores `Specifications/` entirely**  
`tools/traceability-enforcer.py` auto-selects the most recently modified `Plans/*/requirements.md`. It never reads `Specifications/`. Any CI run gives false green.  
*Fix: Extend enforcer with a `--specs` scan mode; add a CI step targeting `Specifications/dev-workflow-platform.md`.*

#### QO-003 · P2 · architecture-violation
**Route handlers call store directly — service layer bypassed**  
`workItems.ts`, `workflow.ts`, `intake.ts` import `store.*` directly (8+9+1 = 18 direct calls). CLAUDE.md rule: "No direct DB calls from route handlers — use the service layer."  
*Fix → TheFixer: Extract store calls into `workItemService.ts`.*

#### QO-004 · P2 · spec-drift
**Three open dependency-linking gaps documented in plan but unfixed**  
- `FR-dependency-api-types`: `blocked_by` missing from Update input types; frontend uses `as any`  
- `FR-dependency-seed`: No seed.ts file  
- `FR-dependency-frontend-tests`: `DependencySection.test.tsx` and `BlockedBadge.test.tsx` missing  
*Fix → TheFixer.*

#### QO-005 · P3 · untested
**7 frontend source files lack any test counterpart**  
`Layout.tsx`, `DebugPortalPage.tsx`, `PriorityBadge.tsx`, `StatusBadge.tsx`, `TypeBadge.tsx`, `useWorkItems.ts`, `useDashboard.ts` — all recently modified, none tested.

#### QO-006 · P3 · pattern-violation
**ESLint `react-hooks/exhaustive-deps` suppressed in 2 files**  
`useWorkItems.ts:63` and `DependencyPicker.tsx:82`. Potential stale-closure bugs.

#### QO-007 · P4 · doc-stale
**`Source/Shared/api-contracts.md` still marked WIP** since at least April 2026.

---

### What's Clean ✅
No `console.log` in production source · No hardcoded secrets · No empty catch blocks · No `@ts-ignore` · No skipped tests · All test files have assertions · No files >500 lines · Backend services (assessment, router, dependency) correctly follow the service layer pattern.
