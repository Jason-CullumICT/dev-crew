# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

---

## Audit Run: 2026-12-27

### Spec Coverage Trend

| Spec file | FRs defined | FRs traced in Source/ | Coverage |
|-----------|-------------|----------------------|----------|
| `Specifications/dev-workflow-platform.md` | 69 (FR-001–FR-069) | 0 | **0%** |
| `Plans/self-judging-workflow/requirements.md` | 13 (FR-WF-001–FR-WF-013) | 13 | **100%** |
| `Plans/dependency-linking/requirements.md` | 16 (FR-dependency-*) | ~14 (see notes) | ~88% (FR-dependency-search route missing) |

### Key Findings

1. **Spec–implementation domain mismatch (P1)**: `Specifications/dev-workflow-platform.md` describes a "feature request / bug report / development cycle" platform (FR-001–FR-069). The actual `Source/` codebase implements a "self-judging work-item workflow engine" (FR-WF-*). These are distinct domain models. The traceability enforcer (by design) targets `Plans/` not `Specifications/`, so this 0% gap is invisible to CI gates.

2. **Missing search route (P2)**: `GET /api/search` is specified (FR-dependency-search), tested in `Source/Backend/tests/routes/search.test.ts` (5 test cases), but NOT registered in `Source/Backend/src/app.ts`. All 5 tests fail.

3. **Empty E2E suite (P2)**: `Source/E2E/` contains playwright configs but has NO tests/ directory. `package.json` test script exits 1 by default.

4. **Traceability enforcer blind to `FR-dependency-*` IDs (P2)**: Enforcer regex `FR-\d+` does not match `FR-dependency-search`, `FR-dependency-service`, etc. These 16 requirement IDs completely bypass the traceability gate.

5. **eslint-disable suppressions (P3)**: `DependencyPicker.tsx:82` and `hooks/useWorkItems.ts:63` suppress `react-hooks/exhaustive-deps` without documented justification.

6. **Stale plan delta doc (P3)**: `Plans/dependency-linking/requirements.md` delta table marks `BlockedBadge.test.tsx` and `DependencySection.test.tsx` as ❌ Missing, but both files now exist in `Source/Frontend/tests/components/`.

### Useful File Paths for Future Audits

| Path | Purpose |
|------|---------|
| `Plans/self-judging-workflow/requirements.md` | Active requirements enforcer uses (FR-WF-*) |
| `Plans/dependency-linking/requirements.md` | Dependency feature requirements (FR-dependency-*) — enforcer blind to these |
| `Specifications/dev-workflow-platform.md` | Master spec — 69 FRs, none in Source/ yet |
| `Source/Backend/src/app.ts` | Route registration — search not wired in |
| `Source/Backend/tests/routes/search.test.ts` | Intentionally failing — documents unimplemented route |
| `tools/traceability-enforcer.py` | Uses regex `FR-\d+`; misses `FR-dependency-*` IDs |

### Common Pattern Violations

- `eslint-disable-next-line react-hooks/exhaustive-deps` with no justification comment
- Non-numeric FR ID suffixes (FR-dependency-*) evade enforcer

### Improving / Declining

- Self-judging-workflow coverage: **stable at 100%**
- Dependency-linking coverage: **~88%, stable** (search route still unimplemented)
- Main Specifications/ coverage: **0%, no movement** (different domain model in Source/)
