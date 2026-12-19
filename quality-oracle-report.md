---

## Quality Oracle Findings

### Spec Coverage: ~96%
| Spec | Requirements | Traced | Gap |
|---|---|---|---|
| `workflow-engine.md` (FR-WF-\*) | 13 | 13 | 0 |
| `tiered-merge-pipeline.md` (FR-TMP-\*) | 10 | 9 | 1 (FR-TMP-008 untraced) |
| `dev-workflow-platform.md` | 0 FR-IDs | — | n/a (narrative spec) |

**Traceability enforcer:** `PASSED` — all 13 FR-WF-\* requirements have source references.

---

### QO-001: Routes Bypass Service Layer
- **Severity:** P2
- **Category:** architecture-violation
- **Files:**
  - `Source/Backend/src/routes/workItems.ts:44,73,79,89,134,142`
  - `Source/Backend/src/routes/workflow.ts:44,71,99,119,155,175,217,269,317,359`
  - `Source/Backend/src/routes/intake.ts:19,42`
- **Detail:** All three route files call `store.*` functions directly (e.g., `store.createWorkItem`, `store.findById`, `store.updateWorkItem`, `store.softDelete`, `store.findAll`). The CLAUDE.md architecture rule is explicit: *"No direct DB calls from route handlers — use the service layer."* The in-memory store is the data layer here. Only `router.ts`, `assessment.ts`, and `dependency.ts` are properly service-layered. CRUD operations in routes have no service intermediary.
- **Recommendation:** Extract a `WorkItemService` (or expand the existing service pattern) that owns `createWorkItem`, `updateWorkItem`, `findById`, `findAll`, `softDelete`. Route handlers call the service; the service calls the store. This also unblocks testing route logic without store coupling.
- **Cross-ref:** Route to TheFixer for remediation.

---

### QO-002: Stale Cycle-Run Artifact Hardcoded in E2E Pipeline Config
- **Severity:** P2
- **Category:** correctness
- **File:** `Source/E2E/playwright.pipeline.config.ts`
- **Detail:** The pipeline config has `testDir: "./tests/cycle-run-1774659927912-8dd3ac77"` — this directory **does not exist** in the repo. The E2E `tests/` directory itself is empty. Additionally, `baseURL` is hardcoded to `http://localhost:5105`, not the standard app frontend at `http://localhost:5173` (per CLAUDE.md). This config was left over from a specific cycle run. Any pipeline phase that invokes `playwright.pipeline.config.ts` will fail immediately with a missing testDir error.
- **Recommendation:** This file should either (a) be a template that the orchestrator generates fresh per cycle (and `.gitignore`'d), or (b) if committed, should reference a stable testDir pattern like `./tests/` with the baseURL corrected to `${process.env.APP_URL ?? 'http://localhost:5173'}`. Also add a `// Verifies: FR-TMP-003` comment.
- **Cross-ref:** Route to TheFixer. May also need platform owner awareness.

---

### QO-003: FR-TMP-008 Has No Traceability Comment
- **Severity:** P3
- **Category:** spec-drift
- **File:** `platform/Dockerfile.worker` (implementation exists, no `Verifies:` link)
- **Detail:** `Specifications/tiered-merge-pipeline.md` FR-TMP-008 specifies that the worker container must have `gh` CLI, Playwright browsers, and `GITHUB_TOKEN` passed through. The implementation exists in `Dockerfile.worker` (lines 32–40: `apt-get install -y gh`, `playwright install chromium`). However no `Verifies: FR-TMP-008` comment exists anywhere in the platform source, leaving this requirement untraced from spec to code.
- **Recommendation:** Add `# Verifies: FR-TMP-008 — Worker container prerequisites (gh CLI, Playwright)` to `Dockerfile.worker` at the relevant lines.

---

### QO-004: ESLint Suppression Comments in Production Frontend
- **Severity:** P3
- **Category:** pattern-violation
- **Files:**
  - `Source/Frontend/src/components/DependencyPicker.tsx:82`
  - `Source/Frontend/src/hooks/useWorkItems.ts:63`
- **Detail:** Both files use `// eslint-disable-next-line react-hooks/exhaustive-deps` to suppress React hooks dependency warnings. The CLAUDE.md rule prohibits "disabled linting rules (eslint-disable, nolint)". While these are sometimes technically justifiable, they should be replaced with proper dependency management (using `useCallback`/`useMemo` with stable refs) or at minimum documented with a comment explaining why the suppression is intentional and safe.
- **Recommendation:** Audit each `useEffect`/`useCallback` that triggered the suppression. Either add the missing dependency correctly or document the deliberate omission with a semantic comment, then remove the `eslint-disable` lines.

---

### JSON Summary

```json
{
  "run_date": "2026-12-19",
  "spec_coverage_pct": 96,
  "total_spec_requirements": 23,
  "traced_requirements": 22,
  "untraced_requirements": ["FR-TMP-008"],
  "traceability_enforcer": "PASSED",
  "grade": "B",
  "findings": [
    {
      "id": "QO-001",
      "severity": "P2",
      "category": "architecture-violation",
      "title": "Routes bypass service layer — direct store calls in workItems, workflow, intake routes",
      "files": [
        "Source/Backend/src/routes/workItems.ts",
        "Source/Backend/src/routes/workflow.ts",
        "Source/Backend/src/routes/intake.ts"
      ],
      "escalate_to": "TheFixer"
    },
    {
      "id": "QO-002",
      "severity": "P2",
      "category": "correctness",
      "title": "playwright.pipeline.config.ts references non-existent testDir and wrong baseURL",
      "files": ["Source/E2E/playwright.pipeline.config.ts"],
      "escalate_to": "TheFixer"
    },
    {
      "id": "QO-003",
      "severity": "P3",
      "category": "spec-drift",
      "title": "FR-TMP-008 implemented in Dockerfile.worker but no Verifies traceability comment",
      "files": ["platform/Dockerfile.worker"],
      "escalate_to": "TheFixer"
    },
    {
      "id": "QO-004",
      "severity": "P3",
      "category": "pattern-violation",
      "title": "eslint-disable-next-line in DependencyPicker.tsx and useWorkItems.ts",
      "files": [
        "Source/Frontend/src/components/DependencyPicker.tsx",
        "Source/Frontend/src/hooks/useWorkItems.ts"
      ],
      "escalate_to": "TheFixer"
    }
  ],
  "positives": [
    "All 13 FR-WF-* requirements fully traced end-to-end (spec → source → test)",
    "No console.log in production source — logger abstraction used throughout",
    "No hardcoded secrets found",
    "No empty/silent catch blocks — all suppressed catches have documented rationale",
    "No skipped/todo tests found",
    "No source files over 500 lines",
    "Services (router, assessment, dependency) correctly isolated from framework imports",
    "Shared types sourced from Source/Shared/types/workflow.ts — no inline re-definitions"
  ]
}
```

---

**Overall Grade: B** — 0 P1s, 2 P2s (architecture pattern + stale pipeline artifact), 2 P3s. Spec coverage strong at 96% with the traceability enforcer passing clean. The systemic store-bypass pattern (QO-001) is the highest-priority remediation target.
