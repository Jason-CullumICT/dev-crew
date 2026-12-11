# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

## Audit: 2026-12-11 — Full Audit

### Key Structural Discovery
This project has **two parallel requirement systems** that do NOT cross-reference:

| System | Location | IDs | Status |
|--------|----------|-----|--------|
| Main Specifications | `Specifications/dev-workflow-platform.md` | FR-000 – FR-069 (70 reqs) | **0% implemented** in Source/ |
| Plan Requirements | `Plans/self-judging-workflow/requirements.md` | FR-WF-001 – FR-WF-013 (13 reqs) | **100% traced** in Source/ |
| Dependency Spec | `Specifications/dev-workflow-platform.md` (FR-dependency-*) | 15 unique IDs | ~14 traced in Source/ |

The traceability enforcer (`tools/traceability-enforcer.py`) only checks the most-recently-modified `Plans/*/requirements.md` file — it never reads `Specifications/`. This means **70 Specification FRs are silently unchecked**.

### Useful File Paths for Future Audits
- Main spec: `Specifications/dev-workflow-platform.md`
- Plan requirements: `Plans/self-judging-workflow/requirements.md`
- Traceability enforcer: `tools/traceability-enforcer.py`
- Shared types: `Source/Shared/types/workflow.ts`
- Duplicate loggers: `Source/Backend/src/logger.ts` (wrapper) + `Source/Backend/src/utils/logger.ts` (impl)
- E2E config (empty): `Source/E2E/package.json`

### Trends
- Spec coverage (Specifications/ vs Source): **0%** — first measurement
- Plan coverage (Plans/ vs Source): **100%** — enforcer passes
- FR-dependency-seed appears untraced in Source/

### Common Pattern Violations Found
- `eslint-disable-next-line react-hooks/exhaustive-deps` in two frontend hooks/components
- Duplicate logger abstraction in two files
- E2E `package.json` has broken test script (no actual E2E test files exist)

## Learnings

- Always check BOTH `Specifications/` and `Plans/` for requirement IDs — they use different ID formats
- The traceability enforcer is scoped to Plans/, not Specifications/
- `FR-dependency-*` IDs use abbreviated forms in source vs full forms in spec (e.g., `FR-dependency-backend` traces `FR-dependency-backend-tests`)
- Recently modified = ALL files (the entire codebase was built in a single pipeline run)
