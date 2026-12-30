# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

---

## Run: 2026-12-30 (Grade: C)

### Spec Coverage Trend

- **Plans-level** (traceability enforcer target): 100% ✅
- **Specifications/ (domain truth)**: 0% ❌ — never scanned by enforcer
- Root cause: `tools/traceability-enforcer.py` only scans `Plans/**/requirements.md`, never `Specifications/`

### Key Findings

1. **Specification drift is the top issue**: `Specifications/dev-workflow-platform.md` describes a SQLite feature-request platform (FR-001–069) but the implementation is an in-memory work item workflow engine (FR-WF-001–013). These are two completely different products. Likely the original spec was superseded by the self-judging-workflow plan — but `Specifications/` was never updated or archived to reflect the pivot.

2. **Architecture violation in routes**: Three route handlers (`workItems.ts`, `workflow.ts`, `intake.ts`) import and directly call `workItemStore` module. CLAUDE.md prohibits direct store access from routes. The pattern that should be followed: routes → services → store (as `router.ts`, `assessment.ts`, `dependency.ts` correctly do).

3. **Duplicate test files**: Frontend has two test files each for `WorkItemDetailPage` and `WorkItemListPage` — one in `tests/` and one in `tests/pages/`. The `tests/pages/` versions are newer and more complete.

4. **ESLint suppressions**: 2 × `eslint-disable-next-line react-hooks/exhaustive-deps` without rationale comments.

5. **Silent catch**: `api/client.ts:26` swallows JSON parse errors with `.catch(() => ({}))`.

### Useful File Paths for Future Audits

| Path | Purpose |
|------|---------|
| `Specifications/dev-workflow-platform.md` | 77 FR-NNN requirements (superseded? untraced) |
| `Plans/self-judging-workflow/requirements.md` | 13 FR-WF-XXX requirements (active, 100% traced) |
| `tools/traceability-enforcer.py` | Only checks Plans/, not Specifications/ |
| `Source/Backend/src/routes/workItems.ts` | Direct store access violation |
| `Source/Backend/src/routes/workflow.ts` | Direct store access violation |
| `Source/Backend/src/routes/intake.ts` | Direct store access violation |
| `Source/Frontend/tests/WorkItemDetailPage.test.tsx` | Duplicate (older) — prefer tests/pages/ version |
| `Source/Frontend/tests/WorkItemListPage.test.tsx` | Duplicate (older) — prefer tests/pages/ version |
| `Source/Frontend/src/api/client.ts:26` | Silent catch on JSON parse |

### Common Pattern Violations Found

- Routes bypassing service layer to call store directly (3 files)
- ESLint suppressions without rationale (2 files)
- Specifications/Plans split-brain on requirement naming convention (FR-NNN vs FR-WF-NNN)

### Spec/FR Naming Conventions in Use

| Namespace | Format | Scope | Enforcer Covers? |
|-----------|--------|-------|-----------------|
| Specifications/ | `FR-NNN` (e.g., FR-001) | Product-level domain truth | ❌ No |
| Plans/self-judging-workflow | `FR-WF-NNN` | Implemented feature | ✅ Yes |
| Plans/dependency-linking | `FR-dependency-XXX` | Implemented feature | Partial (only if most-recently-modified) |

### Notes for Next Audit

- Re-verify QO-001 (spec drift): has `Specifications/dev-workflow-platform.md` been updated, archived, or is implementation still misaligned?
- Re-verify QO-002 (direct store access in routes): has a service layer been introduced for CRUD routes?
- Re-verify QO-003 (duplicate tests): were the older root-level test files removed?
- Check if any new Plans/*/requirements.md have been added that the enforcer might pick up instead of the intended one
