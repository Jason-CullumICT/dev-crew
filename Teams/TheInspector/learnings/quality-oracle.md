# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

---

## Audit: 2026-12-08

### Project Layout Insight
- There are **two separate apps** in this repo: `Source/` (the self-judging workflow engine) and `portal/` (debug portal / full dev-workflow-platform UI). They have independent Backend/Frontend/Shared subtrees. Traceability analysis must distinguish which app each FR targets.
- `platform/` holds the orchestrator infrastructure (server.js, workflow-engine.js) — this is where FR-TMP-* are implemented. The traceability enforcer scan dirs (`Source/`, `E2E/`) exclude platform/, so FR-TMP-* will never be enforced by the tool.

### Traceability Enforcer Gap
- `tools/traceability-enforcer.py` only checks the **most recently modified `requirements.md`** file. As of this audit it targeted `Plans/self-judging-workflow/requirements.md` (FR-WF-001–013). It does NOT scan `Plans/dependency-linking/requirements.md`, `Plans/dev-workflow-platform/requirements.md`, or others.
- This means FR-dependency-* and FR-001–FR-069 (dev-workflow-platform) requirements are not enforced automatically. They appear in Source/ with traceability comments but go unvalidated.

### Key Spec/Source Mapping
- FR-WF-001–013 → `Source/Backend/` (workflow engine) + `Source/Frontend/` (workflow engine UI)
- FR-dependency-* → Both `Source/Backend/` (workflow engine) AND `portal/Backend/` (portal) with separate implementations
- FR-TMP-001–010 → `platform/orchestrator/` (not in enforcer scan dirs)
- FR-001–FR-069 → `portal/` app (dev-workflow-platform)

### Open Implementation Gaps (portal/)
1. **FR-dependency-api-types** — `portal/Shared/api.ts` missing `blocked_by?: string[]` on `UpdateBugInput`/`UpdateFeatureRequestInput`; `portal/Frontend/src/components/shared/DependencyPicker.tsx:291-293` uses `as any` workaround.
2. **FR-dependency-seed** — No `seed.ts` file in `portal/Backend/src/database/`.
3. **FR-dependency-frontend-tests** — `portal/Frontend/tests/DependencySection.test.tsx` and `portal/Frontend/tests/BlockedBadge.test.tsx` do not exist.

### Source/ Implementation Gaps
- `Source/Backend/src/metrics.ts` references `FR-dependency-metrics` traceability but only implements 3 of the 4 required metrics (missing `dependencyCheckDuration` Histogram). The portal/ implementation correctly has all 4.

### Useful File Paths for Future Audits
- Requirements enforcer: `tools/traceability-enforcer.py`
- Source metrics: `Source/Backend/src/metrics.ts`
- Portal metrics: `portal/Backend/src/metrics.ts`
- Portal dependency picker (has `as any` casts): `portal/Frontend/src/components/shared/DependencyPicker.tsx`
- Duplicate frontend tests: `Source/Frontend/tests/{WorkItemDetailPage,WorkItemListPage}.test.tsx` AND `Source/Frontend/tests/pages/{WorkItemDetailPage,WorkItemListPage}.test.tsx`

### Spec Coverage Trend
- FR-WF-* (13 requirements): **100% traced and enforced** ✅
- FR-dependency-* in Source/: **~90% traced** (histogram metric missing) ⚠️
- FR-dependency-* in portal/: **partially implemented** — 3 open gaps ⚠️
- FR-TMP-* (10 requirements): **implemented in platform/ but not enforced** by tool ⚠️
- FR-001–069 (dev-workflow-platform): **not checked by enforcer** — needs manual audit

### Common Pattern Violations
- `eslint-disable-next-line react-hooks/exhaustive-deps` found in 2 Source/ files; may mask stale closure bugs
- Duplicate test files (`tests/Foo.test.tsx` + `tests/pages/Foo.test.tsx`) inflate apparent coverage — recommend consolidating
