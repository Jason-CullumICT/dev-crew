# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

## Audit: 2026-12-06 — Full Audit

### Spec Coverage Trend

| Spec Source | FRs Found | Implemented | Coverage |
|---|---|---|---|
| `Specifications/dev-workflow-platform.md` | 69 | 0 | **0%** |
| `Specifications/workflow-engine.md` | 0 (prose only) | N/A | Aligned |
| `Plans/self-judging-workflow/requirements.md` | 13 | 13 | **100%** |
| `Plans/dependency-linking/requirements.md` | ~16 | ~9 | **~56%** |

**Key finding**: The formal `Specifications/` documents and the actual implementation are **two different products**. The spec that counts — `Specifications/dev-workflow-platform.md` — describes an SDLC platform with SQLite that is 0% implemented. The actual implementation is a Work Item Workflow Engine traced to Plan-level requirements, not Specification-level requirements.

### Common Violations Found

1. **Spec/Plan alignment gap** — `Specifications/dev-workflow-platform.md` describes a different architecture than what's built. This is P1 by definition.
2. **Direct store calls in route handlers** — `routes/workItems.ts`, `routes/intake.ts`, `routes/workflow.ts` all import `workItemStore` directly, violating the "no direct DB calls from route handlers" rule.
3. **Traceability enforcer is scoped to Plans, not Specifications** — The enforcer finds the most recently modified `Plans/*/requirements.md`. It is entirely blind to `Specifications/` FR IDs.

### Useful File Paths for Future Audits

- Specifications: `Specifications/dev-workflow-platform.md` (FR-001..FR-069), `Specifications/workflow-engine.md` (prose), `Specifications/tiered-merge-pipeline.md` (NFR-1..3)
- Plans with FRs: `Plans/self-judging-workflow/requirements.md`, `Plans/dependency-linking/requirements.md`
- Traceability enforcer: `tools/traceability-enforcer.py`
- Source store layer: `Source/Backend/src/store/workItemStore.ts`
- Routes with direct store calls: `Source/Backend/src/routes/workItems.ts`, `routes/intake.ts`, `routes/workflow.ts`

### Prior P1/P2 Findings for Re-verification Next Run

| ID | Severity | Issue | Location | Status |
|---|---|---|---|---|
| QO-001 | P1 | `Specifications/dev-workflow-platform.md` has 69 FRs with 0% source coverage | `Specifications/dev-workflow-platform.md` | OPEN |
| QO-002 | P2 | Traceability enforcer blind to `Specifications/` FRs | `tools/traceability-enforcer.py` | OPEN |
| QO-003 | P2 | Direct store calls in route handlers (architecture violation) | `routes/workItems.ts`, `routes/intake.ts`, `routes/workflow.ts` | OPEN |
| QO-004 | P2 | 7 FRs missing in dependency-linking plan | `Plans/dependency-linking/requirements.md` | OPEN |
