# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

---

## Audit: 2026-12-13

### Spec Landscape (critical context)

The project has **three separate specs** in `Specifications/`:

| Spec | FRs | In Source? |
|------|-----|-----------|
| `dev-workflow-platform.md` | FR-001 – FR-069 | ❌ Not implemented in Source/ — different app |
| `workflow-engine.md` | No FR IDs | ✅ Conceptual basis for current Source/ app |
| `tiered-merge-pipeline.md` | FR-TMP-001 – FR-TMP-010 | ❌ Not started |

**Source/ implements the Self-Judging Workflow Engine** as defined in `Plans/self-judging-workflow/requirements.md` (FR-WF-001–FR-WF-013). The traceability enforcer correctly targets only this plan — the apparent gap against `dev-workflow-platform.md` is intentional (different product/phase).

### Traceability Enforcer Scope

- Target file: `Plans/self-judging-workflow/requirements.md`
- 13 requirements tracked: FR-WF-001 through FR-WF-013
- Result: **PASSED** (100% coverage)
- FR-dependency-* requirements are NOT in the enforcer scope — they come from the broader spec but are implemented as an add-on

### Key File Paths for Fast Future Audits

- Specs: `Specifications/dev-workflow-platform.md`, `Specifications/workflow-engine.md`, `Specifications/tiered-merge-pipeline.md`
- Plan requirements: `Plans/self-judging-workflow/requirements.md`
- Backend routes: `Source/Backend/src/routes/` (4 files)
- Backend services: `Source/Backend/src/services/` (5 files)
- Metrics: `Source/Backend/src/metrics.ts`
- Shared types: `Source/Shared/types/workflow.ts`
- Tests: `Source/Backend/tests/`, `Source/Frontend/tests/`

### Recurring Issues to Watch

1. **Direct store calls from route handlers** — All 3 non-dashboard route files import and call `store.*` directly. Architecture rule says "No direct DB calls from route handlers — use the service layer." `dashboard.ts` correctly goes through `dashboardService`; the other routes do not.

2. **GET /api/search not wired** — `FR-dependency-search` requires `GET /api/search`. Route handler not registered in `Source/Backend/src/app.ts`. The test file `tests/routes/search.test.ts` explicitly documents this as a known gap — tests will fail.

3. **OpenTelemetry tracing absent** — `FR-WF-013` acceptance criteria require trace/span IDs in logs and traceparent propagation. No `@opentelemetry/*` imports exist in `Source/Backend/src/`. Only Prometheus metrics are implemented.

4. **`dependencyCheckDuration` histogram missing** — `FR-dependency-metrics` requires 4 metrics: `dependencyOperations`, `dispatchGatingEvents`, `dependencyCheckDuration` (histogram), `cycleDetectionEvents`. The histogram is absent from `metrics.ts`.

5. **FR-dependency-seed absent** — Spec requires idempotent seed data (BUG-0010 blocked_by BUG-0003…0007; FR-0004 blocked_by FR-0003; etc.). No seed data found anywhere in Source/.

### Spec Coverage Trend

- First audit: FR-WF-* = 100%, FR-dependency-* ≈ 83% (3 gaps), broader platform specs = 0% (intentional/future)
