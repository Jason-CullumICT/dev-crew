# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

---

## Run: 2026-12-28 — Grade D

### Dual Traceability System (Critical Discovery)

This project has **two disconnected requirement ID namespaces**:

1. **Specifications/** — `FR-001` through `FR-069` (and counting). Defined in `Specifications/dev-workflow-platform.md`. These are the canonical domain requirements but have **zero `// Verifies:` links in source code**.

2. **Plans/** — `FR-WF-001` through `FR-WF-013` and `FR-dependency-*`. Defined in plan-level `requirements.md` files. These are the ones actually traced in source and checked by the enforcer.

The enforcer (and all agents to date) treat Plans as the truth. The Specifications are functionally dead documents. Any audit that relies on the enforcer alone will report 100% coverage while the Specifications go unchecked.

**Action needed:** Either converge IDs or officially deprecate Specifications as a requirements source and update CLAUDE.md.

### Traceability Enforcer Limitation

- `tools/traceability-enforcer.py` auto-selects the **most recently modified** `Plans/*/requirements.md`. It never reads `Specifications/`.
- Running it standalone (`python3 tools/traceability-enforcer.py`) gives false confidence.
- To check Specifications manually: `python3 tools/traceability-enforcer.py --file Specifications/dev-workflow-platform.md` (will fail — none are traced).

### Architecture Violation: Route Handlers Bypass Service Layer

Three route files call `store.*` directly:
- `Source/Backend/src/routes/workItems.ts` — 8 direct store calls
- `Source/Backend/src/routes/workflow.ts` — 9 direct store calls
- `Source/Backend/src/routes/intake.ts` — 1 direct store call

This violates the CLAUDE.md architecture rule. The `services/` directory (assessment, router, dependency, changeHistory) follows the pattern correctly — routes should be refactored to match.

### Open Plan Gaps (dependency-linking)

As of 2026-12-28, the dependency-linking plan has three documented ❌ items:
- `FR-dependency-api-types` — `blocked_by` missing from Update input types; frontend uses `as any`
- `FR-dependency-seed` — No seed.ts implementation
- `FR-dependency-frontend-tests` — `DependencySection.test.tsx` and `BlockedBadge.test.tsx` missing

### Fast Paths for Future Audits

- Spec FR IDs: `grep -roh "FR-[0-9]\+" Specifications/ | sort -V | uniq`
- Source FR IDs: `grep -roh "FR-[A-Z0-9-]*" Source/ | sort | uniq -c | sort -rn`
- Run enforcer against specs: `python3 tools/traceability-enforcer.py --file Specifications/dev-workflow-platform.md`
- Files without Verifies: `grep -rL "Verifies:" Source/Backend/src/ Source/Frontend/src/` (note: some files are infrastructure/config and may legitimately have none)
- Direct store access in routes: `grep -rn "store\." Source/Backend/src/routes/`

### Spec Coverage Trend

| Run | Grade | Specifications Coverage | Plans Coverage |
|-----|-------|------------------------|----------------|
| 2026-12-28 | D | 0% (0/69 FRs) | 100% (25/25 FRs) |

### Good Patterns Found

- No `console.log` in production source (logger abstraction used consistently)
- No hardcoded secrets or URLs in source
- No empty catch blocks
- No skipped tests
- All test files have assertions
- No files over 500 lines (max: 426 lines in WorkItemDetailPage.tsx)
- Backend services (assessment, router, dependency) correctly follow service layer pattern
