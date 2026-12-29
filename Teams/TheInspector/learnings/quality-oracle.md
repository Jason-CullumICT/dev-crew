# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

---

## Run: 2026-12-29 — Full Audit (Grade: C)

### Project Structure (critical for future audits)

This project has **three separate codebases** implementing **three separate specs**:

| Codebase | Spec | Requirement IDs |
|----------|------|----------------|
| `Source/` | `Specifications/workflow-engine.md` | FR-WF-001..FR-WF-013 |
| `portal/` | `Specifications/dev-workflow-platform.md` | FR-001..FR-069, FR-dependency-*, FR-DUP-* |
| `platform/docker/` | `Specifications/tiered-merge-pipeline.md` | FR-TMP-001..FR-TMP-010 |

The traceability enforcer (`tools/traceability-enforcer.py`) only checks `Source/` and reads from the most-recently-modified `Plans/*/requirements.md`. It **does not cover portal/** or **platform/**. Running it and seeing "PASSED" means only 13 of ~108 total spec requirements are validated.

### Key Fast-Lookup Paths

- Backend production source: `Source/Backend/src/`
- Backend tests: `Source/Backend/tests/` (services/, routes/, store/)
- Frontend source: `Source/Frontend/src/`  
- Frontend tests: `Source/Frontend/tests/` (also `tests/pages/` and `tests/components/`)
- Portal backend: `portal/Backend/src/services/` + `portal/Backend/tests/`
- Portal shared types: `portal/Shared/types.ts`, `portal/Shared/api.ts`

### Open P1 Findings

- **QO-001**: `GET /api/search` not implemented in `Source/Backend/src/app.ts`. Test file `Source/Backend/tests/routes/search.test.ts` documents the gap intentionally. 5 tests will FAIL. File to fix: register search route in `workItems.ts` and mount in `app.ts`.

### Open P2 Findings

- **QO-002**: Traceability enforcer never validates `portal/` — ~85 requirements invisible to the tool. Fix: add `portal/` to `source.dirs` in inspector.config.yml and add a requirements.md for the dev-workflow-platform plan.
- **QO-003**: Route handlers in `Source/Backend/src/routes/workItems.ts`, `workflow.ts`, `intake.ts` call `store.*` directly — violates "no direct DB calls from route handlers" architecture rule. 18 violations.
- **QO-004**: Duplicate frontend test files: `tests/WorkItemDetailPage.test.tsx` AND `tests/pages/WorkItemDetailPage.test.tsx` (both for FR-WF-011); `tests/WorkItemListPage.test.tsx` AND `tests/pages/WorkItemListPage.test.tsx` (both for FR-WF-010). Different test counts indicate drift.

### Architecture Rule Status (Source/)

| Rule | Status |
|------|--------|
| No console.log in production | ✅ PASS |
| No hardcoded secrets | ✅ PASS |
| No empty catch blocks | ✅ PASS |
| Structured logging (logger abstraction) | ✅ PASS |
| List endpoints return {data: T[]} | ✅ PASS |
| No direct DB from route handlers | ❌ FAIL (QO-003) |
| No eslint-disable | ⚠️ PARTIAL — 2 occurrences (react-hooks/exhaustive-deps) |

### Spec Coverage Trend

| Run | Grade | P1 | P2 | P3 | Enforcer Coverage |
|-----|-------|----|----|----|--------------------|
| 2026-12-29 | C | 1 | 3 | 3 | 12% of total spec surface |

### Common Patterns in This Codebase

- **Verifies: FR-WF-*** — Source/ system (self-judging workflow engine)
- **Verifies: FR-*** — portal/ system (dev-workflow-platform)
- **Verifies: FR-dependency-*** — appears in BOTH Source/ and portal/ (dependency tracking was added to both systems)
- **Verifies: FR-TMP-*** — platform/docker/ orchestrator (tiered merge pipeline)

### Useful Search Commands

```bash
# All Verifies in Source/
grep -rn "Verifies:" Source/ 

# All Verifies in portal/
grep -rn "Verifies:" portal/

# Architecture violations: direct store access from routes
grep -rn "store\." Source/Backend/src/routes/

# Check for console.log in production
grep -rn "console\.log" Source/Backend/src/ Source/Frontend/src/

# Run traceability enforcer (only Source/ / FR-WF scope)
python3 tools/traceability-enforcer.py
```
