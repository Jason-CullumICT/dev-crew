# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

## Audit: 2026-12-14

### Spec Coverage Trend

- **Traceability enforcer scope**: `Plans/self-judging-workflow/requirements.md` → 13 FRs → **100% covered** (official gate passes)
- **Actual broader spec coverage**: `Specifications/dev-workflow-platform.md` defines FR-001 through FR-087 (a completely different product — Express+SQLite feature-request/bug/cycle system). **0% of these are implemented in Source/**. The `Source/` codebase implements the Self-Judging Workflow Engine (FR-WF-001–013) + dependency linking, not the dev-workflow-platform spec.
- **Dependency linking plan** (`Plans/dependency-linking/requirements.md`): ~14/16 FRs done; FR-dependency-search (route not wired) and FR-dependency-seed (not in this codebase path) remain open.

### Key File Paths for Fast Future Audits

- Traceability enforcer target: `Plans/self-judging-workflow/requirements.md`
- Main spec: `Specifications/workflow-engine.md` (FR-WF-001–013 natural language)
- Plan requirements: `Plans/self-judging-workflow/requirements.md` (FR-WF-001–013 formal)
- Dependency plan: `Plans/dependency-linking/requirements.md` (FR-dependency-* IDs)
- Ghost spec (different product, 0% implemented here): `Specifications/dev-workflow-platform.md`
- Search route gap: `Source/Backend/tests/routes/search.test.ts` (self-documenting gap, failing tests intentional)
- Route-to-store violations: `Source/Backend/src/routes/workItems.ts`, `workflow.ts`, `intake.ts`

### Common Pattern Violations Found

1. **Route-to-store direct access**: 3 route files import `workItemStore` directly (skips service layer)
2. **eslint-disable-next-line** in `useWorkItems.ts` and `DependencyPicker.tsx` for exhaustive-deps
3. **Silent JSON parse error swallow** in `Source/Frontend/src/api/client.ts` line 26
4. **Duplicate test files**: `WorkItemDetailPage` and `WorkItemListPage` each have two test files in different subdirs (`tests/` and `tests/pages/`)
5. **Search endpoint not wired**: `FR-dependency-search` has tests that document the route is not in `app.ts`

### Spec ID Mapping

- Source code FRs: `FR-WF-001..013` (workflow engine), `FR-dependency-*` (dependency linking)
- Ghost FRs in dev-workflow-platform.md: `FR-001..FR-087` — different product, different codebase path
- Traceability enforcer only validates `FR-WF-*` and `FR-dependency-*` IDs
