# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

---

## Audit: 2026-12-23 — Full Audit (First Run)

### Architecture Discovery

**Two separate applications exist in this repo:**

| App | Directory | FR namespace | Traceability |
|-----|-----------|-------------|--------------|
| Self-Judging Workflow Engine | `Source/` | FR-WF-001..013, FR-dependency-XXX | ✅ Covered by enforcer |
| Portal (Feature Request / Bug Tracker) | `portal/` | FR-001..095+, FR-DUP-01..13 | ❌ NOT scanned by enforcer |

This is the dominant structural issue of this codebase. Every audit must note it prominently.

### Grade Threshold Applied

Config thresholds from `inspector.config.yml`:
- A: max_p1=0, max_p2=3
- B: max_p1=0, max_p2=8
- C: max_p1=2, max_p2=15
- D: anything worse

**9 P1 total (2 QO + 7 DEP) → Grade D.** Even excluding portal-only CVEs (DEP-004..007), the remaining 5 P1s still exceed C threshold.

### Escalation Triggers Applied

From `inspector.config.yml → escalation.security_triggers`:
- "injection" → matched DEP-001 (cross-spawn), DEP-002 (handlebars), DEP-004 (protobufjs), DEP-005 (tinypool)
- "missing access control" → matched DEP-003 (proxy-addr)
- "sensitive data exposed" → matched DEP-006 (vite), DEP-007 (vitest)

All 7 CVE P1s escalated to TheGuardians. QO-001 and QO-002 routed to TheFixer (architecture/tooling, not exploitable security).

### Cross-Reference Patterns Found

**XR-01** is the highest-leverage fix: overhaul `tools/traceability-enforcer.py` to add `portal/` to `source_dirs` and require `--plan` argument. This single fix resolves 4 findings (QO-001, QO-002, QO-003, QO-005) and unblocks real portal spec verification.

**XR-02 and XR-03** show that adding `npm audit --audit-level critical` to the CI merge gate would have blocked all 7 CVE P1s before they reached production.

### Specialist Report Locations

Specialist reports in this run were written to the **repo root** (not to a findings/ subdirectory):
- `quality-oracle-report.md` (repo root)
- `dependency-auditor-report.md` (repo root)
- Existing `bug-backlog-2026-12-23.json` (findings/) was dep-only; team-leader overwrote it with combined findings

For future runs, ask specialists to write to `Teams/TheInspector/findings/` to avoid root clutter.

### Service Availability

Both `localhost:3001` (backend) and `localhost:5173` (frontend) were offline. Performance-profiler and chaos-monkey ran in static mode (no data). Static checks from `inspector.config.yml → performance.static_checks` identified unbounded Map iteration and potential large payload serialization as risks.

### FR ID Collision Detail

`Plans/orchestrator-cycle-dashboard/requirements.md` and `Plans/image-upload/requirements.md` both independently assigned FR-070 through FR-076 to completely different features. The image-upload plan is implemented in portal/. The orchestrator-cycle-dashboard plan appears to also target portal/Frontend. Renumbering orchestrator-cycle-dashboard to FR-096+ is the fix.

### Portal Test Coverage

Portal has tests in `portal/Backend/tests/` covering feedback, dependencies, chaos-invariants, images, features, learnings, pipelines, featureRequests, dashboard, cycles, orchestratorProxy, imageRoutes, imageService, approvals, bugs. Test coverage is not the same as spec traceability — both need to be tracked separately.

### Useful File Paths

- Traceability enforcer: `tools/traceability-enforcer.py` (fix: add portal/ to source_dirs)
- Inspector config: `Teams/TheInspector/inspector.config.yml`
- Portal shared types: `portal/Shared/types.ts`, `portal/Shared/api.ts`
- Source shared types: `Source/Shared/types/workflow.ts`
- Self-judging workflow requirements: `Plans/self-judging-workflow/requirements.md` (FR-WF-001..013)
- Portal-targeting plans: dev-workflow-platform, orchestrated-dev-cycles, dev-cycle-traceability, orchestrator-cycle-dashboard, image-upload, duplicate-deprecated-status, dependency-linking
