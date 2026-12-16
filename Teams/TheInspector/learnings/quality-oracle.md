# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

## Audit: 2026-12-16

### Spec Coverage Trend
- **27.8%** (first baseline run) — severely low due to domain model divergence between main spec and implementation

### Critical Discovery: Two Parallel Domain Models

The project has a critical structural split:

1. **`Specifications/dev-workflow-platform.md`** (authoritative per CLAUDE.md) — defines a SQLite-backed full-lifecycle platform with feature-requests, bug-reports, dev cycles, pipeline runs. Uses FR-001 through FR-069. **NEVER BUILT.**

2. **`Plans/self-judging-workflow/requirements.md`** — defines an in-memory workflow engine with WorkItems. Uses FR-WF-001 through FR-WF-013. **This is what was built.**

3. **`Plans/dependency-linking/requirements.md`** — defines dependency tracking. Uses FR-dependency-* IDs. **Mostly built, but targeting wrong paths (`portal/` vs `Source/`).**

**What to check first**: Whether `Specifications/dev-workflow-platform.md` has been superseded or is genuine unimplemented backlog. This determines whether the coverage is 0% or ~93%.

### Traceability Enforcer Limitation

`tools/traceability-enforcer.py` auto-selects the **most recently modified** `Plans/*/requirements.md`. It **never scans `Specifications/`**. Always run it and check which plan file it targets — the output header says `"Targeting requirements from: Plans/X/requirements.md"`. Add `--file` or `--specs-dir` override for full coverage.

### FR Naming Schemes

Three distinct naming conventions coexist:
- `FR-NNN` (3-digit) — in `Specifications/dev-workflow-platform.md` only
- `FR-WF-NNN` — in `Plans/self-judging-workflow/requirements.md` and source
- `FR-dependency-X` — in `Plans/dependency-linking/requirements.md` and source

The main spec also uses `FR-0NNN` (4-digit) format for dependency seed data (`FR-0004`, `FR-0003` etc.) which are **item docIds**, not requirement IDs — easily confused.

### Known Unimplemented Requirements (as of 2026-12-16)

- **FR-dependency-seed**: No `seed.ts` exists in `Source/`. Zero `Verifies` references.
- **FR-WF-013 (OpenTelemetry)**: Metrics ✅, logging ✅, but zero `@opentelemetry/*` packages in any `package.json`. Tracing half unimplemented.
- **FR-dependency-dispatch-gating (partial)**: 400-error gating works, but `pending_dependencies` status transition missing; enum value absent.

### Key File Paths for Faster Future Audits

| What | Where |
|------|-------|
| Main spec requirements | `Specifications/dev-workflow-platform.md` lines 337–482 |
| Plan requirements (enforcer target) | `Plans/self-judging-workflow/requirements.md` |
| Dependency plan requirements | `Plans/dependency-linking/requirements.md` |
| Shared types (WorkItemStatus enum) | `Source/Shared/types/workflow.ts` |
| Dependency service | `Source/Backend/src/services/dependency.ts` |
| Dispatch gating implementation | `Source/Backend/src/routes/workflow.ts:211–300` |
| Metrics definitions | `Source/Backend/src/metrics.ts` |
| Frontend components without tests | `Source/Frontend/src/components/Layout.tsx`, `StatusBadge.tsx`, `PriorityBadge.tsx`, `TypeBadge.tsx` |

### Common Pattern Violations Found

- `eslint-disable-next-line react-hooks/exhaustive-deps` in production hooks (2 occurrences)
- Doc file `Source/Shared/api-contracts.md` references non-existent FR-070–FR-085 IDs
- Dependency plan paths (`portal/Backend/`, `portal/Frontend/`) diverge from actual paths (`Source/Backend/`, `Source/Frontend/`)

### Architecture Rules Compliance

| Rule | Status |
|------|--------|
| No console.log in production | ✅ PASS — only logger used |
| No hardcoded secrets | ✅ PASS — none found |
| All list endpoints return `{data: T[]}` | ✅ PASS — consistent |
| Every FR needs a test with `// Verifies:` | ⚠️ PARTIAL — FR-WF-* covered; FR-dependency-seed missing |
| No swallowed errors | ✅ PASS — no empty catch blocks |
| OpenTelemetry tracing | ❌ FAIL — not implemented |
| Business logic has no framework imports | ✅ PASS — services are pure TS |
