# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

---

## Audit: 2026-12-09 — Full Audit

### Spec Coverage Trend

| Namespace | Total FRs | Traced in Source | Coverage |
|-----------|-----------|------------------|----------|
| `Specifications/dev-workflow-platform.md` (FR-001 – FR-069) | 69 | 0 | **0%** |
| `Specifications/tiered-merge-pipeline.md` (FR-TMP-001+) | 8+ | 0 | **0%** |
| `Specifications/workflow-engine.md` | 0 (no formal FR IDs) | — | — |
| `Plans/self-judging-workflow/requirements.md` (FR-WF-001 – FR-WF-013) | 13 | 13 | **100%** |
| `Plans/dependency-linking/requirements.md` (FR-dependency-*) | 10 | 8 | **80%** |

**Key insight**: Formal Specifications and source implementation operate on completely disconnected traceability namespaces. The Specifications define FR-001 through FR-069 (platform features: feature-request APIs, bug reports, dev cycles, pipelines) but the actual implemented product is a **work-item workflow engine** (FR-WF-XXX in Plans). The Specs cover a different product altogether.

---

## Useful File Paths

| Purpose | Path |
|---------|------|
| Traceability enforcer | `tools/traceability-enforcer.py` |
| Plans requirements (self-judging-workflow) | `Plans/self-judging-workflow/requirements.md` |
| Plans requirements (dependency-linking) | `Plans/dependency-linking/requirements.md` |
| Dependency plan status tracker | `Plans/dependency-linking/requirements.md` (bottom table) |
| Workflow engine spec (no FR IDs) | `Specifications/workflow-engine.md` |
| Platform spec (FR-001–069, unimplemented) | `Specifications/dev-workflow-platform.md` |
| Tiered merge spec (FR-TMP, unimplemented) | `Specifications/tiered-merge-pipeline.md` |
| Backend in-memory store (direct data access) | `Source/Backend/src/store/workItemStore.ts` |
| Routes that violate service layer rule | `Source/Backend/src/routes/workItems.ts`, `workflow.ts`, `intake.ts` |

---

## Common Pattern Violations Found

1. **Traceability namespace drift** — `Specifications/` and `Plans/` use different FR ID schemes; source traces to Plans (FR-WF-XXX, FR-dependency-XXX) but Specifications define FR-001 to FR-069. These are completely different products.
2. **Routes bypass service layer** — `workItems.ts`, `workflow.ts`, and `intake.ts` all call `store.*` directly, violating "No direct DB calls from route handlers" architecture rule.
3. **Traceability enforcer blind spot** — Enforcer uses most-recently-modified plan; `dependency-linking` plan is never enforced by default. Two FRs marked ❌ in the plan are uncaught.
4. **Enforcer false positives** — Running against `dependency-linking/requirements.md` erroneously reports data entity IDs (FR-0002, FR-0003 etc. from seed data descriptions) as missing requirements.
5. **eslint-disable on hooks** — Two `react-hooks/exhaustive-deps` suppressions in `useWorkItems.ts` and `DependencyPicker.tsx` that may mask stale closure bugs.

---

## Findings Summary (P1–P4)

| ID | Severity | Category | Summary |
|----|----------|----------|---------|
| QO-001 | P1 | spec-drift | Specifications/ FR-001–069 have zero source traces; source implements different product (FR-WF-XXX) |
| QO-002 | P2 | spec-drift | Traceability enforcer only checks self-judging-workflow plan; dependency-linking FRs never enforced |
| QO-003 | P2 | architecture-violation | 3 route files directly call store (bypasses service layer) |
| QO-004 | P2 | spec-drift | FR-dependency-api-types: `blocked_by` missing from typed input types (plan marks ❌) |
| QO-005 | P2 | spec-drift | FR-dependency-seed: seed data not implemented (plan marks ❌) |
| QO-006 | P3 | pattern-violation | eslint-disable suppresses react-hooks/exhaustive-deps in 2 files |
| QO-007 | P3 | pattern-violation | Traceability enforcer regex matches data entity IDs as requirement IDs (false positives) |
| QO-008 | P3 | spec-drift | FR-TMP-XXX (tiered-merge-pipeline) entirely absent from source implementation |
