# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

---

## Audit: 2026-12-04

### Spec Coverage Trend
- Active plan (self-judging-workflow): **100%** — all 13 FR-WF-* covered
- Dependency plan: **93%** — FR-dependency-search has ghost coverage (test comment exists, route unimplemented)
- Platform (FR-TMP-*): covered in `platform/orchestrator/` but invisible to enforcer

### Critical Patterns Found

#### Ghost Coverage Anti-Pattern
The traceability enforcer can be fooled. A `// Verifies: FR-XXX` comment in a **deliberately-failing test** marks the FR as "covered" even though the implementation doesn't exist. Found in `Source/Backend/tests/routes/search.test.ts` — the test file explicitly says the endpoint is not wired. Always cross-check: does the route/function actually exist, or just the test?

#### Non-Deterministic Enforcer Target
`tools/traceability-enforcer.py` with no `--plan` arg targets the most recently modified `requirements.md`. Running against `Plans/dependency-linking/requirements.md` produces 7 false-positive failures (FR-0002, FR-0003, etc. are seed data IDs in prose, not requirement IDs). Always run with `--plan self-judging-workflow` until this is fixed.

#### Architecture Rule Violation — Store Called Directly from Routes
`Source/Backend/src/routes/workItems.ts`, `workflow.ts`, and `intake.ts` all call `store.*` functions directly. CLAUDE.md says "No direct DB calls from route handlers." A `workItemService.ts` service wrapper is needed.

#### FR-TMP-* Lives in platform/, Not Source/
The tiered merge pipeline requirements are implemented in `platform/orchestrator/lib/workflow-engine.js` and `config.js`. The enforcer only scans `Source/` and `E2E/`, so it cannot validate FR-TMP-* compliance. Future audits should check `platform/` separately for FR-TMP-* coverage.

### Useful File Paths for Fast Future Audits
| File | What to check |
|------|--------------|
| `Source/Backend/src/app.ts` | Registered routes — compare against spec API list |
| `tools/traceability-enforcer.py` | Enforcer target selection logic (line 49-57) |
| `Plans/self-judging-workflow/requirements.md` | Active requirements (13 FR-WF-*) |
| `Plans/dependency-linking/requirements.md` | Dependency FRs — false-positive regex risk |
| `spec-drift-report.json` (root) | Stale — do not trust; scanner only covered Source/ |
| `Source/Backend/tests/routes/search.test.ts` | Failing test with ghost Verifies comment |
| `platform/Dockerfile.worker` | FR-TMP-008 — no Verifies comment (gh CLI + Playwright) |

### Architecture Compliance Status (as of 2026-12-04)
- ✅ Shared types: `Source/Shared/types/workflow.ts` — both layers import correctly
- ✅ No console.log in production: all logs go through `Source/Backend/src/utils/logger.ts` (pino)
- ✅ Prometheus metrics: `Source/Backend/src/metrics.ts` — all domain counters present
- ✅ Response wrappers: `{data: T[]}` and `{data, page, limit, total, totalPages}` used correctly
- ❌ Service layer: routes call store directly — needs `workItemService.ts` wrapper
- ❌ OpenTelemetry: zero packages/instrumentation in Source/ backend
- ❌ FR-dependency-search: route not in app.ts; DependencyPicker typeahead broken

### Open P1/P2 Findings to Re-verify Next Run
| ID | Finding | File |
|----|---------|------|
| QO-001 | FR-dependency-search route not wired | Source/Backend/src/app.ts |
| QO-002 | Route handlers bypass service layer | Source/Backend/src/routes/workItems.ts |
| QO-003 | Enforcer non-deterministic (mtime target) | tools/traceability-enforcer.py |
| QO-004 | FR-TMP-* outside enforcer scope | platform/Dockerfile.worker |
