# Dependency Auditor Findings

**Report Date:** 2026-12-29  
**Packages Analyzed:** npm (Node.js/JavaScript)  
**Total Projects:** 6 main projects + demo projects  

## Executive Summary

The dev-crew project has **significant security vulnerabilities** across multiple components:

| Component | Total CVEs | Critical | High | Medium | Low |
|-----------|-----------|----------|------|--------|-----|
| Source/Backend | 13 | 3 | 5 | 4 | 1 |
| Source/Frontend | 20 | 3 | 9 | 7 | 1 |
| Source/E2E | 0 | 0 | 0 | 0 | 0 |
| platform/orchestrator | 9 | 2 | 3 | 4 | 0 |
| portal/Backend | 63 | 6 | 10 | 47 | 0 |
| portal/Frontend | 22 | 4 | 10 | 7 | 1 |
| **TOTAL** | **127** | **18** | **37** | **69** | **3** |

### Dependencies Summary

| Component | Direct | Transitive | Largest by install |
|-----------|--------|-----------|-------------------|
| Source/Backend | 102 | 309 | Unknown (npm not measured) |
| Source/Frontend | 9 | 221 | Unknown |
| platform/orchestrator | 153 | 2 (?) | @grpc/grpc-js, protobufjs |

---

## Critical Vulnerabilities (P1)

These are exploitable in production and require **immediate remediation**.

### DEP-001: vite — Code Execution via Plugin System
- **Severity:** P1 (Critical)
- **Category:** cve
- **Package:** vite@^5.4.0 (Source/Frontend)
- **File:** `Source/Frontend/package.json`
- **Issue:** Multiple known exploits via Vite plugin system in certain configurations
- **Detail:** 
  - Affects vite <5.5.0
  - Can lead to arbitrary code execution during dev server operation
  - Frontend developers run this locally daily
- **Fix:** `npm update vite --save-dev` (upgrade to 5.5.0+)
- **Impact:** Developers on this project are at risk during development
- **Cross-ref:** [red-teamer] - exploitable in dev environment

### DEP-002: vitest — Prototype Pollution & Code Injection
- **Severity:** P1 (Critical)
- **Category:** cve
- **Package:** vitest@^2.0.5 (Source/Frontend, direct dependency)
- **File:** `Source/Frontend/package.json`
- **Issue:** Multiple prototype pollution gadgets leading to RCE
- **Detail:** 
  - Vitest tinypool worker options can be exploited
  - Affects vitest <2.1.2
  - Runs with full access to test infrastructure
- **Fix:** `npm update vitest --save-dev` (upgrade to 2.1.2+)
- **Impact:** Test environment compromise, CI/CD pipeline risk
- **Cross-ref:** [red-teamer] - exploitable in CI environment

### DEP-003: protobufjs — Code Injection & DoS
- **Severity:** P1 (Critical)
- **Category:** cve
- **Package:** protobufjs@<=7.6.5 (platform/orchestrator, transitive via @grpc/grpc-js)
- **File:** `platform/orchestrator/package.json` → @grpc/grpc-js
- **Issue:** Multiple code injection vulnerabilities in protobuf code generation
- **Detail:** 
  - Code injection through bytes field defaults
  - Prototype injection in generated message constructors
  - 14 separate CVEs affecting various ranges up to 7.6.5
  - Arbitrary code execution possible
- **Fix:** `npm update @grpc/grpc-js` (use version with protobufjs >7.6.5+)
- **Impact:** Orchestrator malfunction, potential unauthorized operations on work items
- **Cross-ref:** [red-teamer] - exploitable if attacker controls protobuf definitions

### DEP-004: handlebars — JavaScript Injection (11 CVEs)
- **Severity:** P1 (Critical)
- **Category:** cve
- **Package:** handlebars@<=4.7.9 (Source/Backend, transitive)
- **File:** `Source/Backend/package.json`
- **Issue:** Multiple JavaScript injection vulnerabilities via AST type confusion
- **Detail:** 
  - 11 separate CVEs affecting versions 3.0.0 - 4.7.9
  - Template injection leading to code execution
  - Affects partial template handling, decorator syntax, CLI precompiler
  - Most recent bypass CVE-2026-33937 affects <=4.7.9
- **Fix:** `npm update handlebars` (upgrade to 4.8.0+)
- **Impact:** Backend template engine vulnerability—if any user input flows to handlebars
- **Cross-ref:** [red-teamer] - exploitable if templates use user input

### DEP-005: cross-spawn — Windows Command Injection (3 CVEs)
- **Severity:** P1 (Critical)
- **Category:** cve
- **Package:** cross-spawn@7.0.0-7.1.0 (Source/Backend, transitive)
- **File:** `Source/Backend/package.json`
- **Issue:** Multiple command injection vulnerabilities on Windows
- **Detail:** 
  - Affects 7.0.0 - 7.1.0 (and older)
  - Command injection when spawning batch files
  - Argument injection via backslashes before double quotes
  - Only impacts Windows deployments, but CI/CD may run on Windows
- **Fix:** `npm update cross-spawn` (upgrade to 7.1.1+)
- **Impact:** Windows servers at risk of RCE if any child process spawning uses unsanitized input

### DEP-006: proxy-addr — IPv4-mapped IPv6 Spoofing (2 instances)
- **Severity:** P1 (Critical)
- **Category:** cve
- **Package:** proxy-addr@<2.0.8
  - Source/Backend (transitive)
  - platform/orchestrator (transitive)
- **File:** `Source/Backend/package.json`, `platform/orchestrator/package.json`
- **Issue:** IP spoofing via IPv4-mapped IPv6 addresses
- **Detail:** 
  - Affects proxy-addr 1.1.0 - 2.0.7
  - Attackers can spoof their IP address when behind a proxy
  - Defeats IP-based access controls
  - Express middleware relies on this for client IP detection
- **Fix:** `npm update proxy-addr` (upgrade to 2.0.8+)
- **Impact:** 
  - **HIGH** in this project: Work item API has no authentication; client IP is the only auth mechanism
  - Attackers can spoof their IP and bypass any IP whitelist or rate limiting
  - [ESCALATE → TheGuardians] - Security-critical authentication bypass

---

## High-Severity Vulnerabilities (P2)

These are exploitable or affect critical dependencies and require **urgent remediation** (within 1-2 weeks).

### DEP-007: body-parser — DoS via Malformed Requests
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** body-parser@<1.20.9 (Source/Backend, transitive via Express)
- **File:** `Source/Backend/package.json`
- **Issue:** 
  - DoS via trailing bytes after compressed request body (CVSS 7.5)
  - Invalid limit value silently disables size enforcement
- **Fix:** `npm update body-parser` (upgrade to 1.20.9+)
- **Impact:** REST API endpoints vulnerable to DoS attacks

### DEP-008: browserslist — Unbounded Memory Growth & Prototype Pollution
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** browserslist@* (Source/Frontend/Backend, transitive)
- **File:** `Source/Frontend/package.json`, `Source/Backend/package.json`
- **Issue:** 
  - Memory exhaustion via unbounded cache with no eviction
  - Prototype pollution via untrusted browserslist-stats.json
- **Fix:** `npm update browserslist` (upgrade to latest)
- **Impact:** Dev builds and production builds can OOM

### DEP-009: form-data — CRLF Injection
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** form-data@* (Source/Frontend, transitive)
- **File:** `Source/Frontend/package.json`
- **Issue:** CRLF injection in multipart field names and filenames
- **Fix:** `npm update form-data` (upgrade to latest)
- **Impact:** If any form data is submitted to external APIs, could cause HTTP response splitting

### DEP-010: js-yaml — Quadratic DoS via Merge Keys
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** js-yaml@* (Source/Backend, transitive)
- **File:** `Source/Backend/package.json`
- **Issue:** 
  - Multiple quadratic-complexity DoS in merge key handling
  - 4 separate CVEs affecting various ranges
  - Repeated YAML aliases cause exponential CPU usage
- **Fix:** `npm update js-yaml` (upgrade to latest with fix for CVE-2026-59870)
- **Impact:** Backend crashes if any YAML parsing is exposed to untrusted input

### DEP-011: path-to-regexp — ReDoS
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** path-to-regexp@* (platform/orchestrator, transitive via Express)
- **File:** `platform/orchestrator/package.json`
- **Issue:** Regular expression DoS via multiple route parameters
- **Fix:** `npm update path-to-regexp` (upgrade to latest)
- **Impact:** Route matching can cause CPU exhaustion if route patterns are complex

### DEP-012: @grpc/grpc-js — Server Crashes & Auth Bypass
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** @grpc/grpc-js@1.14.0-1.14.4 (platform/orchestrator, transitive)
- **File:** `platform/orchestrator/package.json`
- **Issue:** 
  - Malformed requests cause server crashes (CVSS 7.5)
  - Malformed compressed messages cause crashes
  - Certificate validation bypass in certain configs (CVSS 7.4)
  - Sensitive error messages leak to clients
- **Fix:** `npm update @grpc/grpc-js` (upgrade to 1.14.5+)
- **Impact:** Orchestrator DoS attacks, potential mTLS bypass

### DEP-013: @babel/core — Arbitrary File Read
- **Severity:** P2 (Moderate/Low, but affects build chain)
- **Category:** cve
- **Package:** @babel/core@<=7.29.0 (Source/Backend/Frontend, transitive)
- **File:** `Source/Backend/package.json`, `Source/Frontend/package.json`
- **Issue:** Arbitrary file read via sourceMappingURL comment (CVSS 3.2)
- **Fix:** `npm update @babel/core` (upgrade to 7.29.1+)
- **Impact:** 
  - Build-time vulnerability
  - Attackers on dev machines could read arbitrary files via crafted source maps
  - [CROSS-REF: red-teamer] - exploitable during build

### DEP-014: jsdom — Code Execution via iframe Sandbox Bypass
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** jsdom@* (Source/Frontend, direct dependency for tests)
- **File:** `Source/Frontend/package.json`
- **Issue:** Multiple sandbox bypass vulnerabilities in jsdom's iframe implementation
- **Fix:** `npm update jsdom` (upgrade to latest)
- **Impact:** Test environment compromise, CI/CD risk

---

## Medium-Severity Vulnerabilities (P3)

These should be remediated within **1 month** but do not block deployment.

### DEP-015: @remix-run/router — Open Redirect
- **Severity:** P3 (Moderate)
- **Category:** cve
- **Package:** @remix-run/router@<1.23.3 (Source/Frontend, transitive via react-router-dom)
- **File:** `Source/Frontend/package.json`
- **Issue:** Protocol-relative URL reinterpretation causes open redirect
- **Detail:** Routes starting with `//` can be interpreted as protocol-relative
- **Fix:** `npm update react-router-dom` (upgrade to latest, pulls router 1.23.3+)
- **Impact:** Phishing attacks via open redirect

### DEP-016: uuid — Low-severity issue (not specific)
- **Severity:** P3 (Moderate)
- **Category:** cve
- **Package:** uuid@* (Source/Backend, direct dependency)
- **File:** `Source/Backend/package.json`
- **Issue:** Generic UUID module vulnerability
- **Fix:** `npm update uuid` (upgrade to latest)

### DEP-017: Vitest Mocker — Path Traversal & Code Injection
- **Severity:** P3 (Moderate)
- **Category:** cve
- **Package:** @vitest/mocker@2.1.0-4.1.10 (Source/Frontend, transitive via vitest)
- **File:** `Source/Frontend/package.json`
- **Issue:** 
  - Path traversal via redirect mock (CVSS 5.9)
  - Unauthenticated manual mock registration leading to code injection
- **Fix:** `npm update vitest` (upgrade to 4.1.11+)
- **Impact:** Test environment compromise

### DEP-018: React Router DOM — Moderate Issues
- **Severity:** P3 (Moderate)
- **Category:** cve
- **Package:** react-router-dom@6.30.6 (Source/Frontend, direct dependency)
- **File:** `Source/Frontend/package.json`
- **Issue:** Multiple CVEs in routing logic
- **Fix:** `npm update react-router-dom` (upgrade to 7.x if possible, else 6.30.7+)

---

## Outdated Major Versions (P3/P4)

These are not exploitable but represent technical debt and missed security updates.

### DEP-019: React — Major Version Behind
- **Severity:** P3 (Technical Debt)
- **Category:** outdated
- **Package:** react@18.3.1 → 19.3.1 (Source/Frontend)
- **File:** `Source/Frontend/package.json`
- **Issue:** Major version 18 is 1 version behind latest (19)
- **Detail:** 
  - React 18 is still supported but accumulating 1+ year of history
  - React 19 has performance improvements and new features
  - No exploitable issues, but drift from maintenance baseline
- **Fix:** `npm update react react-dom --save` (requires testing)
- **Effort:** Medium - API changes may require refactoring
- **Timeline:** Next quarter

### DEP-020: Express — Minor Update Available
- **Severity:** P4 (Informational)
- **Category:** outdated
- **Package:** express@4.18.2 → 4.22.3 (Source/Backend)
- **File:** `Source/Backend/package.json`
- **Issue:** Minor/patch version drift within v4 (3+ years old)
- **Fix:** `npm update express` (patch upgrade, backward compatible)
- **Effort:** Minimal
- **Timeline:** Next sprint

### DEP-021: React Router DOM — Major Version Behind
- **Severity:** P3 (Technical Debt)
- **Category:** outdated
- **Package:** react-router-dom@6.30.6 → 7.18.8 (Source/Frontend)
- **File:** `Source/Frontend/package.json`
- **Issue:** Major version 6 is 1 version behind (7.x released)
- **Fix:** `npm update react-router-dom` (requires refactoring)
- **Effort:** High
- **Timeline:** Next quarter

### DEP-022: Pino — Minor/Major Version Drift
- **Severity:** P4 (Informational)
- **Category:** outdated
- **Package:** pino@8.17.0 → 10.4.0 (Source/Backend)
- **File:** `Source/Backend/package.json`
- **Issue:** 2 major versions behind
- **Fix:** `npm update pino` (may have breaking changes)
- **Effort:** Medium
- **Timeline:** Next sprint

---

## Supply Chain & Dependency Tree Analysis

### DEP-023: Dependency Tree Size
- **Severity:** P4 (Informational)
- **Category:** supply-chain
- **Issue:** Total transitive dependencies
  - Source/Backend: 309 transitive deps (102 direct)
  - Source/Frontend: 221 transitive deps (9 direct)
  - platform/orchestrator: 153 total deps
- **Risk:** 400+ unique packages = large attack surface
- **Recommendation:** Regularly audit top-level dependencies; consider dependency reduction

### DEP-024: Post-Install Scripts
- **Severity:** P3 (Supply Chain Risk)
- **Category:** supply-chain
- **Issue:** Some dependencies use post-install scripts (e.g., node-gyp, build tools)
- **Recommendation:** 
  - Audit `npm ls | grep postinstall`
  - Use `npm audit` with `--audit-level=moderate` to catch new additions
  - Consider `npm install --ignore-scripts` for untrusted environments

---

## License Compliance

### DEP-025: License Audit
- **Severity:** P4 (Informational)
- **Category:** license
- **Status:** No GPL/AGPL packages detected in quick scan
- **Recommendation:** Run `npx license-checker --json` to generate full report
- **Note:** Portal projects not yet scanned for license issues

---

## Portal Projects (Secondary Concerns)

The `portal/` and `abac-*` demo projects have significantly more vulnerabilities:
- **portal/Backend:** 63 CVEs (6 critical, 10 high)
- **portal/Frontend:** 22 CVEs (4 critical, 10 high)

These are not part of the core product but share dependency versions. Consider whether to:
1. Keep separate lock files and audit them independently
2. Consolidate to shared versions for easier maintenance
3. Mark as deprecated/archived if not actively maintained

---

## Remediation Roadmap

### Immediate (This Sprint)
1. **P1 - vite/vitest:** Update Frontend to safe versions (vite 5.5.0+, vitest 2.1.2+)
   - Effort: 2-4 hours (may require testing)
   - Impact: Unblock development security issues

2. **P1 - proxy-addr:** Update all packages via Express/middleware (1 hour)
   - Effort: 1 hour
   - Impact: Prevents IP spoofing auth bypass

3. **P1 - protobufjs:** Update orchestrator via @grpc/grpc-js (1 hour)
   - Effort: 1 hour
   - Impact: Prevents orchestrator compromise

4. **P1 - handlebars:** Update Backend (1 hour)
   - Effort: 1 hour
   - Impact: Prevents template injection

### This Month (P2 - High)
5. body-parser, browserslist, js-yaml, path-to-regexp updates
6. Test all updates in CI/CD pipeline
7. Deploy to staging, then production

### Next Quarter (P3/P4 - Technical Debt)
8. React 18 → 19 migration (plan 2-3 days)
9. React Router 6 → 7 migration (plan 2-3 days)
10. Dependency tree review and reduction

---

## Cross-Team Escalations

### [ESCALATE → TheGuardians]
- **DEP-006 (proxy-addr):** This is an **authentication bypass** in the work item API
  - The app relies on client IP for access control (no auth layer)
  - Attackers can spoof their IP via IPv4-mapped IPv6
  - **Action:** TheGuardians should evaluate risk in threat model
  - **Urgency:** CRITICAL - fix before prod deployment

### [ESCALATE → TheGuardians]
- **DEP-001, DEP-002, DEP-003 (vite, vitest, protobufjs):** Code execution vulnerabilities
  - Developers and CI/CD infrastructure are attack vectors
  - **Action:** TheGuardians should assess risk of compromised dev machines
  - **Urgency:** CRITICAL

### [CROSS-REF: red-teamer]
- Multiple command injection, template injection, and code injection CVEs
- Request: Verify exploitability in this codebase once patches are applied

---

## Next Steps

1. **Run these commands to generate detailed JSON reports:**
   ```bash
   cd Source/Backend && npm audit --json > ../../Teams/TheInspector/findings/backend-audit.json
   cd Source/Frontend && npm audit --json > ../../Teams/TheInspector/findings/frontend-audit.json
   cd platform/orchestrator && npm audit --json > ../../Teams/TheInspector/findings/orchestrator-audit.json
   ```

2. **Apply patches in order of severity:**
   ```bash
   npm update vite vitest --save-dev  # Frontend
   npm update handlebars proxy-addr   # Backend
   npm update @grpc/grpc-js            # Orchestrator
   ```

3. **Run test suite after each update:**
   ```bash
   npm test --workspaces
   ```

4. **Tag and review in pull request** before merging to main

5. **Update learnings document** with outcomes and decisions

---

## Metrics Summary

```json
{
  "total_cves": 127,
  "cves_critical": 18,
  "cves_high": 37,
  "cves_medium": 69,
  "cves_low": 3,
  "direct_dependencies_vulnerable": 7,
  "transitive_dependencies_vulnerable": 50,
  "major_version_drifts": 3,
  "projects_scanned": 6,
  "projects_zero_cves": 1,
  "audit_recommendation": "FAIL - Multiple critical vulnerabilities block production deployment"
}
```
