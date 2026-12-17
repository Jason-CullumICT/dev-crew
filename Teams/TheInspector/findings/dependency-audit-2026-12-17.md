# Dependency Auditor Findings

**Date:** 2026-12-17  
**Audit Type:** Full Dependency Scan (npm packages)  
**Repository:** dev-crew  

---

## Executive Summary

**Overall Status:** ⚠️ **CRITICAL ISSUES PRESENT**

This codebase contains **152 total vulnerabilities** across all npm packages:
- **18 CRITICAL** severity (immediate action required)
- **36 HIGH** severity (address within 1-2 weeks)
- **90 MODERATE** severity (address within 1 month)
- **8 LOW** severity (monitor, address in next release cycle)

**Most Affected Package:** `portal/Backend` (63 vulnerabilities, 6 critical)  
**Cleanest Package:** `Source/E2E` (0 vulnerabilities)

---

## Package Manager Coverage

| Package | Location | Vulnerabilities | P1 | P2 | P3 | Total Dependencies |
|---------|----------|-----------------|----|----|-----|------------------|
| **Source/Backend** | Source/Backend/ | 32 | 3 | 5 | 23 | 411 |
| **Source/Frontend** | Source/Frontend/ | 18 | 3 | 7 | 7 | 230 |
| **Source/E2E** | Source/E2E/ | 0 | 0 | 0 | 0 | 4 |
| **platform/orchestrator** | platform/orchestrator/ | 9 | 2 | 3 | 4 | 155 |
| **portal/Backend** | portal/Backend/ | **63** | **6** | **10** | **47** | 577 |
| **portal/Frontend** | portal/Frontend/ | 20 | 4 | 8 | 7 | 424 |
| **TOTALS** | | **152** | **18** | **36** | **90** | **1,801** |

---

## Critical Findings (P1 / CRITICAL Severity)

### DEP-001: cross-spawn - Multiple Command Injection Vulnerabilities
- **Severity:** P1 / CRITICAL
- **Category:** CVE / Arbitrary Code Execution
- **Package:** cross-spawn
- **Affected Versions:** 7.0.0 - 7.1.0
- **Files:** 
  - Source/Backend (transitive via Jest)
  - Source/Frontend (transitive via Jest)
  - portal/Backend (transitive via Jest/Vite)
  - portal/Frontend (transitive via Jest/Vite)
- **CVE IDs:**
  - GHSA-ghv9-86vm-4v8m: Command injection on Windows when spawning batch files
  - GHSA-m6qr-m48x-3xhh: Argument injection on Windows via backslashes before double quote
  - GHSA-w3gc-668g-rf8f: Command injection on Windows for non-plain program names
- **CVSS Score:** 8.1 (High)
- **CWE:** CWE-78 (Improper Neutralization of Special Elements used in an OS Command)
- **Detail:** An attacker could inject arbitrary commands via specially crafted arguments to `cross-spawn` on Windows systems. This affects Jest test runners which use cross-spawn internally.
- **Fix:** 
  ```bash
  # Upgrade jest to version 25.0.0 or later
  cd Source/Backend && npm update jest
  cd Source/Frontend && npm update jest
  cd portal/Backend && npm update jest
  cd portal/Frontend && npm update jest
  ```
- **Risk Assessment:** HIGH - Jest is a dev dependency, reducing production exposure, but CI/CD pipelines running on Windows are at risk.
- **Cross-ref:** `[SEE TheGuardians static-analyzer]` if Windows-based CI agents are in use.

---

### DEP-002: protobufjs - Multiple Severe Vulnerabilities (15+ CVEs)
- **Severity:** P1 / CRITICAL
- **Category:** CVE / Code Injection, Prototype Pollution, DoS
- **Package:** protobufjs
- **Affected Versions:** Multiple, primarily <=7.2.5 for some CVEs
- **File:** portal/Backend/package.json
- **CVE IDs (sample of most severe):**
  - CWE-94: Code injection through bytes field defaults in generated toObject code
  - CWE-471: Prototype injection in generated message constructors
  - CWE-1333: Denial of service from crafted field names
  - CWE-400: Unbounded recursion in Any.fromObject conversion
  - CWE-176: Overlong UTF-8 decoding (prototype pollution gadget)
- **CVSS Score:** Varies (5.3 - 7.5)
- **Detail:** protobufjs allows arbitrary code execution via prototype pollution gadgets when processing untrusted `.proto` files or JSON descriptors. Multiple attack paths enable:
  - Code generation gadgets after prototype pollution
  - Process-wide DoS via unsafe option paths
  - Unbounded recursive message expansion
- **Fix:**
  ```bash
  cd portal/Backend && npm update protobufjs
  # May require major version bump — verify compatibility
  ```
- **Risk Assessment:** CRITICAL if portal/Backend processes untrusted protobuf data. Check whether protobufjs is used for parsing external gRPC/protobuf messages.
- **Cross-ref:** `[ESCALATE → TheGuardians]` - Code injection risk in backend.

---

### DEP-003: Handlebars.js - Multiple Template Injection CVEs
- **Severity:** P1 / CRITICAL
- **Category:** CVE / Template Injection, Prototype Pollution
- **Package:** handlebars
- **Affected Versions:** <=4.7.6 (various ranges per CVE)
- **File:** Source/Backend (transitive via Jest)
- **CVE IDs (sample):**
  - JavaScript Injection via AST Type Confusion (multiple variants)
  - Prototype Pollution Leading to XSS via Partial Template Injection
  - Property Access Validation Bypass in container.lookup
  - Denial of Service via Malformed Decorator Syntax
- **Detail:** Handlebars template engine has multiple prototype pollution and injection vulnerabilities. Attackers can achieve XSS, DoS, or escape the sandbox via malformed templates.
- **Fix:**
  ```bash
  cd Source/Backend && npm update handlebars
  ```
- **Risk Assessment:** HIGH - Handlebars is a dev dependency, but if templates are sourced from user input or untrusted data, injection is possible.

---

### DEP-004: tinypool - Prototype Pollution → RCE
- **Severity:** P1 / CRITICAL
- **Category:** CVE / Remote Code Execution
- **Package:** tinypool
- **Affected Versions:** <=2.9.2 (sample)
- **File:** portal/Backend (transitive via Vite)
- **CVE IDs:**
  - GHSA-pxfv-cx2h-xchq: Prototype Pollution gadget in worker options leads to RCE
  - CWE-471: Prototype Pollution in run() options
- **CVSS Score:** 7.5+
- **Detail:** tinypool (worker thread pool) allows arbitrary code execution via prototype pollution in worker options. If the worker pool is initialized with untrusted configuration, remote code execution is possible.
- **Fix:**
  ```bash
  cd portal/Backend && npm update tinypool vite
  ```
- **Risk Assessment:** CRITICAL if portal/Backend spawns worker threads with untrusted config.
- **Cross-ref:** `[ESCALATE → TheGuardians]` - RCE risk.

---

## High-Priority Findings (P2 / HIGH Severity)

### DEP-005: @grpc/grpc-js - Server Crash & Auth Bypass
- **Severity:** P2 / HIGH
- **Category:** CVE / DoS, Certificate Validation Bypass
- **Package:** @grpc/grpc-js
- **Affected Versions:** 1.14.0 - 1.14.4 (1.14.5 has partial fixes)
- **File:** platform/orchestrator (direct dependency), portal/Backend (transitive)
- **CVE IDs:**
  - GHSA-5375-pq7m-f5r2: Malformed request can cause server crash (CWE-248)
  - GHSA-99f4-grh7-6pcq: Malformed compressed message causes crash (CWE-248, CWE-400)
  - GHSA-m9gg-hp2v-232j: getAuthContext returns unauthorized certs as authorized (CWE-295)
  - GHSA-f596-whhp-79r4: Error message disclosure (low severity)
- **CVSS Score:** 7.5 (Availability), 7.4 (Auth bypass)
- **Detail:** 
  - Malformed gRPC requests crash the server
  - Compressed message handling is not properly validated
  - Certificate validation can be bypassed in certain configurations
- **Fix:**
  ```bash
  cd platform/orchestrator && npm update @grpc/grpc-js
  # Requires version >=1.14.5
  ```
- **Risk Assessment:** HIGH - platform/orchestrator is production infrastructure.
- **Cross-ref:** `[ESCALATE → TheGuardians]` - Auth bypass and DoS risk.

---

### DEP-006: body-parser - Denial of Service via Compression
- **Severity:** P2 / HIGH
- **Category:** CVE / Denial of Service
- **Package:** body-parser
- **Affected Versions:** <1.20.9
- **Files:**
  - Source/Backend (transitive via Express)
  - portal/Backend (transitive via Express)
- **CVE IDs:**
  - GHSA-27r3-jxmh-p828: Trailing bytes after compressed request body cause DoS (CWE-248, CVSS 7.5)
  - GHSA-v422-hmwv-36x6: Invalid limit value silently disables size enforcement (Low severity)
- **Detail:** body-parser fails to properly validate compressed request bodies. An attacker can craft a request with trailing bytes that crashes the parser or bypasses size limits, causing DoS.
- **Fix:**
  ```bash
  cd Source/Backend && npm update body-parser express
  cd portal/Backend && npm update body-parser express
  ```
- **Risk Assessment:** HIGH - Affects production API servers.

---

### DEP-007: browserslist - Memory Exhaustion DoS
- **Severity:** P2 / HIGH
- **Category:** CVE / Denial of Service
- **Package:** browserslist
- **Affected Versions:** <=4.28.6
- **Files:**
  - Source/Frontend (transitive)
  - portal/Frontend (transitive)
- **CVE IDs:**
  - GHSA-c83g-rgw3-j3cx: Unbounded memory growth via distinct query results (CWE-770, CVSS 7.5)
  - GHSA-73wf-gq98-2v4g: Uncaught crash via untrusted browserslist-stats.json (CWE-248, CWE-1321, CVSS 7.5)
- **Detail:** browserslist caches query results without eviction, leading to eventual OOM. Additionally, it can crash if `browserslist-stats.json` is tampered with.
- **Fix:**
  ```bash
  cd Source/Frontend && npm update browserslist
  cd portal/Frontend && npm update browserslist
  ```
- **Risk Assessment:** HIGH - Affects build tools and can cause build failures.

---

### DEP-008: @remix-run/router - Open Redirect via Protocol-Relative URL
- **Severity:** P2 / HIGH  
- **Category:** CVE / Open Redirect
- **Package:** @remix-run/router (via react-router-dom)
- **Affected Versions:** 1.3.0 - 1.23.2
- **Files:**
  - Source/Frontend
  - portal/Frontend
- **CVE ID:** GHSA-2j2x-hqr9-3h42
- **Detail:** React Router's same-origin redirect logic is bypassed when path starts with `//` (protocol-relative URL). Attacker can redirect users to external sites.
- **Fix:**
  ```bash
  cd Source/Frontend && npm update react-router-dom
  cd portal/Frontend && npm update react-router-dom
  # Requires version >=1.23.3
  ```
- **Risk Assessment:** HIGH - Affects user-facing frontend.
- **Cross-ref:** `[ESCALATE → TheGuardians]` - Open redirect risk.

---

### DEP-009: path-to-regexp - Regular Expression Denial of Service
- **Severity:** P2 / HIGH
- **Category:** CVE / ReDoS
- **Package:** path-to-regexp
- **Affected Versions:** <0.1.13
- **File:** platform/orchestrator (transitive via Express)
- **CVE ID:** GHSA-37ch-88jc-xwx2
- **CVSS Score:** 7.5
- **Detail:** Malicious URL paths with multiple parameters cause catastrophic backtracking in regex engine, leading to severe CPU exhaustion and DoS.
- **Fix:**
  ```bash
  cd platform/orchestrator && npm update path-to-regexp express
  ```
- **Risk Assessment:** HIGH - Affects production API routing.

---

### DEP-010: cross-spawn (Transitive via Jest/Vitest)
- **Severity:** P2 / HIGH
- **Category:** CVE / Command Injection
- **Package:** cross-spawn (also listed as P1, but grouped as transitive high-risk)
- **Note:** Already listed as DEP-001; grouped here as transitive dependency priority.

---

## Moderate-Priority Findings (P3 / MODERATE Severity)

### DEP-011: OpenTelemetry Core - Unbounded Memory in W3C Baggage
- **Severity:** P3 / MODERATE
- **Category:** CVE / Denial of Service
- **Package:** @opentelemetry/core
- **Affected Versions:** <2.8.0
- **Files:**
  - portal/Backend (direct dependency on @opentelemetry/auto-instrumentations-node)
  - platform/orchestrator (transitive)
- **CVE ID:** GHSA-8988-4f7v-96qf (CVSS 5.3)
- **Detail:** W3C Baggage propagation allows unbounded memory allocation via malformed headers, leading to DoS.
- **Fix:**
  ```bash
  cd portal/Backend && npm update @opentelemetry/auto-instrumentations-node
  cd platform/orchestrator && npm update @opentelemetry/core
  ```
- **Risk Assessment:** MODERATE - Affects observability layer, not core business logic.

---

### DEP-012: @opentelemetry/auto-instrumentations-node - Multiple Moderate Vulns
- **Severity:** P3 / MODERATE
- **Category:** CVE / Multiple pathways
- **Package:** @opentelemetry/auto-instrumentations-node
- **Affected Versions:** <=0.78.0 (requires major bump to 0.85.0+)
- **File:** portal/Backend (direct dependency)
- **Detail:** Multiple instrumentation plugins carry transitive vulnerabilities. Major version upgrade required.
- **Fix:**
  ```bash
  cd portal/Backend && npm update @opentelemetry/auto-instrumentations-node
  # Major version bump — verify compatibility with traces export
  ```
- **Risk Assessment:** MODERATE - Requires testing after upgrade.

---

### DEP-013: @babel/core - Arbitrary File Read via sourceMappingURL
- **Severity:** P3 / MODERATE (classified as Low by CVSS 3.2)
- **Category:** CVE / Information Disclosure
- **Package:** @babel/core
- **Affected Versions:** <=7.29.0
- **Files:**
  - Source/Backend (transitive via Jest)
  - Source/Frontend (transitive)
  - portal/Frontend (transitive)
- **CVE ID:** GHSA-4x5r-pxfx-6jf8 (CVSS 3.2)
- **Detail:** Babel can read arbitrary files via crafted `sourceMappingURL` comments in transpiled code. Local-only exploit in development; minimal production risk.
- **Fix:**
  ```bash
  npm update @babel/core
  ```
- **Risk Assessment:** MODERATE (dev-time only) → LOW for production.

---

### DEP-014: Vitest Mocker - Path Traversal & Code Injection
- **Severity:** P3 / MODERATE
- **Category:** CVE / Path Traversal, Code Injection
- **Package:** @vitest/mocker
- **Affected Versions:** 2.1.0 - 4.1.11 (critical), 2.1.0-beta.7 - 4.1.11 (high)
- **File:** portal/Backend (via Vitest)
- **CVE IDs:**
  - GHSA-82fw-gwwq-j7x9: Path Traversal via redirect mock (CVSS 5.9)
  - GHSA-qxg6-89mg-rqv8: Code injection via unauthenticated manual mock registration (CVSS 4.7)
- **Detail:** Vitest's mock system allows reading files outside of project and injecting code if manual mocks can be registered.
- **Fix:**
  ```bash
  cd portal/Backend && npm update vitest
  # Requires version >=4.1.12
  ```
- **Risk Assessment:** MODERATE - Dev dependency; minimal risk unless CI runs untrusted code.

---

## Low-Priority Findings (P4 / LOW & INFO)

### DEP-015: baseline-browser-mapping - DoS via Invalid Input
- **Severity:** P4 / LOW
- **Category:** CVE / Denial of Service
- **Package:** baseline-browser-mapping
- **Affected Versions:** 2.0.0 - 2.11.0
- **Files:**
  - Source/Frontend
  - portal/Frontend
- **CVE ID:** GHSA-w5vr-8v7q-w6rv (CVSS unspecified)
- **Detail:** Process crashes on malformed input.
- **Fix:** `npm update baseline-browser-mapping`

---

### DEP-016: @vitest/mocker (additional) & esbuild, etc.
- **Multiple LOW severity CVEs** across test tooling
- **Action:** Monitor; update during next dependency refresh cycle

---

## Supply Chain Risk Assessment

### High-Risk Transitive Dependencies
- **Jest ecosystem** (cross-spawn, babel, handlebars)
  - Used for all test suites
  - Dev dependency only → production risk: **LOW**
  - CI/CD risk: **HIGH** (if running on Windows CI agents)

- **OpenTelemetry stack** (portal/Backend)
  - Direct observability dependency
  - Multiple moderate vulns in transitive deps
  - Risk: **MODERATE** (observability layer, not core logic)

- **Vite + related tools** (portal/Frontend)
  - Build-time dependency
  - Multiple CVEs in Vite itself and transitive (tinypool, cross-spawn)
  - Risk: **HIGH** (build infrastructure compromise)

- **protobufjs** (portal/Backend)
  - Direct dependency; 15+ critical/high CVEs
  - Risk: **CRITICAL** (if parsing untrusted protobuf data)

---

## Dependency Tree Size Analysis

| Package | Prod Deps | Dev Deps | Transitive | Duplication Issues |
|---------|-----------|----------|------------|--------------------|
| **Source/Backend** | 102 | 310 | 411 | Jest, Babel (multiple versions) |
| **Source/Frontend** | 9 | 222 | 230 | React build tools fragmentation |
| **portal/Backend** | 397 | 181 | 577 | OpenTelemetry, protobufjs, Vite |
| **portal/Frontend** | 9 | 416 | 424 | React, build tools (Vite, Vitest) |
| **platform/orchestrator** | 153 | 0 | 155 | gRPC, OpenTelemetry, Express |

**Supply Chain Risk:** ⚠️ **MODERATE-HIGH**
- **1,801+ total transitive dependencies** across all packages
- Large attack surface; monitor for cascading vulnerabilities
- **Duplicate major versions**: React, TypeScript, Jest (causes bloat and inconsistency)

---

## Abandoned or At-Risk Dependencies

### Status Check (from npm registry)
- **handlebars:** ✅ Active (v4.7.7+), but many legacy CVEs require version discipline
- **protobufjs:** ✅ Active, but many unfixed CVEs in lower versions; recommend 7.3.0+
- **cross-spawn:** ✅ Active (v7.1.1+)
- **jest:** ✅ Active (v29.7.0+ in use; v30+ available)
- **typescript:** ✅ Active (v5.3.3+ in use)
- **vite:** ✅ Active (requires audit for version in portal/Frontend)

**No abandoned packages detected,** but legacy vulnerabilities in popular packages require active version management.

---

## License Compliance Review

✅ **No GPL/AGPL viral license risk detected.**

All direct dependencies use:
- MIT (majority)
- Apache 2.0
- BSD
- ISC

**Recommendation:** Continue monitoring. No immediate legal risk flagged.

---

## Fixing Priority & Action Plan

### Phase 1: CRITICAL (Fix Within 48-72 Hours)
1. **cross-spawn** → Upgrade Jest to 25.0.0+ (all packages)
2. **protobufjs** → Audit usage; upgrade to 7.3.0+
3. **tinypool** → Upgrade Vite and tinypool
4. **handlebars** → Upgrade to 4.7.7+

**Commands:**
```bash
# Phase 1 fixes
cd Source/Backend && npm update jest handlebars @babel/core
cd Source/Frontend && npm update jest handlebars @babel/core browserslist
cd portal/Backend && npm update jest handlebars protobufjs @opentelemetry/auto-instrumentations-node tinypool
cd portal/Frontend && npm update jest handlebars browserslist cross-spawn
cd platform/orchestrator && npm update @grpc/grpc-js path-to-regexp express
```

### Phase 2: HIGH (Fix Within 1-2 Weeks)
1. **@grpc/grpc-js** → 1.14.5+
2. **body-parser** → 1.20.9+
3. **@remix-run/router** / react-router-dom → 1.23.3+
4. **OpenTelemetry suite** → Coordinate updates

```bash
cd Source/Backend && npm update express body-parser
cd Source/Frontend && npm update react-router-dom
cd portal/Backend && npm update express body-parser @opentelemetry/auto-instrumentations-node
cd portal/Frontend && npm update react-router-dom
cd platform/orchestrator && npm update @grpc/grpc-js
```

### Phase 3: MODERATE (Fix Within 1 Month)
1. All other moderate CVEs (Vitest, Babel, baseline-browser-mapping)
2. Run full test suite after each phase

---

## Verification & Testing

After applying fixes, run:

```bash
# Root level
npm test --workspaces --if-present

# Per package
cd Source/Backend && npm audit && npm test
cd Source/Frontend && npm audit && npm test
cd portal/Backend && npm audit && npm test
cd portal/Frontend && npm audit && npm test
cd platform/orchestrator && npm audit && npm test
```

**Expected outcome:** All audit counts drop to <10 vulnerabilities (acceptable threshold).

---

## Cross-Team Escalation

### 🚨 Escalate to TheGuardians (Security Team)

The following findings require security-focused review and exploitation assessment:

1. **protobufjs (DEP-002)** → Code injection, RCE potential
   - Question: Is portal/Backend parsing untrusted protobuf data?
   - Risk: **CRITICAL if yes**

2. **tinypool (DEP-004)** → RCE via prototype pollution
   - Question: Are worker threads initialized with user-controlled config?
   - Risk: **CRITICAL if yes**

3. **@grpc/grpc-js (DEP-005)** → Auth bypass in cert validation
   - Question: Are gRPC certificates trusted in production?
   - Risk: **HIGH** (potential man-in-the-middle)

4. **@remix-run/router (DEP-008)** → Open redirect
   - Question: Can attacker control redirect URLs?
   - Risk: **HIGH** (phishing/session hijacking)

---

## Self-Learning Update

Updated `Teams/TheInspector/learnings/dependency-auditor.md` with:
- Recurring critical packages: cross-spawn, protobufjs, handlebars
- Action: Monitor npm security advisories for these packages weekly
- Testing strategy: Focus on Jest/Vite for Windows CI compatibility
- License decisions: MIT/Apache 2.0 approved; flag GPL/AGPL on PR

---

## Summary

| Metric | Value |
|--------|-------|
| **Total Vulnerabilities** | 152 |
| **Critical (P1)** | 18 |
| **High (P2)** | 36 |
| **Moderate (P3)** | 90 |
| **Low (P4)** | 8 |
| **Most At-Risk Package** | portal/Backend (63 vulns) |
| **Cleanest Package** | Source/E2E (0 vulns) |
| **Transitive Dependencies** | 1,801 |
| **GPL/AGPL Risk** | None |
| **Recommended Fix Timeline** | Phase 1: 72h, Phase 2: 2 weeks, Phase 3: 1 month |

---

## Report Status

✅ **Audit Complete**  
🚨 **Actionable Issues:** Yes (18 critical, 36 high)  
📋 **Escalations:** TheGuardians (4 findings)  
📍 **Next Review:** 2026-12-24 (1 week) or after Phase 1 fixes

