# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

---

## Run: 2027-01-01 — Full Audit

### Repository Structure

This repo has **two distinct application codebases** under different directories:

| Directory | Spec | FR ID Namespace | Notes |
|-----------|------|-----------------|-------|
| `Source/` | `Specifications/workflow-engine.md` | `FR-WF-*`, `FR-dependency-*` | Self-Judging Workflow Engine |
| `portal/` | `Specifications/dev-workflow-platform.md` | `FR-001`—`FR-069`, `FR-dependency-*` | Dev Workflow Platform (SQLite-backed) |

Both apps share the `FR-dependency-*` namespace (the dependency-linking plan targeted `portal/` but adaptations were also made in `Source/`).

### Traceability Enforcer Limitation

`tools/traceability-enforcer.py` auto-selects the **most recently modified** `Plans/*/requirements.md`. As of this audit, that is `Plans/self-judging-workflow/requirements.md` (13 FR-WF-* IDs). The enforcer is **blind to**:
- `dev-workflow-platform.md` FRs (FR-001—FR-069) — tracked in portal/ tests
- `FR-dependency-*` requirements — tracked via separate plan
- `tiered-merge-pipeline.md` FRs (FR-TMP-001—FR-TMP-010) — **zero implementation**

Run the enforcer with `--file` to target a specific plan. Always question a PASS result — it only proves the currently targeted plan file.

### Spec Status (as of 2027-01-01)

| Spec | FRs | Implementation status |
|------|-----|-----------------------|
| `workflow-engine.md` | 13 | ✅ All implemented (Source/) |
| `dev-workflow-platform.md` FR-001—FR-069 | 69 | ✅ All implemented (portal/) |
| `FR-dependency-*` plan | ~15 | ✅ portal/ complete; Source/ adapted (missing `pending_dependencies` status) |
| `tiered-merge-pipeline.md` FR-TMP-* | 10 | ❌ Zero implementation |

### Key Open Findings (re-verify on next run)

| ID | Severity | Finding |
|----|----------|---------|
| QO-001 | P1 | Enforcer blind to 94+ FRs — PASS gives false assurance |
| QO-002 | P1 | FR-TMP-001—010 (tiered-merge-pipeline) entirely unimplemented |
| QO-003 | P2 | `pending_dependencies` absent from `WorkItemStatus` in Source/Shared |
| QO-004 | P2 | No OpenTelemetry in Source/Backend (CLAUDE.md architecture rule) |
| QO-005 | P3 | `DebugPortalPage` has no spec FR anchor |
| QO-006 | P3 | Duplicate test files for WorkItemDetailPage and WorkItemListPage |
| QO-007 | P4 | Two `eslint-disable-next-line react-hooks/exhaustive-deps` without explanation |
| QO-008 | P4 | `Source/Frontend/tests/setup.ts` — zero Verifies comments |

### Fast File Paths for Future Audits

- Specs: `Specifications/*.md` (3 files — all short, read all)
- Shared types (Source/): `Source/Shared/types/workflow.ts`
- Shared types (portal/): `portal/Shared/types.ts`, `portal/Shared/api.ts`
- Metrics: `Source/Backend/src/metrics.ts`
- Logger: `Source/Backend/src/utils/logger.ts`
- Tracing (portal): `portal/Backend/src/lib/tracing.ts`
- Enforcer: `tools/traceability-enforcer.py` — targets latest Plans/*/requirements.md
- Findings: `Teams/TheInspector/findings/bug-backlog-YYYY-MM-DD.json`

### Common Pattern Violations Found

1. **OTel gap**: Source/ backend always missing OTel — enforcer doesn't catch this
2. **Dual-file test pattern**: Some components have tests in both `tests/` root AND `tests/pages/` — check for duplicate coverage
3. **eslint-disable without comment**: React hooks exhaustive-deps rule suppressed in hooks/useWorkItems.ts and components/DependencyPicker.tsx

### Spec Coverage Trend

| Date | Coverage | Grade |
|------|----------|-------|
| 2027-01-01 | 91% (97/107 FRs) | C |

_Grade C due to 2 P1 findings. The 91% coverage figure excludes FR-TMP-* which are in a signed spec with no plan._
