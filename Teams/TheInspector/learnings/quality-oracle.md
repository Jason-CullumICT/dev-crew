# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

## Audit: 2026-12-25

### Architecture Discovery — Two-App Repository

This repo contains **two separate applications** in different directories:

| App | Directory | Spec | Traceability IDs |
|-----|-----------|------|-----------------|
| Dev Workflow Platform (main) | `portal/` | `Specifications/dev-workflow-platform.md` | FR-001..FR-069, FR-dependency-* |
| Self-Judging Workflow Engine | `Source/` | `Specifications/workflow-engine.md` via `Plans/self-judging-workflow/requirements.md` | FR-WF-001..FR-WF-013 |
| Orchestrator / Pipeline | `platform/` | `Specifications/tiered-merge-pipeline.md` | FR-TMP-001..FR-TMP-010 |

The traceability enforcer (`tools/traceability-enforcer.py`) hard-codes `Source/` and `E2E/` as scan directories. It does NOT scan `portal/` or `platform/`. Running it against `Plans/dev-workflow-platform/requirements.md` gives 34 false failures because the implementation is in `portal/` not `Source/`.

### Spec Coverage Trend

- First audit. Baseline:
  - Source/ (workflow engine): 100% coverage (13/13 FRs verified)
  - portal/ (dev workflow platform): ~93% (FR-001..FR-069 all traced; FR-dependency-* series uses non-spec IDs — 1/16 match)
  - platform/ (orchestrator): 90% (9/10 FR-TMP-* traced; FR-TMP-008 untraced)

### Key File Locations (for faster future audits)

- Spec FRs for portal: `Specifications/dev-workflow-platform.md`
- Spec FRs for workflow engine: `Plans/self-judging-workflow/requirements.md`
- Spec FRs for tiered merge: `Specifications/tiered-merge-pipeline.md`
- Portal backend routes: `portal/Backend/src/routes/`
- Portal backend services: `portal/Backend/src/services/`
- Portal frontend pages: `portal/Frontend/src/pages/`
- Portal backend tests: `portal/Backend/tests/`
- Portal frontend tests: `portal/Frontend/tests/`

### Common Violations Found

1. **Architecture rule violation**: `portal/Backend/src/routes/teamDispatches.ts` calls `db.prepare()` directly in route handler (bypasses service layer)
2. **Missing tests**: `portal/Backend/src/services/votingService.ts` and `portal/Backend/src/services/dependencyService.ts` have no test files
3. **FR-dependency-* ID mismatch**: Portal implements dependency tracking under `FR-dependency-{cycle-detection, linking, ready-check, dispatch-gating}` but spec uses `FR-dependency-{types, service, schema, endpoints, ...}`. Needs reconciliation.
4. **Duplicate test files**: `Source/Frontend/tests/WorkItemDetailPage.test.tsx` and `Source/Frontend/tests/pages/WorkItemDetailPage.test.tsx` both test the same component with different test cases — same for WorkItemListPage.
5. **Enforcer blind spot**: Enforcer must be extended to scan `portal/` for dev-workflow-platform FRs.

### Useful Patterns

- `grep -rn "Verifies:" portal/ --include="*.ts" --include="*.tsx"` — scan portal traceability
- `python3 tools/traceability-enforcer.py --file Plans/dev-workflow-platform/requirements.md` — but it will give false failures (scans Source/ not portal/)
- `grep -rn "db\.prepare\|db\." portal/Backend/src/routes/ --include="*.ts"` — check for direct DB calls in routes
