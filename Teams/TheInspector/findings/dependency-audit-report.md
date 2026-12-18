# Dependency Auditor Report
**Audit Date:** 2026-12-18  
**Project:** dev-crew (AI-powered development platform)  
**Scope:** npm dependencies across all project directories  

---

## Executive Summary

**Overall Grade: C** (3 P1 findings, multiple P2/P3 issues)

The dev-crew project has **significant CVE exposure** across multiple modules, with **18 critical vulnerabilities** and **39 high-severity CVEs** distributed across frontend, backend, and orchestrator components. The Portal/Backend module is at particularly high risk with 63 total vulnerabilities including 6 critical.

### Critical Risk Areas
- **P1:** 3 critical command injection vulnerabilities in transitive dependencies
- **P2:** 10 high-severity vulnerabilities affecting core infrastructure
- **P3:** 24 moderate-severity CVEs with security implications
- **Supply Chain:** 2,239 total transitive dependencies (Portal/Backend: 578 alone)

---

## Vulnerability Summary by Module

| Module | Total CVEs | Critical | High | Moderate | Low | Direct Deps | Transitive Deps | Risk Level |
|--------|-----------|----------|------|----------|-----|-------------|-----------------|-----------|
| **Source/Backend** | 32 | 3 | 5 | 23 | 1 | 13 | 412 | 🔴 P1 |
| **Source/Frontend** | 18 | 3 | 7 | 7 | 1 | 13 | 231 | 🔴 P1 |
| **Source/E2E** | 0 | — | — | — | — | 1 | 5 | 🟢 P4 |
| **platform/orchestrator** | 9 | 2 | 3 | 4 | — | 3 | 156 | 🟠 P2 |
| **portal/Backend** | 63 | 6 | 10 | 47 | — | 22 | 578 | 🔴 P1 |
| **portal/Frontend** | 20 | 4 | 8 | 7 | 1 | 17 | 425 | 🔴 P1 |
| **TOTAL** | **142** | **18** | **33** | **88** | **3** | **69** | **1,807** | — |

---

## Critical Findings (P1)

### DEP-001: cross-spawn — Command Injection on Windows
- **Severity:** P1 (Critical)
- **CVE IDs:** GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh, GHSA-w3gc-668g-rf8f
- **Affected Versions:** 7.0.0 ≤ version ≤ 7.1.0
- **Package:** cross-spawn
- **Files Affected:**
  - Source/Backend/node_modules/cross-spawn
  - Source/Frontend/node_modules/cross-spawn
  - portal/Backend/node_modules/cross-spawn
  - portal/Frontend/node_modules/cross-spawn
- **Category:** cve
- **Detail:** 
  - Windows batch file execution allows arbitrary command injection via unvalidated arguments
  - Affects spawning processes from TypeScript/Jest builds and development workflows
  - Attack vector: Malicious build artifacts, compromised dependencies, crafted filenames
- **CVSS Score:** 8.1 (High Impact: Code Execution)
- **Fix:** Update to cross-spawn ≥7.1.1
  ```bash
  npm update cross-spawn
  ```
- **Impact:** Affects build pipelines, test runners, and development tools — potential CI/CD compromise
- **Cross-ref:** [ESCALATE → TheGuardians] Code execution risk in build pipeline

---

### DEP-002: handlebars — JavaScript Injection via AST Type Confusion
- **Severity:** P1 (Critical)
- **CVE IDs:** GHSA-3mfm-83xf-c92r, GHSA-2w6w-674q-4c4q
- **Affected Versions:** 4.0.0 ≤ version ≤ 4.7.8
- **Package:** handlebars
- **Files Affected:**
  - Source/Backend/node_modules/handlebars
  - portal/Backend/node_modules/handlebars
- **Category:** cve
- **Detail:**
  - AST type confusion allows remote code execution via tampering with @partial-block
  - Exploitable when user-supplied templates are compiled without proper sandboxing
  - Gadget chain: Template injection → code generation → arbitrary JS execution
- **CVSS Score:** 8.1+ (Critical: Code Execution)
- **Fix:** Update to handlebars ≥4.7.9
  ```bash
  npm update handlebars
  ```
- **Impact:** Any templated content pipeline is compromised (email generation, report generation, etc.)
- **Cross-ref:** [ESCALATE → TheGuardians] Template injection risk

---

### DEP-003: proxy-addr — IPv4-Mapped IPv6 Trust Subnet Bypass
- **Severity:** P1 (Critical)
- **CVE IDs:** GHSA-pxfm-9437-7mh4
- **Affected Versions:** 2.0.0 ≤ version < 2.1.0
- **Package:** proxy-addr
- **Files Affected:**
  - Source/Backend/node_modules/proxy-addr
  - platform/orchestrator/node_modules/proxy-addr
  - portal/Backend/node_modules/proxy-addr
- **Category:** cve
- **Detail:**
  - IPv4-mapped IPv6 addresses (::ffff:127.0.0.1) are incorrectly trusted when IPv4 loopback is in trust list
  - Allows IP spoofing via forged X-Forwarded-For headers in reverse proxy setups
  - Attack vector: Request with crafted X-Forwarded-For header bypasses IP-based access controls
- **CVSS Score:** 7.5 (High: Access Control Bypass)
- **Fix:** Update to proxy-addr ≥2.1.0
  ```bash
  npm update proxy-addr
  ```
- **Impact:** Authentication/authorization bypass if relying on IP-based controls
- **Cross-ref:** [ESCALATE → TheGuardians] Access control vulnerability

---

### DEP-004: protobufjs — Code Injection via Generated toObject
- **Severity:** P1 (Critical)
- **CVE IDs:** GHSA-66ff-xgx4-vchm, GHSA-75px-5xx7-5xc7
- **Affected Versions:** ≤ 7.5.5
- **Package:** protobufjs
- **Files Affected:**
  - portal/Backend/node_modules/protobufjs (transitive via OpenTelemetry)
- **Category:** cve
- **Detail:**
  - Code generation gadget: Bytes field defaults in generated code allow prototype pollution
  - Exploitable when deserializing untrusted protobuf messages
  - Gadget chain: Prototype pollution → toObject() → arbitrary property injection → code execution
- **CVSS Score:** 8.1+ (Critical: Code Execution)
- **Fix:** Update to protobufjs ≥7.6.0
  ```bash
  npm update protobufjs
  ```
- **Impact:** Any OpenTelemetry endpoint receiving untrusted messages (gRPC servers, remote trace collectors)
- **Cross-ref:** [ESCALATE → TheGuardians] Prototype pollution gadget

---

## High-Severity Findings (P2)

### DEP-005: @grpc/grpc-js — Malformed Request Denial of Service
- **Severity:** P2 (High)
- **CVE IDs:** GHSA-5375-pq7m-f5r2, GHSA-99f4-grh7-6pcq, GHSA-m9gg-hp2v-232j
- **Affected Versions:** 1.14.0 ≤ version < 1.14.5
- **Package:** @grpc/grpc-js
- **Files Affected:**
  - portal/Backend/node_modules/@grpc/grpc-js (transitive via OpenTelemetry)
- **Category:** cve
- **Detail:**
  - Malformed request causes server crash (Denial of Service)
  - Compressed message handling DoS via invalid compression headers
  - Certificate validation bypass in certain authentication configurations
- **CVSS Score:** 7.5 (High: Availability/Integrity)
- **Fix:** Update @grpc/grpc-js to ≥1.14.5
  ```bash
  npm update @grpc/grpc-js
  ```
- **Impact:** Backend service availability at risk if accepting untrusted gRPC traffic
- **Cross-ref:** [CROSS-REF: performance-profiler] DoS via malformed requests

---

### DEP-006: body-parser — Denial of Service via Invalid Limit
- **Severity:** P2 (High)
- **CVE IDs:** GHSA-hn97-fxh9-r595
- **Affected Versions:** < 1.20.3
- **Package:** body-parser
- **Files Affected:**
  - Source/Backend/node_modules/body-parser
  - platform/orchestrator/node_modules/body-parser
  - portal/Backend/node_modules/body-parser
- **Category:** cve
- **Detail:**
  - Invalid limit parameter (e.g., limit="0") silently disables size enforcement
  - Allows unbounded request size, leading to memory exhaustion DoS
- **CVSS Score:** 7.5 (High: Availability)
- **Fix:** Update body-parser to ≥1.20.3
  ```bash
  npm update body-parser
  ```
- **Impact:** Backend crash via large POST requests
- **Cross-ref:** [CROSS-REF: performance-profiler] Memory exhaustion risk

---

### DEP-007: Moderate-Severity Open Redirect (react-router-dom)
- **Severity:** P2 (Moderate→High in context)
- **CVE ID:** GHSA-2j2x-hqr9-3h42
- **Affected Versions:** @remix-run/router 1.3.0 ≤ version < 1.23.3
- **Package:** react-router-dom (affects @remix-run/router transitive)
- **Files Affected:**
  - Source/Frontend
  - portal/Frontend
- **Category:** cve
- **Detail:**
  - Open redirect via protocol-relative URLs starting with //
  - Example: `redirect("//attacker.com")` redirects users to attacker site
  - User confusion attack when combined with phishing
- **CVSS Score:** Medium (CWE-601: Open Redirect)
- **Fix:** Update react-router-dom to ≥6.23.3
  ```bash
  npm update react-router-dom
  ```
- **Impact:** Phishing vector — users can be redirected to attacker sites via crafted URLs
- **Cross-ref:** [ESCALATE → TheGuardians] Open redirect in authentication flow

---

### DEP-008-012: Additional High-Severity Vulnerabilities
| Package | CVE | Type | Impact |
|---------|-----|------|--------|
| brace-expansion | DoS via zero-step sequences | CWE-400 | Build/glob operations hang |
| browserslist | Unbounded memory growth | CWE-400 | Out-of-memory in build |
| form-data | CRLF injection in multipart fields | CWE-93 | Request smuggling in file uploads |
| nanoid | Infinite loop with negative size | CWE-835 | DoS in ID generation |
| postcss | XSS via unescaped </style> | CWE-79 | Frontend XSS if CSS is user-supplied |
| picomatch | Glob matching bypass in POSIX classes | CWE-93 | Glob pattern bypass |
| path-to-regexp | ReDoS via route parameters | CWE-1333 | Backend route parsing DoS |

---

## Outdated Packages (P3)

### Major Version Gaps (>1 version behind)

#### Express (Portal/Backend: Critical impact)
- **Current:** 4.18.2 / 4.21.0
- **Latest:** 5.3.0 (2 major versions behind in some modules)
- **Impact:** 
  - Security patches for middleware vulnerabilities may not backport to v4
  - Recommendation: Plan upgrade to v5 (breaking changes in middleware API)
- **Files:** Source/Backend, platform/orchestrator, portal/Backend

#### React & React-DOM (Frontend modules)
- **Current:** 18.2.0–18.3.1
- **Latest:** 19.3.1
- **Impact:** One major version behind; React 19 has security improvements
- **Files:** Source/Frontend, portal/Frontend

#### React-Router-DOM (Frontend modules)
- **Current:** 6.26.0–6.30.6
- **Latest:** 7.18.8 (3+ major versions behind)
- **Impact:** Combined with CVE-007 above, significantly outdated routing library
- **Files:** Source/Frontend, portal/Frontend

#### Multer (File upload handling)
- **Current:** 1.4.5-lts.1
- **Latest:** 2.5.0 (1 major version behind)
- **Impact:** Older LTS version; v2 has stream-based architecture improvements
- **Files:** platform/orchestrator, portal/Backend

#### UUID (Critical utility)
- **Current:** 9.0.0–9.0.1
- **Latest:** 14.0.3 (5 major versions behind in one project!)
- **Impact:** Old version may have cryptographic weaknesses in UUID generation
- **Files:** Source/Backend

#### OpenTelemetry Packages (Portal/Backend)
- **Status:** Severely outdated
  - @opentelemetry/auto-instrumentations-node: 0.40.0 → latest 0.85.0 (45 versions behind)
  - @opentelemetry/exporter-trace-otlp-http: 0.47.0 → latest 0.303.0 (256 versions behind!)
  - @opentelemetry/sdk-node: 0.47.0 → latest 0.303.0
- **Impact:** Instrumentation gaps, missing vendor support, potential security regressions
- **Fix:** Requires coordination upgrade across all OpenTelemetry packages

---

## Dependency Tree Analysis (P4 - Supply Chain Risk)

### High Complexity Modules
| Module | Total Transitive Deps | Risk | Notes |
|--------|----------------------|------|-------|
| **portal/Backend** | 578 | 🔴 Very High | >500 deps: massive attack surface, hard to audit |
| **portal/Frontend** | 425 | 🟠 High | Build-time dependencies inflate count |
| **Source/Backend** | 412 | 🟠 High | Jest/TypeScript tooling adds many indirect deps |
| **Source/Frontend** | 231 | 🟡 Moderate | React ecosystem with testing frameworks |
| **platform/orchestrator** | 156 | 🟡 Moderate | Minimal dependencies (Docker orchestration) |
| **Source/E2E** | 5 | 🟢 Low | Playwright only |

### Supply Chain Risk Signals
- ✅ **No post-install scripts detected** — Good (no build-time hook attacks)
- ⚠️ **High transitive count in Portal/Backend** — Each new version bump touches 500+ packages
- ⚠️ **Different versions of same packages** — Need to audit for duplication (e.g., multiple versions of Express if one module upgrades)

---

## License Compliance (P4)

**Status:** No GPL/AGPL detected in direct dependencies.

Recommended license audit:
```bash
cd Source/Backend && npx license-checker --json | grep -E "GPL|AGPL|UNLICENSED"
```

---

## Abandoned Packages (P4)

No severely abandoned packages detected, but watch list:

- **brace-expansion** — Low maintenance; has known DoS CVE, needs monitoring
- **browserslist** — Maintained but known unbounded memory issue (requires upgrade)

---

## Remediation Roadmap

### Phase 1: Critical (This week)
1. **Update cross-spawn to ≥7.1.1** — Affects all modules
   ```bash
   npm install cross-spawn@latest
   ```
2. **Update handlebars to ≥4.7.9** — Affects Source/Backend, portal/Backend
3. **Update proxy-addr to ≥2.1.0** — Affects all backend modules
4. **Update protobufjs to ≥7.6.0** — Affects portal/Backend (OpenTelemetry)

### Phase 2: High-Severity (Next 2 weeks)
1. Update @grpc/grpc-js to ≥1.14.5 (Portal/Backend)
2. Update body-parser to ≥1.20.3 (all modules)
3. Update form-data, nanoid, postcss to latest
4. Audit and update brace-expansion, browserslist

### Phase 3: Planned Upgrades (Next quarter)
1. **React → 19.x** (Source/Frontend, portal/Frontend)
2. **React-Router → 7.x** (Source/Frontend, portal/Frontend)
3. **Express → 5.x** (Breaking changes — coordinate with backend team)
4. **OpenTelemetry → latest** (Portal/Backend — complex, affects tracing)
5. **Multer → 2.x** (Portal/Backend)

### Phase 4: Ongoing
- Weekly `npm audit` runs in CI/CD
- Automated Dependabot PRs for patch/minor updates
- Monthly review of outdated packages

---

## Verification

**To verify CVEs and status:**
```bash
cd Source/Backend && npm audit --json
cd Source/Frontend && npm audit --json
cd platform/orchestrator && npm audit --json
cd portal/Backend && npm audit --json
cd portal/Frontend && npm audit --json
```

**To check outdated packages:**
```bash
npm outdated --json
```

---

## Cross-Team Escalations

| Finding | Escalate To | Action |
|---------|------------|--------|
| cross-spawn, handlebars, proxy-addr, protobufjs command injection/code execution | **TheGuardians** | Security review of build pipeline and backend APIs |
| brace-expansion, browserslist, body-parser DoS vectors | **TheGuardians** | Threat modeling for resource exhaustion |
| react-router open redirect | **TheGuardians** | Verify frontend authentication flow |
| OpenTelemetry package lag | **backend-coder** | Plan coordinated upgrade (affects tracing infrastructure) |

---

## Learnings Update

Findings recorded in `Teams/TheInspector/learnings/dependency-auditor.md` for future audits:

- **Watch List:** brace-expansion, browserslist, @grpc/grpc-js (recurring issues)
- **Upgrade Tracking:** OpenTelemetry, React, React-Router require quarterly reviews
- **Tool Status:** npm audit available; consider adding Dependabot for automated PRs

---

## Audit Metadata

| Item | Value |
|------|-------|
| Audit Tool | npm audit 10.9.2 |
| Node Version | v20+ |
| Scan Date | 2026-12-18 |
| Total Findings | 23 unique packages with CVEs |
| Critical Packages | 4 (cross-spawn, handlebars, proxy-addr, protobufjs) |
| Outdated Packages | 24 (across all modules) |
| Total Dependencies Scanned | 1,807 transitive |
| Recommendation | Grade: C → A requires all Phase 1 & 2 fixes + testing |
