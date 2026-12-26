# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

---

## Audit: 2026-12-26 — Full Audit

### Spec Landscape

| Spec File | FRs Found | Implementation Coverage |
|-----------|-----------|------------------------|
| `Specifications/dev-workflow-platform.md` | 74 FR-NNN IDs | **0% — describes an unbuilt SQLite-based platform** |
| `Specifications/workflow-engine.md` | 0 (narrative only) | Fully implemented via plan |
| `Plans/self-judging-workflow/requirements.md` | 13 FR-WF-NNN | **100% — all traced in source** |

**Key insight**: There are two completely different systems described in Specifications/:
- `dev-workflow-platform.md` — a SQLite-based dev lifecycle platform (FR-001..FR-069) — **NOT built yet**
- `workflow-engine.md` — the in-memory self-judging workflow engine — **the actual current implementation**

The traceability enforcer only checks `Plans/` (the most recently modified `requirements.md`), so the 74 FRs in `dev-workflow-platform.md` have zero enforcement and zero source traces. This is the largest coverage gap.

### Architecture Violation Pattern (P1 — recurring risk)

Routes call the in-memory store directly instead of going through a service layer:
- `Source/Backend/src/routes/workItems.ts` → calls `store.*` directly
- `Source/Backend/src/routes/workflow.ts` → calls `store.*` directly
- `Source/Backend/src/routes/intake.ts` → calls `store.*` directly

The pattern is: service files exist for assessment, router, dashboard, changeHistory, dependency — but NOT for the core WorkItem CRUD. The store (`workItemStore.ts`) is used as the service. CLAUDE.md architecture rule requires all data access to go through a service layer.

### Duplicate Logger (P3)

Two logger files:
- `Source/Backend/src/utils/logger.ts` — the real logger (uses `process.stdout.write`)
- `Source/Backend/src/logger.ts` — a compatibility shim re-exporting utils/logger

Routes import from `../logger` (the shim). This was created because different coders used different import paths. Consolidate to `utils/logger` and update all imports.

### ESLint Suppression Pattern (P3)

Two `react-hooks/exhaustive-deps` suppressions exist:
- `Source/Frontend/src/components/DependencyPicker.tsx:82`
- `Source/Frontend/src/hooks/useWorkItems.ts:63`

Both are in dependency arrays for `useEffect`. The root cause is likely that including the full dependency object would cause infinite re-renders. The pattern can be fixed with `useCallback`/`useMemo` wrappers or by tracking specific primitive values.

### Useful Fast-Access Paths

- Spec FRs: `grep -oP "FR-\d+" Specifications/dev-workflow-platform.md | sort -u`
- Source traces: `grep -rn "Verifies:" Source/`
- Traceability enforcer: `python3 tools/traceability-enforcer.py`
- Main spec: `Specifications/dev-workflow-platform.md` (74 FR-NNN, unimplemented)
- Plan spec: `Plans/self-judging-workflow/requirements.md` (13 FR-WF-NNN, all implemented)

### Spec Coverage Trend

- 2026-12-26 (baseline): **15.2% overall** (13 of 87 total FRs across all specs traced in source)
  - If scoped to what enforcer checks: **100%**
  - If scoped to main Specifications/ dir: **0%**

### Recommendations for Next Audit

1. Check if `dev-workflow-platform.md` is explicitly marked "planned/future" — if not, the coverage gap is a live P1
2. Verify if a WorkItemService was extracted to fix the route→store direct calls
3. Check if enforcer was extended to cover Specifications/ or if dev-workflow-platform.md was formally archived
