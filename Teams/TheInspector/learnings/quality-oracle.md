# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

---

## Audit: 2026-12-23 — Full Audit

### Architecture Discovery

**Two separate applications exist in this repo:**

| App | Directory | FR namespace | Traceability |
|-----|-----------|-------------|--------------|
| Self-Judging Workflow Engine | `Source/` | FR-WF-001 to FR-WF-013, FR-dependency-XXX | ✅ Covered by enforcer |
| Portal (Feature Request / Bug Tracker) | `portal/` | FR-001 to FR-095+, FR-DUP-01 to FR-DUP-13 | ❌ NOT scanned by enforcer |

The traceability enforcer (`tools/traceability-enforcer.py`) only scans `Source/` and `E2E/`. All portal requirements go unchecked.

### Critical Structural Findings

**P1 — Traceability enforcer blind spot**: The enforcer does not scan `portal/` at all. Plans targeting the portal app (FR-001–FR-095, FR-DUP, etc.) will always "pass" trivially because they can't be checked — but they are NEVER verified.

**P1 — FR ID collision**: `Plans/orchestrator-cycle-dashboard/requirements.md` and `Plans/image-upload/requirements.md` both assign FR-070 through FR-076 to DIFFERENT features. The image-upload plan was implemented in portal; the orchestrator-cycle-dashboard plan appears to also target the portal Frontend. This collision will cause false positives/negatives in any automated check.

**P2 — Enforcer non-determinism**: All `requirements.md` files share the same mtime (Dec 23 08:37). The enforcer selects by `os.path.getmtime` which is non-deterministic when timestamps are equal. The enforcer happened to pick `self-judging-workflow/requirements.md` today but could pick any other plan on a different run.

**P2 — Image-upload plan has wrong paths**: `Plans/image-upload/requirements.md` references `Source/Shared/types.ts` and `Source/Backend/uploads/` but implementation landed in `portal/Shared/types.ts` and `portal/Backend/`.

**P2 — FR-DUP-06 missing from portal**: The duplicate-deprecated plan requires FR-DUP-06 ("Detail endpoints always return the full item regardless of status") but no `Verifies: FR-DUP-06` exists in the portal.

**P3 — Silent error swallow**: `Source/Frontend/src/api/client.ts:26` uses `.catch(() => ({}))` swallowing JSON parse failures.

**P3 — eslint-disable suppressions**: Two `react-hooks/exhaustive-deps` suppressions in production source:
- `Source/Frontend/src/components/DependencyPicker.tsx:82`
- `Source/Frontend/src/hooks/useWorkItems.ts:63`

### Useful File Paths for Future Audits

- Traceability enforcer: `tools/traceability-enforcer.py`
- Portal shared types: `portal/Shared/types.ts`, `portal/Shared/api.ts`
- Source shared types: `Source/Shared/types/workflow.ts`
- Self-judging workflow requirements: `Plans/self-judging-workflow/requirements.md` (FR-WF-001 to FR-WF-013)
- Portal-targeting plans: dev-workflow-platform, orchestrated-dev-cycles, dev-cycle-traceability, orchestrator-cycle-dashboard, image-upload, duplicate-deprecated-status, dependency-linking
- Previous spec-drift report: `/spec-drift-report.json` (shows 0% canonical spec coverage from an older analysis tool)

### Spec Coverage Trend

- Source (FR-WF-001 to FR-WF-013): **100%** — enforcer passes
- Portal (FR-001 to FR-095+): **~high but unverified** — enforcer never runs against portal
- FR-DUP-06: **0%** — missing from portal

### Portal Test Coverage

Portal has tests in `portal/Backend/tests/` for: feedback, dependencies, chaos-invariants, images, features, learnings, pipelines, featureRequests, dashboard, cycles, orchestratorProxy, imageRoutes, imageService, approvals, bugs.
