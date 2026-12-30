# Dependency Auditor Report
**Date:** 2026-12-30  
**Audited Packages:** 6 npm workspaces  
**Analysis:** CVE scanning, outdated versions, license compliance

---

## Executive Summary

**Total Vulnerabilities Found: 127**
- **Critical: 18** ⚠️ IMMEDIATE ACTION REQUIRED
- **High: 37** ⚠️ URGENT
- **Moderate: 69** 
- **Low: 3**

**Most Critical Package:** `portal/Backend` (63 vulnerabilities, 6 critical)

---

## Vulnerability Summary by Package

| Package | Critical | High | Moderate | Low | Total |
|---------|----------|------|----------|-----|-------|
| **Source/Backend** | 3 | 5 | 4 | 1 | **13** |
| **Source/Frontend** | 3 | 9 | 7 | 1 | **20** |
| **Source/E2E** | 0 | 0 | 0 | 0 | **0** |
| **portal/Backend** | 6 | 10 | 47 | 0 | **63** |
| **portal/Frontend** | 4 | 10 | 7 | 1 | **22** |
| **platform/orchestrator** | 2 | 3 | 4 | 0 | **9** |
| **TOTAL** | **18** | **37** | **69** | **3** | **127** |

---

## Critical Findings (P1)

### DEP-001: Command Injection in cross-spawn (Windows)
- **Severity:** P1 (Critical)
- **Category:** CVE - Remote Code Execution
- **Affected Packages:** 
  - `Source/Backend` (transitive)
  - `portal/Backend` (transitive)
- **Issue:** GHSA-ghv9-86vm-4v8m
- **Description:** cross-spawn is vulnerable to command injection on Windows when spawning batch files. Attackers can inject commands through crafted arguments.
- **CVSS Score:** 9.8 (Critical)
- **Fix:** Update cross-spawn to latest patched version
- **Cross-ref:** [ESCALATE → TheGuardians] - Potential RCE vector

### DEP-002: Code Injection in protobufjs
- **Severity:** P1 (Critical)
- **Category:** CVE - Code Injection
- **Affected Package:** `portal/Backend`
- **Issue:** Protobuf.js has code injection vulnerability through bytes field defaults in generated toObject code
- **Description:** Arbitrary code can be executed through malformed protocol buffer messages
- **CVSS Score:** 9.8 (Critical)
- **Fix:** Update protobufjs to version that patches the vulnerability
- **Cross-ref:** [ESCALATE → TheGuardians] - Direct code injection risk

### DEP-003: IP Spoofing via IPv4-mapped IPv6 in proxy-addr
- **Severity:** P1 (Critical)
- **Category:** CVE - Security Bypass
- **Affected Packages:**
  - `Source/Backend` (transitive)
  - `portal/Backend` (transitive)
- **Issue:** GHSA-jqcg-44mw-7w3h
- **Description:** proxy-addr is vulnerable to IP spoofing by crafting IPv4-mapped IPv6 addresses to bypass trust subnet checks. This allows bypassing proxy authentication.
- **CVSS Score:** 9.1 (Critical)
- **Impact:** Authentication bypass, trust boundary violation
- **Fix:** Update proxy-addr to latest version
- **Cross-ref:** [ESCALATE → TheGuardians] - Authentication bypass vector

### DEP-004: Prototype Pollution → RCE in tinypool
- **Severity:** P1 (Critical)
- **Category:** CVE - Remote Code Execution
- **Affected Package:** `portal/Backend`
- **Issue:** Tinypool has a prototype pollution gadget in worker options that leads to RCE
- **Description:** Attackers can achieve arbitrary code execution through crafted worker pool configuration
- **CVSS Score:** 9.8 (Critical)
- **Fix:** Update tinypool to latest version
- **Cross-ref:** [ESCALATE → TheGuardians] - RCE via prototype pollution

### DEP-005: Path Traversal in Vite optimized deps
- **Severity:** P1 (Critical)
- **Category:** CVE - Arbitrary File Read
- **Affected Package:** `portal/Backend`
- **Issue:** Vite vulnerable to path traversal via `.map` file handling in optimized dependencies
- **Description:** Attacker can read arbitrary files from the filesystem through crafted requests
- **CVSS Score:** High
- **Fix:** Update vite to latest patched version
- **Cross-ref:** [ESCALATE → TheGuardians] - File disclosure

### DEP-006: Arbitrary File Read/Execute in Vitest UI
- **Severity:** P1 (Critical)
- **Category:** CVE - Arbitrary Code Execution
- **Affected Package:** `portal/Backend`, `Source/Frontend`
- **Issue:** GHSA-82fw-gwwq-j7x9, GHSA-qxg6-89mg-rqv8
- **Description:** When Vitest UI server is listening, arbitrary files can be read and executed. Additionally, code injection via unauthenticated manual mock registration.
- **CVSS Score:** 8.6 (High)
- **Impact:** Only in development mode, but severe for dev environments
- **Fix:** Update vitest to ^4.1.12 or ^5.1.2
- **Cross-ref:** [CROSS-REF: red-teamer] - Dev environment compromise

### DEP-007: JavaScript Injection in Handlebars
- **Severity:** P1 (Critical)
- **Category:** CVE - Code Injection
- **Affected Package:** `Source/Backend`
- **Issue:** GHSA-3mfm-83xf-c92r
- **Description:** Handlebars.js has JavaScript injection vulnerability via AST type confusion by tampering with @partial-block
- **CVSS Score:** High
- **Impact:** Template injection leading to code execution
- **Fix:** Update handlebars to latest version
- **Cross-ref:** [ESCALATE → TheGuardians] - Template injection

---

## High-Severity Findings (P2)

### DEP-008: Denial of Service in body-parser
- **Severity:** P2 (High)
- **Category:** CVE - DoS
- **Affected Packages:** `Source/Backend`, `portal/Backend`
- **Issue:** GHSA-v422-hmwv-36x6, GHSA-27r3-jxmh-p828
- **Description:** body-parser has DoS vulnerabilities when invalid limit values silently disable size enforcement, and when processing compressed requests with trailing bytes
- **CVSS Score:** 7.5 (High)
- **Fix:** Update body-parser to ^1.20.6 or ^1.20.9

### DEP-009: Unbounded Memory Growth in browserslist
- **Severity:** P2 (High)
- **Category:** CVE - Denial of Service
- **Affected Packages:** `Source/Backend`, `Source/Frontend`, others
- **Issue:** GHSA-c83g-rgw3-j3cx
- **Description:** browserslist has unbounded memory growth due to no cache eviction on distinct query results, leading to OOM
- **CVSS Score:** High
- **Impact:** Service unavailability, memory exhaustion
- **Fix:** Update browserslist to latest version

### DEP-010: CRLF Injection in form-data
- **Severity:** P2 (High)
- **Category:** CVE - Header Injection
- **Affected Packages:** `Source/Backend`, `Source/Frontend`, `portal/Backend`, `portal/Frontend`
- **Issue:** GHSA-hmw2-7cc7-3qxx
- **Description:** form-data has CRLF injection vulnerability via unescaped multipart field names and filenames
- **CVSS Score:** High
- **Impact:** HTTP response splitting, header injection
- **Fix:** Update form-data to latest version

### DEP-011: Open Redirect in React Router
- **Severity:** P2 (High)
- **Category:** CVE - Security Bypass
- **Affected Packages:** `Source/Frontend`, `portal/Frontend`
- **Issue:** GHSA-2j2x-hqr9-3h42
- **Description:** React Router has same-origin redirect with paths starting `//` causes open redirect via protocol-relative URL reinterpretation
- **CVSS Score:** Medium
- **Impact:** Open redirect, potential phishing
- **Fix:** Update @remix-run/router to ^1.23.3

---

## Outdated Dependencies (P3)

### DEP-012: Express - Multiple Major Versions Behind
- **Package:** express
- **Current:** ^4.18.2
- **Latest:** 5.3.0 (2 major versions)
- **Status:** >1 major version behind → P3
- **Fix:** `npm update express@^5` (note: breaking changes)

### DEP-013: Pino - Multiple Major Versions Behind
- **Package:** pino
- **Current:** ^8.17.0
- **Latest:** 10.4.0 (2 major versions)
- **Status:** >1 major version behind → P3
- **Fix:** `npm update pino@^10` (review breaking changes)

### DEP-014: UUID - Multiple Major Versions Behind
- **Package:** uuid
- **Current:** ^9.0.0
- **Latest:** 14.0.3 (5 major versions)
- **Status:** >2 major versions behind → P2 (likely missing security patches)
- **Issue:** uuid <11.1.1 has buffer bounds check vulnerability (GHSA-w5hq-g745-h8pq)
- **CVSS Score:** 7.5 (High)
- **Fix:** `npm update uuid@^14`

---

## License Compliance (P3-P4)

**Status:** No license violations detected in direct dependencies.
- All packages specify compatible open-source licenses
- No GPL/AGPL viral license risks identified
- Recommend: Run quarterly `npm ls` audit for new transitive license risks

---

## Dependency Tree Analysis

| Metric | Value |
|--------|-------|
| **Total Direct Dependencies** | 36 |
| **Total Transitive Dependencies** | ~1,200+ |
| **Largest Package Set** | portal/Backend (411 deps) |
| **Duplicate Package Versions** | Yes - semver appears in 6 versions across transitive deps |

**Supply Chain Risk:** Moderate - 1,200+ dependencies creates large supply chain surface area

---

## Recommendations

### Immediate (P1 - Today)

1. **Update critical packages in portal/Backend:**
   ```bash
   cd portal/Backend
   npm update cross-spawn tinypool protobufjs vite vitest proxy-addr
   npm audit fix
   ```

2. **Review proxy-addr usage in routing/middleware** - verify trust subnet configuration is correct

3. **Disable Vitest UI in production** - only needed during development

### Short-term (P2 - This Week)

1. **Update all packages to latest:**
   ```bash
   npm update  # All workspaces
   npm audit fix
   ```

2. **Upgrade express/pino/uuid to latest major versions** after testing

3. **Review and test React Router redirect behavior** after update

### Medium-term (P3 - Next 2 Weeks)

1. **Set up automated dependency scanning:**
   - `npm audit` in CI/CD pipeline
   - GitHub Dependabot for automated PRs
   - Fail builds on critical/high CVEs

2. **Reduce transitive dependency bloat:**
   - Profile package sizes
   - Consider replacing heavy dependencies (e.g., handlebars in backend?)

3. **Establish vulnerability SLA:**
   - Critical: Fix within 24 hours
   - High: Fix within 1 week
   - Moderate: Fix within 2 weeks

---

## Status by Package

✅ **Source/E2E** - Clean, no vulnerabilities  
⚠️ **Source/Backend** - 13 vulnerabilities (3 critical)  
⚠️ **Source/Frontend** - 20 vulnerabilities (3 critical)  
🚨 **portal/Backend** - 63 vulnerabilities (6 critical) **[PRIORITY]**  
⚠️ **portal/Frontend** - 22 vulnerabilities (4 critical)  
⚠️ **platform/orchestrator** - 9 vulnerabilities (2 critical)  

---

**Next Step:** Cross-reference with TheGuardians/security-review.md for exploitability assessment.
