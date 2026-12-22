# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

## Audit History

### 2026-12-22 — First Full Audit

**Grade:** D (P1 findings present; enforcer misconfigured)

#### Spec Coverage Trend
- FR-WF-001 to FR-WF-013 (workflow-engine): **100%** traced
- FR-dependency-* (dependency-linking): **80%** traced (3 open)
- FR-001 to FR-069 (dev-workflow-platform): **0%** traced — entire spec unimplemented in Source/
- FR-TMP-001 to FR-TMP-010 (tiered-merge-pipeline): **0%** in Source/ — may be in platform/
- **Overall across all Specifications: ~22% coverage**

#### Key Discovery: Two Distinct Product Systems
The `Specifications/` directory contains specs for two different products:
1. **Self-Judging Workflow Engine** (`workflow-engine.md` / `Plans/self-judging-workflow/`) — This is what `Source/` implements (FR-WF-* IDs)
2. **Dev Workflow Platform** (`dev-workflow-platform.md`) — A separate database-backed platform. NOT implemented in Source/. The `portal/` directory may implement parts of this.

The dependency tracking feature (FR-dependency-*) bridges both — implemented in Source/ as workflow-engine extensions, also specified in dev-workflow-platform.md.

#### Critical Tool Gap
`tools/traceability-enforcer.py` auto-detects the most recently modified `requirements.md` in `Plans/` only. It never scans `Specifications/` directly. This means it passed on 13 FRs while 76+ platform FRs are untraced. The tool itself is misleading without explicit `--file` targeting.

#### Architecture Violation — Direct Store Calls
Three route files import directly from `workItemStore`:
- `Source/Backend/src/routes/workflow.ts:15`
- `Source/Backend/src/routes/workItems.ts:12`  
- `Source/Backend/src/routes/intake.ts:4`

This violates the "No direct DB calls from route handlers" rule. These files use the store AND services — mixed pattern.

#### Useful File Paths
- Traceability enforcer: `tools/traceability-enforcer.py`
- Workflow engine spec: `Specifications/workflow-engine.md`
- Platform spec (unimplemented): `Specifications/dev-workflow-platform.md`
- Pipeline spec (unimplemented in Source): `Specifications/tiered-merge-pipeline.md`
- Self-judging-workflow requirements: `Plans/self-judging-workflow/requirements.md` (13 FRs, all pass)
- Dependency requirements: `Plans/dependency-linking/requirements.md` (documents 3 missing items)

#### Common Pattern Violations Found
- `eslint-disable` for `react-hooks/exhaustive-deps` in 2 frontend files
- Non-standard Verifies comment in `DebugPortalPage.tsx` (not an FR-XXX ID)

## Learnings

1. **Always run enforcer with `--file Specifications/*.md`** when doing a full audit — the auto-detect mode will pick up an unrelated plan file and report false coverage.

2. **dev-workflow-platform.md is a spec for a separate system** (the portal/ product). Do not flag its FRs as Source/ violations unless Source/ claims to implement that spec.

3. **tiered-merge-pipeline.md FR-TMP-* belong to platform/** (orchestrator). Check `platform/` for implementations before flagging as missing.

4. **The dependency-linking requirements.md explicitly tracks open items** — read it first before re-discovering them. It's a living delta doc.

5. **Route files mix direct store calls with service calls** — this is the established pattern in this codebase, though it violates CLAUDE.md's service-layer rule. Flag as P2.
