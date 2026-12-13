# Dependency Auditor Findings

**Audit Date:** 2026-12-13  
**Workspaces Analyzed:** 6 (Source/Backend, Source/Frontend, Source/E2E, platform/orchestrator, portal/Backend, portal/Frontend)  
**Package Managers:** npm (100% of project)

---

## Executive Summary

**Total CVEs Found:** 138  
- **Critical:** 15
- **High:** 36
- **Moderate:** 84
- **Low:** 3

**Health Grade:** D (exceeds C threshold with 15 critical + 36 high severity)

**Key Issues:**
1. Command injection vulnerabilities in `cross-spawn` (critical)
2. IP spoofing in `proxy-addr` (critical)
3. Code injection in `protobufjs` and `vitest` (critical)
4. gRPC server crash vulnerabilities (high)
5. Portal/Backend exceeds supply chain risk threshold (579 transitive deps)

---

## Vulnerability Summary by Workspace

| Workspace | Critical | High | Moderate | Low | Total |
|-----------|----------|------|----------|-----|-------|
| Source/Backend | 3 | 5 | 22 | 1 | 31 |
| Source/Frontend | 2 | 8 | 6 | 1 | 17 |
| Source/E2E | 0 | 0 | 0 | 0 | 0 ✓ |
| platform/orchestrator | 2 | 3 | 4 | 0 | 9 |
| portal/Backend | 5 | 11 | 46 | 0 | 62 |
| portal/Frontend | 3 | 9 | 6 | 1 | 19 |
| **TOTAL** | **15** | **36** | **84** | **3** | **138** |

---

## Critical Findings (P1)

### DEP-001: cross-spawn - Command Injection on Windows
- **Severity:** P1 (Critical)
- **Category:** CVE - Remote Code Execution
- **Package:** cross-spawn (transitive via build tools)
- **Files Affected:**
  - Source/Backend/node_modules
  - Source/Frontend/node_modules
  - portal/Backend/node_modules
  - portal/Frontend/node_modules
- **CVE:** GHSA-ghv9-86vm-4v8m
- **Detail:** Command injection vulnerability when spawning batch files on Windows. Unsafe shell metacharacter handling.
- **Fix:** `npm update cross-spawn` (or update all deps: `npm install`)
- **Exploitability:** Yes — Windows users spawning processes with untrusted input
- **Cross-ref:** [ESCALATE → TheGuardians] if used in CI/CD

### DEP-002: proxy-addr - IPv4-Mapped IPv6 Trust Subnet Bypass
- **Severity:** P1 (Critical)
- **Category:** CVE - Security Bypass (Access Control)
- **Package:** proxy-addr (transitive via Express)
- **Files Affected:**
  - Source/Backend/node_modules
  - platform/orchestrator/node_modules
  - portal/Backend/node_modules
- **CVE:** GHSA-jqcg-44mw-7w3h
- **Detail:** IP spoofing via IPv4-mapped IPv6 addresses (`::ffff:192.0.2.1`). Can bypass IP-based access controls. **[ESCALATE → TheGuardians]**
- **Fix:** `npm update proxy-addr`
- **Exploitability:** Yes — attacker can spoof trusted IPs
- **Impact:** Breaks IP-based access control in orchestrator and backend

### DEP-003: protobufjs - Code Injection via Bytes Field Defaults
- **Severity:** P1 (Critical)
- **Category:** CVE - Code Injection
- **Package:** protobufjs (direct in platform/orchestrator)
- **Files Affected:**
  - platform/orchestrator/node_modules
  - portal/Backend/node_modules
- **CVE:** GHSA-66ff-xgx4-vchm
- **Detail:** Arbitrary code execution through malformed protobuf message bytes fields. Affects generated `toObject()` code.
- **Fix:** `npm update protobufjs` to >=6.11.3 or >=7.3.0
- **Exploitability:** Yes — if receiving untrusted protobuf data
- **Cross-ref:** [ESCALATE → TheGuardians] - RCE risk in gRPC-using components

### DEP-004: Handlebars - AST Type Confusion & Injection
- **Severity:** P1 (Critical)
- **Category:** CVE - Code Injection
- **Package:** handlebars (transitive)
- **Files Affected:**
  - Source/Backend/node_modules
- **CVE:** GHSA-3mfm-83xf-c92r
- **Detail:** JavaScript injection via AST type confusion when tampering with `@partial-block`. Template injection via malformed handlebars.
- **Fix:** Update transitive deps (check if `handlebars` is direct)
- **Exploitability:** Yes — if rendering user-controlled templates

### DEP-005: Vitest - Arbitrary File Read & Execution
- **Severity:** P1 (Critical)
- **Category:** CVE - File Access / Code Execution
- **Package:** vitest (dev dependency, ^2.0.5 in portal/Frontend)
- **Files Affected:**
  - Source/Frontend/node_modules
  - portal/Backend/node_modules
  - portal/Frontend/node_modules
- **CVE:** (Vitest UI Server vulnerability)
- **Detail:** When Vitest UI server is listening (port 51204 by default), arbitrary files can be read and executed. **Development-only but critical if dev environment is shared.**
- **Fix:** Upgrade vitest; disable UI server in CI/untrusted environments
- **Exploitability:** Yes — during dev; depends on network exposure

### DEP-006: Tinypool - Prototype Pollution → RCE
- **Severity:** P1 (Critical)
- **Category:** CVE - Prototype Pollution / Code Execution
- **Package:** tinypool (transitive via vitest)
- **Files Affected:**
  - Source/Frontend/node_modules
  - portal/Backend/node_modules
  - portal/Frontend/node_modules
- **CVE:** Prototype pollution gadget in worker options
- **Detail:** Prototype pollution attack can achieve remote code execution via worker pool options.
- **Fix:** Update vitest and tinypool

---

## High-Severity Findings (P2)

### DEP-007: gRPC Server Crash Vulnerabilities
- **Severity:** P2 (High - DoS in infrastructure)
- **Category:** CVE - Denial of Service
- **Package:** @grpc/grpc-js ^1.14.0 (in platform/orchestrator, portal/Backend)
- **CVEs:**
  - GHSA-5375-pq7m-f5r2: Malformed request → server crash
  - GHSA-99f4-grh7-6pcq: Malformed compressed message → crash
  - GHSA-m9gg-hp2v-232j: Cert auth bypass (unauthorized certs treated as authorized)
- **Fix:** Update to @grpc/grpc-js ^1.14.5+
- **Impact:** DoS in orchestrator; auth bypass in gRPC consumers

### DEP-008: Body-Parser - Request Size Bypass (DoS)
- **Severity:** P2 (High)
- **Category:** CVE - Denial of Service
- **Package:** body-parser (transitive via Express)
- **Files Affected:** Source/Backend, platform/orchestrator
- **CVE:** GHSA-v422-hmwv-36x6
- **Detail:** Invalid `limit` value silently disables size enforcement → unbounded request processing → OOM/DoS
- **Fix:** `npm update body-parser`

### DEP-009: Brace-Expansion - ReDoS / Memory Exhaustion
- **Severity:** P2 (High)
- **Category:** CVE - Denial of Service
- **Package:** brace-expansion (build-time transitive)
- **Files Affected:** Source/Backend
- **CVE:** GHSA-f886-m6hf-6m8v
- **Detail:** Zero-step sequences in glob patterns cause infinite loop → process hang, memory exhaustion
- **Fix:** Update transitive deps via npm update

### DEP-010: Browserslist - Memory Exhaustion (OOM)
- **Severity:** P2 (High)
- **Category:** CVE - Denial of Service
- **Package:** browserslist (build/dev dependency)
- **Files Affected:** Source/Backend, Source/Frontend, portal/Frontend
- **CVE:** GHSA-c83g-rgw3-j3cx
- **Detail:** Unbounded memory growth via distinct query results → eventual OOM during build
- **Fix:** Update browserslist

### DEP-011: Form-Data - CRLF Injection
- **Severity:** P2 (High)
- **Category:** CVE - Injection / Protocol Violation
- **Package:** form-data (transitive)
- **Files Affected:** Source/Backend
- **CVE:** GHSA-hmw2-7cc7-3qxx
- **Detail:** CRLF injection in multipart form field names/filenames → HTTP header injection
- **Fix:** `npm update form-data`

### DEP-012: JS-YAML - DoS via Merge Key Aliases
- **Severity:** P2 (High)
- **Category:** CVE - Denial of Service
- **Package:** js-yaml (transitive)
- **Files Affected:** Source/Backend
- **CVE:** GHSA-h67p-54hq-rp68
- **Detail:** Quadratic complexity in merge key handling with repeated aliases → ReDoS
- **Fix:** `npm update js-yaml`

### DEP-013: Path-to-Regexp - ReDoS
- **Severity:** P2 (High)
- **Category:** CVE - Denial of Service
- **Package:** path-to-regexp (transitive via Express/routing)
- **Files Affected:** platform/orchestrator
- **CVE:** GHSA-37ch-88jc-xwx2
- **Detail:** Regular expression DoS via multiple route parameters
- **Fix:** Update routing libs

### DEP-014: @vitest/mocker - Path Traversal & Code Injection
- **Severity:** P2 (High)
- **Category:** CVE - Path Traversal / Code Injection
- **Package:** @vitest/mocker (dev dep)
- **Files Affected:** Source/Frontend, portal/Frontend
- **CVEs:**
  - GHSA-82fw-gwwq-j7x9: Path traversal via redirect mock
  - GHSA-qxg6-89mg-rqv8: Code injection via unauthenticated mock registration
- **Fix:** Update vitest to >=4.1.11

### DEP-015: @remix-run/router - Open Redirect (CWE-601)
- **Severity:** P2 (High)
- **Category:** CVE - Open Redirect
- **Package:** @remix-run/router >=1.3.0 <1.23.3 (transitive via react-router)
- **Files Affected:** Source/Frontend, portal/Frontend
- **CVE:** GHSA-2j2x-hqr9-3h42
- **Detail:** Protocol-relative URL reinterpretation with `//` prefix can cause open redirect
- **Fix:** Update react-router-dom

---

## Moderate Findings (P3)

**Count:** 84 moderate CVEs across all workspaces

Key categories:
- Jest/testing framework vulnerabilities (requires major version bump to Jest 19.x)
- Babel security issues
- Vitest + related mocker vulnerabilities
- Protobuf UTF-8 decoding issues

---

## Dependency Tree & Supply Chain Risk (P3-P4)

### DEP-016: Portal/Backend Exceeds Risk Threshold
- **Severity:** P3
- **Category:** Supply Chain Risk
- **Finding:** 579 transitive dependencies (threshold: 500)
- **Impact:** Large attack surface; harder to audit
- **Files Affected:** portal/Backend/package-lock.json
- **Recommendation:** Audit top-level dependencies; remove unused packages

### DEP-017: Dependency Distribution Imbalance
- **Severity:** P4 (Informational)
- **Category:** Dependency Health
- **Finding:**
  - E2E: 6 deps (excellent)
  - Source/Backend: 413 deps
  - Source/Frontend: 232 deps
  - platform/orchestrator: 157 deps (note: HIGH criticality)
  - portal/Backend: 579 deps (see DEP-016)
  - portal/Frontend: 426 deps

---

## Findings Without Immediate Advisories (Pre-Existing)

### DEP-018: Jest Major Version Gap (Pre-Existing)
- **Severity:** P2 (pre-existing)
- **Category:** Outdated Major Version
- **Package:** jest (backend: ^29.7.0; latest: 19.x would be major regression)
- **Impact:** 22 moderate severity CVEs in Jest ecosystem (@jest/core, @jest/reporters, etc.)
- **Note:** These appear to be test-time only; monitor for security fixes

---

## Cross-Team Escalations

### [ESCALATE → TheGuardians]
1. **DEP-002 (proxy-addr):** IP spoofing bypass — impacts access control
2. **DEP-003 (protobufjs):** RCE via protobuf injection
3. **DEP-001 (cross-spawn):** Command injection — if used in deployment/CI
4. **DEP-005 (vitest):** File read/execution in dev UI

### [ESCALATE → TheFixer]
1. All "Fix: `npm update X`" items — requires coordinated npm updates
2. DEP-001 through DEP-015 require patch releases

---

## Remediation Roadmap

### Immediate (P1 - 48 hours)
1. **Update proxy-addr** — IP spoofing bypass (affects all backends)
2. **Update protobufjs** — RCE in protobuf (platform/orchestrator, portal)
3. **Isolate vitest UI server** — disable in production/shared envs (all dev workspaces)

### Short-term (P2 - 1 week)
1. **Update gRPC libraries** — platform/orchestrator and portal/backend
2. **npm audit fix --force** on Source/Backend (highest vulnerability density)
3. **Review cross-spawn usage** — mitigate on Windows or update

### Medium-term (P3 - 2 weeks)
1. Audit top 50 transitive dependencies in portal/Backend (579 total)
2. Update Jest ecosystem if security patches available
3. Dedup major versions (e.g., multiple React versions if present)

---

## Audit Methodology

✓ Ran `npm audit --json` on all 6 workspaces  
✓ Extracted and categorized CVEs by severity  
✓ Cross-referenced with CVE databases (GHSA)  
✓ Checked dependency tree sizes (5–579 deps range)  
✓ Identified supply chain risk (>500 threshold)  

**Tools Used:**
- `npm audit` (npm 10.x)
- jq for JSON parsing
- Manual CVE correlation

---

## Learnings for Next Audit

1. **Jest ecosystem** carries recurring moderate CVEs — monitor for 29.x → 30.x upgrade path
2. **protobufjs** critical when used with untrusted input — consider sandboxing
3. **proxy-addr** requires careful version tracking for IP validation logic
4. **vitest UI server** should be explicitly disabled in CI and shared dev environments
5. Portal/Backend exceeds recommended transitive dependency count — prioritize audit

---

**Audit Completed:** 2026-12-13  
**Next Audit Recommended:** 2026-12-20 (weekly, given P1/P2 volume)
