# TheInspector — Audit Report

**Audit ID:** `run-20261214-170945`  
**Date:** 2026-12-14  
**Branch:** `audit/inspector-2026-12-14-535c4a`  
**Grade:** **D**  
**Scope:** Full codebase · Static analysis (services offline)  
**Specialists:** quality-oracle ✅ · dependency-auditor ✅ · performance-profiler ⏭ · chaos-monkey ⏭

---

## Grade: D — Block Deployment

> **Why D:** 6 critical CVEs (CVSS 8.1–9.8) across the dependency chain. Config thresholds require zero P1s for grade C or better. P1 count = 6 → Grade D.

---

## Finding Counts

| Severity | Count | Escalated |
|----------|-------|-----------|
| **P1** | 6 | 3 → TheGuardians |
| **P2** | 10 | 0 |
| **P3** | 4 | 0 |
| **P4** | 0 | — |
| **Total** | **20** | **3** |

---

## Escalations → TheGuardians

Three P1 injection/RCE vulnerabilities are escalated to TheGuardians per `config.escalation.security_triggers`:

| ID | Package | Vulnerability | CVSS | Trigger |
|----|---------|---------------|------|---------|
| DEP-002 | handlebars | RCE via AST injection | 9.8 | injection |
| DEP-003 | protobufjs | RCE via code generation prototype pollution | 9.8 | injection |
| DEP-005 | cross-spawn | Command injection on Windows | 8.1 | injection |

**Action:** TheGuardians security audit required before this branch merges.

---

## P1 Summary (All)

| ID | Title | CVSS | Action |
|----|-------|------|--------|
| DEP-001 | proxy-addr IP spoofing | 9.1 | `npm update proxy-addr` in 3 projects |
| DEP-002 | handlebars RCE via AST injection | 9.8 | `npm update handlebars` · **TheGuardians** |
| DEP-003 | protobufjs RCE via code gen | 9.8 | `npm update protobufjs` · **TheGuardians** |
| DEP-004 | vitest arbitrary file read/exec | 9.8 | `npm update vitest` (→ v4+) |
| DEP-005 | cross-spawn command injection | 8.1 | `npm update cross-spawn` · **TheGuardians** |
| DEP-006 | tinypool prototype pollution RCE | unscored | Resolved by vitest v4+ update |

---

## P2 Summary

| ID | Category | Title | File |
|----|----------|-------|------|
| QO-001 | spec-drift | dev-workflow-platform.md defines 87 unimplemented FRs | Specifications/dev-workflow-platform.md |
| QO-002 | spec-drift | FR-dependency-search route not wired — DependencyPicker will 404 | Source/Backend/src/app.ts |
| QO-003 | arch-violation | 3 route files import directly from workItemStore | Source/Backend/src/routes/workItems.ts:12 |
| QO-004 | pattern-violation | Silent error swallow in api/client.ts catch block | Source/Frontend/src/api/client.ts:26 |
| DEP-007 | dep-vuln | 36 High CVEs across 10 npm projects | */package-lock.json |
| DEP-008 | dep-vuln | 84 Moderate CVEs across 10 npm projects | */package-lock.json |

---

## Spec Coverage

| Scope | Coverage |
|-------|----------|
| Traceability enforcer (FR-WF-001–013) | **100%** (13/13) ✅ |
| Broad (all defined FRs) | **25%** (29/116) |
| Ghost spec FRs (dev-workflow-platform.md) | 87 — deferred/stale |

---

## Output Files

- **HTML Report:** `Teams/TheInspector/findings/audit-2026-12-14-D.html`
- **Bug Backlog:** `Teams/TheInspector/findings/bug-backlog-2026-12-14.json`

---

## Immediate Action Required

```bash
# Phase 1 — Today (unblocks deployment)
cd Source/Backend && npm update proxy-addr handlebars cross-spawn body-parser brace-expansion
cd Source/Frontend && npm update vitest browserslist form-data ws  # Note: vitest requires v4+
cd platform/orchestrator && npm update proxy-addr body-parser @grpc/grpc-js protobufjs path-to-regexp
cd portal/Backend && npm update proxy-addr body-parser @grpc/grpc-js protobufjs vitest

# Verify — zero critical CVEs must remain
npm audit --audit-level=critical --workspaces

# Phase 2 — This sprint
# Implement Source/Backend/src/routes/search.ts (QO-002)
# Create workItemService.ts abstraction (QO-003)
# Add npm audit to CI/CD pipeline

# Phase 3 — Next sprint
# Major version migrations: express 4→5, pino 8→10, uuid 9→14
# Extend traceability-enforcer.py to cover FR-dependency-* IDs
```
