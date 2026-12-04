## Quality Oracle Findings — Full Audit

**Grade: C** | Spec Coverage: 100% active plan (with 1 ghost-covered FR)

---

### Spec Coverage: 100% (active plan) / 93% real
- **13/13 FR-WF-*** covered in `Source/` — traceability enforcer PASSED
- **FR-dependency-search** shows as covered but the route is intentionally unimplemented (ghost coverage)
- **FR-TMP-001–010** implemented in `platform/orchestrator/` — invisible to the enforcer

---

### QO-001 — P1 · spec-drift
**FR-dependency-search route not wired — DependencyPicker non-functional**

`GET /api/search` is never registered in `Source/Backend/src/app.ts`. The test file `Source/Backend/tests/routes/search.test.ts` explicitly documents this: *"these tests document the expected contract and will FAIL until the route is implemented."* The `DependencyPicker` frontend component calls `searchItems()` → hits a 404 every time. The traceability enforcer is fooled because the failing test file contains the `// Verifies:` comment.

**Fix:** Create `Source/Backend/src/routes/search.ts` and register it in `app.ts`. The test contract already exists.

---

### QO-002 — P2 · architecture-violation
**Route handlers call store directly, bypassing service layer**

`workItems.ts`, `workflow.ts`, and `intake.ts` all call `store.createWorkItem()`, `store.findById()`, `store.updateWorkItem()` etc. directly. CLAUDE.md prohibits this: *"No direct DB calls from route handlers — use the service layer."* ~20 direct store call sites across 3 route files.

---

### QO-003 — P2 · pattern-violation
**Traceability enforcer has non-deterministic target selection**

Without `--plan`, the enforcer targets the most-recently-modified `requirements.md`. If `Plans/dependency-linking/requirements.md` is touched, the enforcer switches targets and fails with 7 false-positive missing FRs (`FR-0002`, `FR-0003`, `FR-070`, `FR-085`) — these are seed data IDs in prose, not real requirement IDs.

**Fix:** Pin the CLAUDE.md gate: `python3 tools/traceability-enforcer.py --plan self-judging-workflow`. Tighten enforcer regex from `FR-[A-Z0-9-]+` to `FR-[A-Z]+-\d+`.

---

### QO-004 — P2 · spec-drift
**FR-TMP-* outside enforcer scope; FR-TMP-008 missing Verifies comment**

FR-TMP-001–010 are implemented in `platform/orchestrator/` but the enforcer only scans `Source/` and `E2E/`. `platform/Dockerfile.worker` implements FR-TMP-008 (GitHub CLI + Playwright install) with no `// Verifies: FR-TMP-008` comment. The root-level `spec-drift-report.json` is stale and falsely shows 0% FR-TMP coverage.

---

### QO-005 — P3 · architecture-violation
**OpenTelemetry not implemented** — CLAUDE.md requires OTel tracing + `traceparent` propagation; `Source/Backend/package.json` has zero `@opentelemetry/*` packages.

### QO-006 — P3 · doc-stale
**`spec-drift-report.json` is stale and misleading** — shows wrong conclusions due to limited scanner scope; no auto-update mechanism.

### QO-007 — P3 · pattern-violation
**Two `eslint-disable` suppressions without explanation** in `useWorkItems.ts:63` and `DependencyPicker.tsx:82` — valid but undocumented.

### QO-008 — P4 · nit
Four config/tooling files (`vite-env.d.ts`, `setup.ts`, `vite.config.ts`, `playwright.pipeline.config.ts`) lack Verifies comments. Not actionable for production code.

---

**Escalations:** None — all findings route to TheFixer (QO-001, QO-002) or solo-session (QO-003, QO-004, CLAUDE.md update).

Report saved to: `Teams/TheInspector/findings/audit-2026-12-04-C.md`
Learnings updated: `Teams/TheInspector/learnings/quality-oracle.md`
