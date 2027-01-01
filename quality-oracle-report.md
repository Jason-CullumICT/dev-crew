---

## Quality Oracle Findings — 2027-01-01

### Spec Coverage: **91%** (97 / 107 FRs traced)

| Spec | FRs | Status |
|------|-----|--------|
| `workflow-engine.md` | 13 FR-WF-* | ✅ All implemented (`Source/`) |
| `dev-workflow-platform.md` | 69 FR-001–069 + ~15 FR-dependency-* | ✅ All implemented (`portal/`) |
| `tiered-merge-pipeline.md` | 10 FR-TMP-* | ❌ **Zero implementation** |

> ⚠️ The traceability enforcer scans **13 of 107 FRs** — its PASS result covers only the self-judging-workflow plan.

---

### Grade: **C**

> 2 P1 findings disqualify A/B. 91% spec coverage easily clears C's 40% floor.

---

### QO-001 — Traceability enforcer blind to 94+ active FRs
- **Severity:** P1  
- **Category:** spec-drift  
- **File:** `tools/traceability-enforcer.py`  
- **Detail:** The enforcer auto-selects the most-recently-modified `Plans/*/requirements.md`, which is the self-judging-workflow plan (13 FRs). It is invisible to `dev-workflow-platform.md` (69 FRs), `FR-dependency-*` requirements (~15), and `tiered-merge-pipeline.md` (10 FRs). A PASS result at the verification gate proves only 12% of total requirements are traced.  
- **Recommendation:** Expand the enforcer to scan all `Specifications/*.md` files for FR IDs, or create per-spec enrollment files and run the enforcer with `--file` for each active spec in CI.

---

### QO-002 — tiered-merge-pipeline spec (10 FRs) has zero implementation
- **Severity:** P1  
- **Category:** spec-drift  
- **File:** `Specifications/tiered-merge-pipeline.md`  
- **Detail:** FR-TMP-001 through FR-TMP-010 cover risk classification, Playwright E2E generation, live E2E runner, auto-PR creation, AI review, auto-merge, env config, worker Docker prerequisites, run JSON extensions, and error handling. No `// Verifies: FR-TMP-*` comment exists anywhere in `Source/` or `portal/`. `Source/E2E/tests/` does not exist. No `Plans/tiered-merge-pipeline/requirements.md` was created to enroll the spec.  
- **Recommendation:** Either (a) create `Plans/tiered-merge-pipeline/requirements.md` and implement, or (b) mark the spec `DEFERRED` in its header and remove from active scanning.

---

### QO-003 — `pending_dependencies` status absent from `WorkItemStatus`
- **Severity:** P2  
- **Category:** spec-drift  
- **File:** `Source/Shared/types/workflow.ts:5`  
- **Detail:** `FR-dependency-dispatch-gating` requires that items blocked by unresolved blockers get status `pending_dependencies`. This value exists correctly in `portal/Shared/types.ts` (both `FeatureRequestStatus` and `BugStatus`). But `WorkItemStatus` in `Source/` has no such value. The implementation falls back to a `hasUnresolvedBlockers: boolean` flag — a behavioral deviation. The Verifies comment at line 213 claims support for this status but the enum value is absent.  
- **Recommendation:** Add `WorkItemStatus.PendingDependencies = 'pending-dependencies'`, add it to `VALID_STATUS_TRANSITIONS`, and update dispatch-gating logic to set this status.

---

### QO-004 — OpenTelemetry absent from `Source/` backend (CLAUDE.md architecture rule)
- **Severity:** P2  
- **Category:** architecture-violation  
- **File:** `Source/Backend/src/utils/logger.ts`  
- **Detail:** CLAUDE.md mandates auto-injection of trace/span IDs and W3C `traceparent` propagation. `workflow-engine.md` lists OTel as a non-functional requirement. `Source/Backend/package.json` has zero `@opentelemetry/*` packages. The logger emits `{timestamp, level, message}` only — no trace context. By contrast, `portal/Backend` correctly implements OTel via `portal/Backend/src/lib/tracing.ts`.  
- **Recommendation:** Add OTel packages to `Source/Backend`, create `src/tracing.ts` mirroring portal's pattern, inject `trace_id`/`span_id` into log entries, add a new FR to the self-judging-workflow plan.

---

### QO-005 — DebugPortalPage is an unlinked implementation (no spec FR)
- **Severity:** P3  
- **Category:** spec-drift  
- **File:** `Source/Frontend/src/pages/DebugPortalPage.tsx:1`  
- **Detail:** The file's only Verifies comment is `// Verifies: dev-crew debug portal` — not a valid FR ID. No specification document mentions a debug portal iframe page. Per CLAUDE.md: "Every decision and line of code must trace back to a specification."

---

### QO-006 — Duplicate test files for WorkItemDetailPage and WorkItemListPage
- **Severity:** P3  
- **Category:** test-coverage  
- **File:** `Source/Frontend/tests/`  
- **Detail:** Two test files exist for each component: `tests/WorkItemDetailPage.test.tsx` (368 lines) and `tests/pages/WorkItemDetailPage.test.tsx` (393 lines); same for WorkItemListPage (286 vs 262 lines). Both cover the same component under the same FR-WF IDs, creating maintenance debt and potential CI double-run cost.  
- **Recommendation:** Consolidate to `tests/pages/` (more thorough version); delete the root-level duplicates.

---

### QO-007 — `eslint-disable` without explanation in two production files
- **Severity:** P4  
- **Category:** pattern-violation  
- **Files:** `Source/Frontend/src/hooks/useWorkItems.ts:63`, `Source/Frontend/src/components/DependencyPicker.tsx:82`  
- **Detail:** Two `eslint-disable-next-line react-hooks/exhaustive-deps` comments suppress the hooks exhaustive-deps rule with no explanatory comment. CLAUDE.md requires explicitly documenting why any error suppression is intentional.

---

### QO-008 — `Source/Frontend/tests/setup.ts` has zero Verifies comments
- **Severity:** P4  
- **Category:** test-coverage  
- **File:** `Source/Frontend/tests/setup.ts`  
- **Detail:** Inconsistent with the project's traceability policy applied uniformly to all other test files.

---

**Bug backlog written to:** `Teams/TheInspector/findings/bug-backlog-2027-01-01.json`  
**Learnings updated at:** `Teams/TheInspector/learnings/quality-oracle.md`
