# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

## Audit: 2026-12-03

### Spec Coverage Trend
- **FR-WF-* (13 reqs, workflow-engine plan):** 100% — enforcer confirms all traced
- **FR-dependency-* (16 reqs, referenced from dev-workflow-platform.md):** ~81% — 2 fully unimplemented, 1 partial
- **dev-workflow-platform.md (FR-001–FR-069):** 0% enforced — no implementation in Source/; spec targets a different system (SQLite-backed portal)
- **tiered-merge-pipeline.md (FR-TMP-001–FR-TMP-010):** 0% enforced — platform-level, not in Source/

### Key Architecture Facts
- Source/ implements **workflow-engine.md** (in-memory, FR-WF-*), NOT dev-workflow-platform.md (SQLite)
- FR-dependency-* spec is defined in dev-workflow-platform.md pointing to portal/Backend, but the implementation lives in Source/Backend (in-memory store extension)
- Traceability enforcer (`python3 tools/traceability-enforcer.py`) auto-picks the most-recently-modified `Plans/*/requirements.md` file — it does NOT scan `Specifications/*.md` directly

### Open P1/P2 Findings

| ID | Severity | Status | Description |
|----|----------|--------|-------------|
| QO-001 | P1 | OPEN | `GET /api/search` not wired into app.ts — DependencyPicker typeahead broken in production |
| QO-002 | P2 | OPEN | OpenTelemetry tracing not implemented — architecture rule + FR-WF-013 violated |
| QO-003 | P2 | OPEN | `dependency_check_duration` histogram missing from metrics.ts (FR-dependency-metrics partial) |
| QO-004 | P2 | OPEN | FR-dependency-seed not implemented — no seed data in Source/ |
| QO-005 | P2 | OPEN | Traceability enforcer blind to Specifications/*.md — 79 FRs unvalidated |

### Useful File Paths for Future Audits
- `tools/traceability-enforcer.py` — enforcer entry; reads from Plans/ not Specifications/
- `Plans/self-judging-workflow/requirements.md` — 13 FR-WF-* requirements currently enforced
- `Source/Backend/src/app.ts` — route registration; check here first for missing endpoints
- `Source/Backend/src/metrics.ts` — all Prometheus metrics defined here
- `Source/Backend/tests/routes/search.test.ts` — documents the unimplemented /api/search gap explicitly
- `Source/Frontend/src/hooks/useWorkItems.ts:63` — eslint-disable suppression

### Common Violations Found
- Missing Prometheus histogram (dependency_check_duration) despite counter+histogram spec
- Route tests written before route is wired (search.test.ts documents this intentionally)
- Non-standard traceability IDs in one file (DebugPortalPage)
