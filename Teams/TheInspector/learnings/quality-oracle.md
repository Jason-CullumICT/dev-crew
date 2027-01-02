# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

---

## Run: 2027-01-02

### Spec Coverage Trend
- First audit run — baseline established at **46% formal enforcement** (13/28 Source/ requirements)
- Enforcer passes green but misses 15 FR-dependency-* requirements due to regex mismatch

### Architecture of This Repo
- **Two separate apps**: `Source/` (self-judging workflow engine, in-memory store) and `portal/` (dev-workflow-platform, SQLite)
- `Source/Shared/types/workflow.ts` — types for workflow engine
- `portal/Shared/types.ts` and `portal/Shared/api.ts` — types for portal app (completely separate)
- Both apps share IDs with their own FR-WF-* and FR-dependency-* namespaces

### Requirements ID Namespace Map
| Namespace | Plan file | Spec file | App |
|-----------|-----------|-----------|-----|
| FR-WF-001..013 | `Plans/self-judging-workflow/requirements.md` | `Specifications/workflow-engine.md` (no IDs there) | `Source/` |
| FR-dependency-* | `Plans/dependency-linking/requirements.md` | `Specifications/dev-workflow-platform.md` (FR-070+) | Both Source/ and portal/ |
| FR-001..069 | `Plans/dev-workflow-platform/requirements.md` | `Specifications/dev-workflow-platform.md` | `portal/` |

### Traceability Enforcer Bugs
1. **Regex is uppercase-only**: `FR-[A-Z0-9-]+` — cannot match `FR-dependency-*` (all lowercase)
2. **Default targets most-recently-modified plan**: Will miss requirements from other plans
3. **False positives when run on dependency-linking plan**: Picks up item IDs from seed descriptions (FR-0002 etc.)
4. Fix: change regex to `FR-[A-Za-z0-9-]+` and scan all plans or use a canonical list

### Key Violation Pattern
- All three route handlers (`workItems.ts`, `workflow.ts`, `intake.ts`) directly import and call `workItemStore`
- Service layer exists (`router.ts`, `assessment.ts`, `changeHistory.ts`, `dependency.ts`, `dashboard.ts`) but not used by routes for CRUD
- This is an architecture violation — routes should only call services, not the store

### Common Pattern Violations
- `eslint-disable-next-line react-hooks/exhaustive-deps` appears in DependencyPicker.tsx and useWorkItems.ts

### Open Portal App Items (as of 2027-01-02)
Per `Plans/dependency-linking/requirements.md` delta table:
- `FR-dependency-api-types`: portal/Shared/api.ts missing `blocked_by` on update types
- `FR-dependency-seed`: portal/Backend has no seed.ts
- `FR-dependency-frontend-tests`: DependencySection.test.tsx and BlockedBadge.test.tsx missing in portal/

### Useful File Paths for Future Audits
- Specs: `Specifications/workflow-engine.md`, `Specifications/dev-workflow-platform.md`, `Specifications/tiered-merge-pipeline.md`
- All plans: `Plans/*/requirements.md` (8 plans total)
- Enforcer: `tools/traceability-enforcer.py`
- Source backend routes: `Source/Backend/src/routes/`
- Source backend services: `Source/Backend/src/services/`
- Shared types (Source): `Source/Shared/types/workflow.ts`
- Portal shared types: `portal/Shared/types.ts`, `portal/Shared/api.ts`
- Findings dir: `Teams/TheInspector/findings/`
