# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

## Audit: 2026-12-10

### Spec Coverage Summary
- **Self-judging-workflow plan** (FR-WF-001–013): 13/13 = **100%** ✅ (traceability enforcer passes)
- **Dependency-linking plan** (FR-dependency-*): all requirements have `// Verifies:` comments in both `Source/` and `portal/`
- **Tiered Merge Pipeline** (FR-TMP-*): 0% — no `// Verifies: FR-TMP-*` in Source/ (expected: implemented in `platform/` orchestrator layer)
- **Dev-workflow-platform spec** (FR-001–FR-069): implemented in `portal/` codebase, not `Source/` (correct — separate system)

### Confirmed Open Issues

| ID | Severity | Description |
|----|----------|-------------|
| QO-001 | P2 | `dependencyCheckDuration` Histogram missing from `Source/Backend/src/metrics.ts` |
| QO-002 | P2 | `FR-dependency-api-types` still open: `blocked_by` absent from `UpdateBugInput`/`UpdateFeatureRequestInput` in `portal/Shared/api.ts`; `DependencyPicker.tsx:291-293` uses `as any` cast |
| QO-003 | P2 | Traceability enforcer only checks most-recently-modified plan — silently skips dependency-linking, tiered-merge-pipeline, dev-workflow-platform plans |
| QO-004 | P3 | `DebugPortalPage.tsx` traceability comment uses non-FR-XXX format (`dev-crew debug portal`) |
| QO-005 | P3 | Utility components `Layout`, `PriorityBadge`, `StatusBadge`, `TypeBadge` have no dedicated unit tests |
| QO-006 | P4 | 2× `eslint-disable-next-line react-hooks/exhaustive-deps` in production source |

### Traceability Enforcer False Positives
- Running `python3 tools/traceability-enforcer.py --plan dependency-linking` reports 7 missing FRs (FR-0002, FR-0003, FR-0004, FR-0005, FR-0007, FR-070, FR-085). These are **not actual requirement IDs** — they appear as free-text in the plan (seed data item IDs, spec reference ranges). The enforcer regex `FR-\d+` matches them incorrectly. Real dependency-linking requirements use `FR-dependency-*` pattern and all have traceability.

### Key File Paths for Future Audits
- Main requirements: `Plans/self-judging-workflow/requirements.md`
- Dependency plan: `Plans/dependency-linking/requirements.md` (note false-positive FR-\d+ IDs)
- Portal API types: `portal/Shared/api.ts` (missing `blocked_by`)
- Portal frontend dep picker: `portal/Frontend/src/components/shared/DependencyPicker.tsx:291-293` (as any cast)
- Source metrics: `Source/Backend/src/metrics.ts` (missing Histogram for dependency check duration)

### Coverage Trend
_First audit baseline established 2026-12-10._
- Self-judging-workflow: 100% → watch for regressions
- Dependency-linking (portal): 92% (FR-dependency-api-types, FR-dependency-frontend-tests status uncertain)

### Common Pattern Violations Found
- `eslint-disable-next-line react-hooks/exhaustive-deps` — 2 occurrences in hooks and components
- Non-FR-XXX traceability comment in `DebugPortalPage.tsx`
