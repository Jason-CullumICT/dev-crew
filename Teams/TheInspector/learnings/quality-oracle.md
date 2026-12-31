# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

---

## Audit: 2026-12-31 — Full Audit

### Spec Coverage Trend
- **self-judging-workflow plan**: 13/13 FRs covered — **100%** ✅
- **dependency-linking plan**: 16/16 FRs appear implemented in Source/ (plan docs reference stale `portal/` paths)
- **workflow-engine.md domain spec**: No FR-IDs in the spec itself — IDs only exist in the plan file
- **tiered-merge-pipeline.md spec**: FR-TMP-001..010 implemented in `platform/` (outside Source/ scope)

### Key Files for Fast Future Audits
| Path | Purpose |
|------|---------|
| `Plans/self-judging-workflow/requirements.md` | Active requirements, enforcer default target |
| `Plans/dependency-linking/requirements.md` | ⚠️ STALE — references `portal/` paths, impl is in `Source/` |
| `Source/Backend/src/routes/` | 3 route files directly import from store (architecture violation) |
| `Source/Frontend/src/pages/DebugPortalPage.tsx` | Missing test file |
| `Source/Frontend/src/api/client.ts:26` | Silent JSON parse catch — intentional but undocumented |
| `tools/traceability-enforcer.py` | Only enforces most-recently-modified plan by default |

### Common Pattern Violations Found
1. **Store access from routes** — `workItems.ts`, `workflow.ts`, `intake.ts` all import directly from `store/workItemStore`. Architecture rule says "use the service layer."
2. **Enforcer blind spots** — The traceability enforcer only targets the most-recently-modified `requirements.md`. Plans other than `self-judging-workflow` are never checked automatically.
3. **Enforcer regex false positives** — `FR-[A-Z0-9-]+` matches seed data item IDs (e.g. `FR-0002` in prose text "FR-0004 blocked_by FR-0003") producing false failures when run against `dependency-linking`.
4. **Domain specs lack FR-IDs** — `workflow-engine.md` uses prose tables without IDs. All traceable IDs live in the plan file, not the spec. Breaks "specs are source of truth" rule.

### Useful Grep Commands
```bash
# Architecture: direct store imports in routes
grep -rn "import.*store/workItemStore" Source/Backend/src/routes/

# Traceability: all Verifies comments
grep -rn "Verifies:" Source/ | grep "FR-"

# Missing Verifies in recently touched files
git log --since="14 days ago" --name-only --pretty=format: -- Source/ | sort -u | grep ".ts$"

# Run enforcer on a specific plan
python3 tools/traceability-enforcer.py --plan dependency-linking
```

### Prior P1/P2 Findings
_First run — no priors._

---

_Updated: 2026-12-31_
