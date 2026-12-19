# TheInspector — Audit Report

**Audit Date:** 2026-12-19  
**Project:** dev-crew Source App  
**Branch:** `audit/inspector-2026-12-19-201d5f`  
**Overall Grade:** 🟠 **D**  
**Scope:** Full codebase · Static mode (services offline)

---

## Grade Rationale

| Threshold | Rule | Actual | Pass? |
|-----------|------|--------|-------|
| Grade A | max_p1: 0, max_p2: 3, spec ≥ 80% | 5 P1, 12 P2, 96% | ❌ |
| Grade B | max_p1: 0, max_p2: 8, spec ≥ 60% | 5 P1, 12 P2, 96% | ❌ |
| Grade C | max_p1: 2, max_p2: 15, spec ≥ 40% | **5 P1 > threshold of 2** | ❌ |
| Grade D | Anything worse than C | 5 P1 findings | ✅ |

**D is driven entirely by dependency CVEs.** Code quality (quality-oracle) earned a **B** on its own — 96% spec coverage, traceability enforcer passed, no hardcoded secrets, no silent catches.

---

## Scorecard

| Severity | Count | Source |
|----------|-------|--------|
| **P1 Critical** | **5** | 5× dependency CVEs |
| **P2 High** | **12** | 2× quality-oracle + 10× dependency CVEs |
| **P3 Moderate** | **13** | 2× quality-oracle + 11× dependency CVEs |
| **P4 Low** | 0 | — |
| **Escalated → TheGuardians** | 2 | DEP-004, DEP-005 |
| **Spec Coverage** | 96% | 22/23 requirements traced |
| **Dynamic Tests** | 0 | Services offline |
| **Fixed (baseline)** | 0 | First audit |

---

## ⚠ Security Escalations → TheGuardians

Two findings match the escalation policy and must be reviewed by TheGuardians **before next release:**

### [ESCALATE] DEP-004 — Protobufjs Arbitrary Code Execution
- **Trigger:** "injection" escalation rule
- **Package:** `protobufjs ≤7.5.4` (via `@grpc/grpc-js`) in `platform/orchestrator`
- **CVE:** GHSA-xq3m-2v4x-88gg · **CVSS 9.8**
- **Impact:** Code-generation gadget allows injection of arbitrary JavaScript executed in the orchestrator process — which controls the Docker socket. Full host compromise possible.
- **Interim fix:** `cd platform/orchestrator && npm update @grpc/grpc-js@1.14.5+`

### [ESCALATE] DEP-005 — Proxy-Addr IPv6-Mapped IPv4 Access Control Bypass
- **Trigger:** "auth bypass" / "missing access control" escalation rule
- **Package:** `proxy-addr 1.1.0–2.0.7` (via `express`) in `platform/orchestrator`
- **CVE:** GHSA-jqcg-44mw-7w3h · **CVSS 9.1**
- **Impact:** Attacker forges `::ffff:127.0.0.1` to appear as localhost, bypassing any IP-based access restriction on orchestrator admin endpoints.
- **Interim fix:** `cd platform/orchestrator && npm update express@4.21.0+`

---

## P1 Critical Findings

| ID | Title | Package / File | CVE | CVSS | Fix |
|----|-------|---------------|-----|------|-----|
| **DEP-001** | Vite Network-Exposed Dev Server RCE | `Source/Frontend` · vite ~5.4.0 | GHSA-p4f5-76q4-ffq7 | Critical | `npm update vite@6.4.6+` |
| **DEP-002** | Vitest UI Arbitrary File Read + RCE | `Source/Frontend` · vitest ~2.0.5 | GHSA-5xrq-8626-4rwp | 9.8 | `npm update vitest@5.1.2+` |
| **DEP-003** | Tinypool Prototype Pollution → RCE | `Source/Frontend` (via vitest) | GHSA-5gmw-xhrv-c9v3 + GHSA-85c8-ppgw-ccpr | Critical | `npm update vitest@5.1.2+` |
| **DEP-004** ⚠ | **Protobufjs Arbitrary Code Execution** | `platform/orchestrator` | GHSA-xq3m-2v4x-88gg | 9.8 | `npm update @grpc/grpc-js@1.14.5+` |
| **DEP-005** ⚠ | **Proxy-Addr Access Control Bypass** | `platform/orchestrator` | GHSA-jqcg-44mw-7w3h | 9.1 | `npm update express@4.21.0+` |

---

## Cross-Reference Map (Root Cause Clusters)

Fixing one dependency chain resolves multiple CVEs simultaneously:

| Root Cause | Findings | Single Fix | Impact |
|-----------|---------|-----------|--------|
| Frontend dev tooling on vite 5.x / vitest 2.x | DEP-001, 002, 003, 007, 008, 010, 012 | `npm update vite@6.4.6+ vitest@5.1.2+` in Source/Frontend | **7 findings (3 P1 + 4 P2)** |
| Orchestrator express@4.18.x not updated | DEP-005, 009, 011, 015 | `npm update express@4.21.0+` in platform/orchestrator | **4 findings (1 P1 + 3 P2)** |
| Orchestrator @grpc/grpc-js outdated | DEP-004, 014 | `npm update @grpc/grpc-js@1.14.5+` in platform/orchestrator | **2 findings (1 P1 + 1 P2)** |

---

## P2 High-Severity Findings

| ID | Category | Title | File / Package | Route To |
|----|---------|-------|---------------|---------|
| QO-001 | Architecture | Routes bypass service layer — direct store calls in workItems, workflow, intake | `Source/Backend/src/routes/` | TheFixer |
| QO-002 | Correctness | playwright.pipeline.config.ts references deleted testDir + wrong baseURL | `Source/E2E/playwright.pipeline.config.ts` | TheFixer |
| DEP-006 | CVE ReDoS | React-Router polynomial ReDoS + 5 open redirects | react-router-dom 6.26.0 | TheFixer |
| DEP-007 | CVE DoS | Browserslist unbounded cache → OOM (CVSS 7.5) | Source/Frontend | TheFixer |
| DEP-008 | CVE Path Traversal | PostCSS arbitrary file read via sourceMappingURL (CVSS 7.5) | Source/Frontend | TheFixer |
| DEP-009 | CVE CRLF | Form-Data CRLF injection → HTTP header injection | platform/orchestrator | TheFixer |
| DEP-010 | CVE DoS | Nanoid infinite loop + integer overflow (3 CVEs, CVSS 7.4) | Source/Frontend | TheFixer |
| DEP-011 | CVE DoS | Body-parser crash on compressed request + trailing bytes | platform/orchestrator | TheFixer |
| DEP-012 | CVE DoS | Source-map-js event-loop DoS (CVSS 7.5) | Source/Frontend | TheFixer |
| DEP-013 | CVE DoS | WebSocket memory exhaustion + uninitialized memory (3 CVEs) | platform/orchestrator | TheFixer |
| DEP-014 | CVE DoS | gRPC server crash via malformed/compressed requests | platform/orchestrator | TheFixer |
| DEP-015 | CVE ReDoS | Path-to-regexp ReDoS via multiple route params | platform/orchestrator | TheFixer |

---

## Specialist Grades

| Specialist | Mode | Grade | P1 | P2 | P3 |
|-----------|------|-------|----|----|-----|
| Quality Oracle | Static | **B** | 0 | 2 | 2 |
| Dependency Auditor | Static | **D** | 5 | 10 | 11 |
| Performance Profiler | N/A (offline) | — | — | — | — |
| Chaos Monkey | N/A (offline) | — | — | — | — |

---

## Immediate Action Plan

```bash
# ── TODAY: Block-deployment patches ──────────────────────────────

# 1. Fix Frontend RCE cluster (DEP-001, 002, 003 — 3 P1s)
cd Source/Frontend
npm update vite@6.4.6+ vitest@5.1.2+ nanoid@3.3.18+
npm test  # confirm zero new failures

# 2. Fix Orchestrator escalated P1s (DEP-004 + DEP-005)
cd platform/orchestrator
npm update @grpc/grpc-js@1.14.5+  # fixes DEP-004 (code injection)
npm update express@4.21.0+          # fixes DEP-005 (IP spoofing) + DEP-009, 011, 015

# 3. Trigger TheGuardians for orchestrator security audit
# (Apply patches above first, then escalate for full review)

# ── THIS SPRINT: High-severity P2s ───────────────────────────────

# Frontend P2s
cd Source/Frontend
npm update react-router-dom@7.18.3+  # DEP-006 (breaking — test nav!)
npm update postcss@8.5.23+           # DEP-008
npm update source-map-js@1.2.2+      # DEP-012
npm update browserslist@4.28.7+      # DEP-007

# Orchestrator P2s
cd platform/orchestrator
npm update ws@8.23.0+               # DEP-013
npm update form-data@4.0.6+         # DEP-009
```

---

## Positives (Quality Oracle)

- ✅ All 13 FR-WF-* requirements traced end-to-end (spec → source → test)  
- ✅ No `console.log` in production source — logger abstraction used throughout  
- ✅ No hardcoded secrets found  
- ✅ No silent/swallowed catch blocks  
- ✅ No skipped/todo tests  
- ✅ No source files over 500 lines  
- ✅ Shared types sourced from Source/Shared/types/workflow.ts — no inline re-definitions  
- ✅ Services (router, assessment, dependency) correctly isolated from framework imports  
- ✅ Traceability enforcer: **PASSED**

---

## Deliverables

| File | Description |
|------|-------------|
| `Teams/TheInspector/findings/audit-2026-12-19-D.html` | Full HTML health report (16 sections) |
| `Teams/TheInspector/findings/bug-backlog-2026-12-19.json` | Machine-readable bug backlog with escalations array |
| `inspector-report.md` | This summary document |

---

**Generated by:** TheInspector Team Leader (claude-sonnet-4-6) · 2026-12-19  
**Specialists:** quality-oracle · dependency-auditor  
**Next audit:** Re-run with services online to capture performance-profiler and chaos-monkey dynamic findings
