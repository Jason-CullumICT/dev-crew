## Quality Oracle Audit — 2026-11-30

**Grade: A** | Spec coverage 98.9% (91/92 FRs across all three specs) | 0 P1 · 3 P2 · 2 P3 · 1 P4

---

### Spec Coverage

The repo contains **three tracked specs** across two separate applications:

| Specification | FRs | Covered | % |
|---|---|---|---|
| `dev-workflow-platform.md` → `portal/` | 69 | 69 | **100%** |
| `workflow-engine.md` → `Source/` | 0 FR IDs (plan-level only) | 13/13 FR-WF via plan | **100%** |
| `tiered-merge-pipeline.md` → `platform/` | 10 | 9 | **90%** ⚠️ |

The standard enforcer gate (`python3 tools/traceability-enforcer.py`) targets `Plans/self-judging-workflow/requirements.md` and passes (all 13 FR-WF-XXX covered in `Source/`).

---

### Findings

**QO-001 — FR-TMP-008 untraced (P2 · spec-drift)**
`Specifications/tiered-merge-pipeline.md:102` — "Worker Container Prerequisites" (gh CLI in Dockerfile.worker, Playwright installable) has no `# Verifies: FR-TMP-008` comment anywhere in the codebase. The requirement may be satisfied but can't be audited. **Fix:** add the comment to `platform/orchestrator/Dockerfile.worker`.

**QO-002 — Traceability enforcer blind to `portal/` (P2 · architecture-violation)**
`tools/traceability-enforcer.py:78` — `source_dirs` is hard-coded to `["Source", "E2E"]`. Running the enforcer against `Specifications/dev-workflow-platform.md` falsely reports 76 missing FRs (all 69 real ones live in `portal/`). **Fix:** add `"portal"` to `source_dirs`, or thread `inspector.config.yml`'s `source.dirs` into the enforcer.

**QO-003 — Duplicate frontend test files (P2 · test-coverage)**
Two independent test files exist for the same components:
- `tests/WorkItemDetailPage.test.tsx` (368 lines) **and** `tests/pages/WorkItemDetailPage.test.tsx` (393 lines)
- `tests/WorkItemListPage.test.tsx` (286 lines) **and** `tests/pages/WorkItemListPage.test.tsx` (262 lines)

Both sets carry valid `// Verifies:` comments but cover slightly different cases — maintenance drift risk. **Fix:** consolidate into `tests/pages/` (consistent with other modules), merging unique cases first.

**QO-004 — `workflow-engine.md` has no FR IDs (P3 · spec-drift)**
`Specifications/workflow-engine.md` is 162 lines of domain description with zero FR-XXX identifiers. CLAUDE.md requires traceability back to specs, but there's nothing in the spec to trace to. The plan file fills the gap but adds an indirection layer. **Fix:** add a `Traces to: Plans/self-judging-workflow/requirements.md` header (same pattern as `tiered-merge-pipeline.md`).

**QO-005 — DebugPortalPage uses non-standard traceability ref (P3 · pattern-violation)**
`Source/Frontend/src/pages/DebugPortalPage.tsx:1` — `// Verifies: dev-crew debug portal` is prose, not an FR ID. The enforcer regex (`FR-[A-Z0-9-]+`) won't match it. **Fix:** either add a real FR ID or document it as `// Not traced: internal dev tooling`.

**QO-006 — `eslint-disable` without explanation (P4 · nit)**
`useWorkItems.ts:63` and `DependencyPicker.tsx:82` suppress `react-hooks/exhaustive-deps` with no comment explaining why. Risk of stale closures. **Fix:** add a one-liner explanation.

---

Findings written to `Teams/TheInspector/findings/audit-2026-11-30-A.md`. Learnings updated at `Teams/TheInspector/learnings/quality-oracle.md`.
