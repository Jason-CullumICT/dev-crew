# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

---

## Audit: 2026-12-15

### Spec Coverage Trend

| Scope | FR Count | Traced | Coverage |
|-------|----------|--------|----------|
| `Plans/self-judging-workflow/requirements.md` | 13 (FR-WF-*) | 13 | **100%** |
| `Plans/dependency-linking/requirements.md` | ~16 (FR-dependency-*) | ~12 | **~75%** |
| `Specifications/dev-workflow-platform.md` | 69 (FR-001–FR-049+) | 0 | **0%** |
| `Specifications/workflow-engine.md` | 0 (no FR-NNN IDs) | — | — |
| **Effective overall** | **~98** | **~25** | **~26%** |

> The traceability-enforcer.py tool reports "PASSED" but only checks the most recently modified
> `Plans/*/requirements.md` file — it does NOT scan `Specifications/`. This is a known scope gap (see QO-002).

### Key File Paths (for faster future audits)

| What | Path |
|------|------|
| Main spec (superseded) | `Specifications/dev-workflow-platform.md` |
| Active workflow spec | `Specifications/workflow-engine.md` |
| Active plan requirements | `Plans/self-judging-workflow/requirements.md` |
| Dependency plan reqs | `Plans/dependency-linking/requirements.md` (references old `portal/` paths — stale) |
| Traceability tool | `tools/traceability-enforcer.py` |
| Backend routes | `Source/Backend/src/routes/` (4 files) |
| Backend services | `Source/Backend/src/services/` (5 files) |
| Backend store | `Source/Backend/src/store/workItemStore.ts` |
| Frontend tests | `Source/Frontend/tests/` (has duplicate test files in `/tests/` and `/tests/pages/`) |

### Common Pattern Violations Found (2026-12-15)

1. **Route-to-Store bypass** (P1): `workItems.ts`, `workflow.ts`, `intake.ts` all call `store.*` directly — bypassing the service layer. Architecture rule mandates all data access go through services.

2. **Spec product mismatch** (P1): `Specifications/dev-workflow-platform.md` describes a different product (feature requests, bug reports, dev cycles) from the actual implementation (self-judging work item workflow). The spec was superseded but never marked obsolete.

3. **Traceability enforcer blind spot** (P1): `python3 tools/traceability-enforcer.py` only checks the most recently modified `Plans/*/requirements.md` — not `Specifications/`. Running it gives false confidence.

4. **Duplicate frontend test files** (P2): `tests/WorkItemDetailPage.test.tsx` duplicates `tests/pages/WorkItemDetailPage.test.tsx`; same for WorkItemListPage. Created when tests were reorganized into subdirs.

5. **E2E npm test script not wired** (P2): `Source/E2E/package.json` has `"test": "echo \"Error: no test specified\" && exit 1"` — the verification gate `npm test --workspaces` will error.

6. **eslint-disable-next-line** (P3): Two suppressions of `react-hooks/exhaustive-deps` in `useWorkItems.ts:63` and `DependencyPicker.tsx:82`.

### Traceability Namespace Conventions

The project uses two separate FR naming schemes:
- **`FR-NNN`** (e.g., `FR-001`): Used in `Specifications/dev-workflow-platform.md` — the original dev platform spec. These are **untraced** in the current source.
- **`FR-WF-NNN`** and **`FR-dependency-*`**: Used in `Plans/*/requirements.md` — the active implementation. These ARE traced in source with `// Verifies:` comments.

Agents should use `FR-WF-*` / `FR-dependency-*` IDs when writing new traceability comments.
