# Quality Oracle Learnings

_Persistent learnings for the quality oracle agent. Updated after each audit run._

---

## Run History

### 2026-12-17 — First Full Audit

**Grade: B** (0 P1, 3 P2, 3 P3, 1 P4)

---

## Architecture of This Repository

This repo has **two separate apps** — a critical fact for all future audits:

| App | Directory | FR Pattern | Status |
|-----|-----------|-----------|--------|
| **Self-Judging Workflow Engine** | `Source/` | `FR-WF-\d+`, `FR-dependency-*` | Active |
| **Dev Workflow Platform (portal)** | `portal/` | `FR-\d+` (FR-001 to FR-095+) | Active |

The traceability enforcer (`tools/traceability-enforcer.py`) only scans `Source/` and `E2E/`. It **does not scan `portal/`**. Any plan-based enforcer run against `Plans/dev-workflow-platform` will falsely report ~32 FRs as MISSING because they're implemented in `portal/`.

**When auditing**: Always check both `Source/` and `portal/` for traceability comments.

---

## Spec / Plan Structure

| File | Covers | FR Count |
|------|--------|----------|
| `Specifications/workflow-engine.md` | Domain narrative for Source/ app | 0 (no FR IDs, just domain spec) |
| `Specifications/dev-workflow-platform.md` | Domain narrative for portal/ app | 69+ (same FRs as Plans/dev-workflow-platform) |
| `Plans/self-judging-workflow/requirements.md` | Detailed FRs for Source/ | 13 (FR-WF-001 to FR-WF-013) |
| `Plans/dependency-linking/requirements.md` | Dependency feature FRs | 16 (FR-dependency-*) |
| `Plans/dev-workflow-platform/requirements.md` | Detailed FRs for portal/ | 32 |

---

## Key Fast-Audit Paths

```bash
# Source/ traceability
grep -rn "Verifies:" Source/ | grep -oP "FR-[A-Z0-9-]+" | sort -u

# portal/ traceability  
grep -rn "Verifies:" portal/ | grep -oP "FR-[A-Z0-9-]+" | sort -u

# Run enforcer for Source/ app
python3 tools/traceability-enforcer.py --plan self-judging-workflow

# Run enforcer for portal/ app (will fail — does not scan portal/)
# KNOWN BUG: QO-001 — enforcer doesn't scan portal/
python3 tools/traceability-enforcer.py --plan dev-workflow-platform

# Check architecture violations (direct store access in routes)
grep -rn "import \* as store\|store\." Source/Backend/src/routes/
```

---

## Persistent Findings (Open P1/P2)

| ID | Status | Finding |
|----|--------|---------|
| QO-001 | **OPEN** | Enforcer doesn't scan `portal/` — false failures on dev-workflow-platform plan |
| QO-002 | **OPEN** | Routes call store directly (architecture violation) in `workflow.ts`, `workItems.ts`, `intake.ts` |
| QO-003 | **OPEN** | `FR-dependency-seed` unimplemented — no `portal/Backend/src/database/seed.ts` |

---

## Spec Coverage Trend

| Date | Coverage | P1 | P2 | Grade |
|------|---------|----|----|-------|
| 2026-12-17 | 97% (of active plans) | 0 | 3 | B |

---

## Common Patterns Found

- **Architecture violation hotspot**: `Source/Backend/src/routes/` files (workflow.ts, workItems.ts, intake.ts) all import `workItemStore` directly — violates "no DB calls from route handlers" rule
- **Traceability comments in portal/**: 1074 instances — well-traced; pattern is `FR-\d+`
- **Traceability comments in Source/**: ~200+ instances — well-traced; patterns are `FR-WF-\d+` and `FR-dependency-*`
- **Test quality**: Good — no empty catch blocks, no skipped tests, all test files have assertions
- **Production hygiene**: Good — no console.log, no hardcoded secrets, no files over 500 lines
