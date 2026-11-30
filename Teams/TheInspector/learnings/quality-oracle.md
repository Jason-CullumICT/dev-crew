# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

---

## 2026-11-30 — Initial Full Audit

### Project Architecture (critical context for all future runs)

This repo contains **two distinct application implementations**, not one:

| App | Source dir | Spec | FR format |
|-----|-----------|------|-----------|
| Self-Judging Workflow Engine | `Source/` | `Specifications/workflow-engine.md` | FR-WF-001 to FR-WF-013 (in `Plans/self-judging-workflow/requirements.md`) |
| Dev Workflow Platform | `portal/` | `Specifications/dev-workflow-platform.md` | FR-001 to FR-069 |
| Tiered Merge Pipeline | `platform/` | `Specifications/tiered-merge-pipeline.md` | FR-TMP-001 to FR-TMP-010 |

**Do not confuse them.** The traceability enforcer defaults to `Source/` only — it will
report false negatives when scanning `Specifications/dev-workflow-platform.md` because
it doesn't walk `portal/`.

### Traceability Enforcer Behaviour

- Default run (`python3 tools/traceability-enforcer.py`): selects the most-recently-modified
  `requirements.md` under `Plans/` and scans `Source/` + `E2E/`.
- Running against `Specifications/dev-workflow-platform.md` will show 76 "MISSING" —
  this is a **false negative** because portal/ is not in scope.
- To verify portal coverage, run a manual Python cross-reference (see audit script below).

### Quick Coverage Check Commands

```bash
# Self-Judging Workflow Engine (Source/) — official gate
python3 tools/traceability-enforcer.py

# Dev Workflow Platform (portal/) — manual check
python3 -c "
import re, os
from pathlib import Path
spec = Path('Specifications/dev-workflow-platform.md').read_text()
spec_frs = set(re.findall(r'FR-\d+', spec)) - {'FR-XXX','FR-XXXX','FR-0002','FR-0003','FR-0004','FR-0005','FR-0007'}
covered = set()
for root, _, files in os.walk('portal'):
    for f in files:
        if f.endswith(('.ts','.tsx')):
            c = Path(root,f).read_text(errors='ignore')
            if 'Verifies:' in c: covered |= set(re.findall(r'FR-\d+',c))
missing = spec_frs - covered
print(f'{len(spec_frs)-len(missing)}/{len(spec_frs)} covered')
"

# Tiered Merge Pipeline (platform/) — manual check
python3 -c "
import re, os
from pathlib import Path
spec = Path('Specifications/tiered-merge-pipeline.md').read_text()
spec_frs = set(re.findall(r'FR-TMP-\d+', spec))
covered = set()
for sdir in ['Source','E2E','portal','platform']:
    for root, _, files in os.walk(sdir):
        for f in files:
            if f.endswith(('.ts','.tsx','.js','.sh','.py')):
                c = Path(root,f).read_text(errors='ignore')
                if 'Verifies:' in c: covered |= set(re.findall(r'FR-TMP-\d+',c))
missing = spec_frs - covered
print(f'{len(spec_frs)-len(missing)}/{len(spec_frs)} covered. Missing: {sorted(missing)}')
"
```

### Key File Paths

| Purpose | Path |
|---------|------|
| Backend store (in-memory, no DB) | `Source/Backend/src/store/workItemStore.ts` |
| Backend routes | `Source/Backend/src/routes/` |
| Backend services | `Source/Backend/src/services/` |
| Shared types (Source) | `Source/Shared/types/workflow.ts` |
| Frontend pages | `Source/Frontend/src/pages/` |
| Portal shared types | `portal/Shared/types.ts`, `portal/Shared/api.ts` |
| Metrics definitions | `Source/Backend/src/metrics.ts` |
| Traceability enforcer | `tools/traceability-enforcer.py` |
| Plans | `Plans/self-judging-workflow/requirements.md` (active gate) |
| Tiered pipeline engine | `platform/orchestrator/lib/workflow-engine.js` |

### Open Findings (from 2026-11-30 audit)

| ID | Severity | Status | Summary |
|----|---------|--------|---------|
| QO-001 | P2 | OPEN | FR-TMP-008 (Dockerfile.worker gh/Playwright prereqs) has no Verifies comment |
| QO-002 | P2 | OPEN | Enforcer doesn't scan portal/ — false negatives on dev-workflow-platform spec |
| QO-003 | P2 | OPEN | Duplicate frontend test files in `tests/` and `tests/pages/` for WorkItemDetailPage + WorkItemListPage |
| QO-004 | P3 | OPEN | workflow-engine.md has no FR IDs — spec-to-plan traceability gap |
| QO-005 | P3 | OPEN | DebugPortalPage uses `// Verifies: dev-crew debug portal` (not an FR ID) |
| QO-006 | P4 | OPEN | eslint-disable in useWorkItems.ts:63 and DependencyPicker.tsx:82 without explanation |

### Spec Coverage Trend

| Run | FR Coverage | Grade |
|-----|------------|-------|
| 2026-11-30 | 98.9% (91/92 across 3 specs) | A |

### Patterns Found

- No `console.log` in production source — logger abstraction used throughout ✅
- No hardcoded secrets ✅
- No empty catch blocks — all log and respond ✅
- No `eslint-disable` file-level suppressions — only 2 line-level suppressions without explanations (P4)
- Prometheus metrics correctly used for domain-significant ops (not basic CRUD) ✅
- Route handlers correctly delegate to store/service layer ✅
