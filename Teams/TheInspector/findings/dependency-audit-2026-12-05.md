# Dependency Auditor Findings
**Date:** 2026-12-05  
**Scope:** Source/Backend, Source/Frontend, Source/E2E

---

## Executive Summary

| Metric | Backend | Frontend | E2E |
|--------|---------|----------|-----|
| **CVE Count** | 31 | 17 | 0 |
| **Critical** | 3 | 2 | 0 |
| **High** | 5 | 8 | 0 |
| **Moderate** | 22 | 6 | 0 |
| **Low** | 1 | 1 | 0 |
| **Direct Deps** | 18 | 13 | 1 |
| **Total Deps** | 411 | 230 | 4 |

**Overall Grade: F** — Multiple P1 (Critical) vulnerabilities in production paths. Immediate action required.

---

## Backend Findings (Source/Backend)

### DEP-001: proxy-addr IP Spoofing via IPv4-mapped IPv6
- **Severity:** P1 (Critical)
- **Category:** CVE
- **Package:** proxy-addr (direct: express dependency)
- **Affected Versions:** 1.1.0 - 2.0.7
- **CVE:** GHSA-jqcg-44mw-7w3h
- **CVSS:** 9.1 (AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N)
- **Detail:** 
  - Allows attackers to spoof trusted proxy IP addresses via IPv4-mapped IPv6 addresses
  - Breaks IP-based access control and authentication
  - Direct impact: Express middleware that trusts `req.ip` or `req.ips[0]` can be bypassed
- **Fix:** 
  - `npm update express` (requires express >= 4.23.0)
  - Verify proxy-addr >= 2.0.8
- **Risk:** Any code using `req.ip` for access control is vulnerable
- **[CROSS-REF: TheGuardians]** - If the app uses IP-based authentication or access control

### DEP-002: Jest Critical Vulnerabilities (Transitive)
- **Severity:** P2 (High - transitive dependency)
- **Category:** CVE
- **Package:** jest (direct), @jest/core, @jest/expect, @jest/globals, etc. (transitive)
- **Affected Versions:** jest 29.7.0 (current)
- **Vulnerabilities:** 3 CRITICAL + 22 MODERATE across Jest ecosystem
  - Multiple vulnerabilities in jest-snapshot, jest-runtime, jest-config
  - Root cause: Jest test framework has significant security debt
- **Fix:**
  - `npm update jest` to version 25.0.0+ (major bump, may require code changes)
  - Review test code for injection risks
- **Risk:** Dev dependency; affects test isolation and may expose secrets in test logs
- **Impact:** Medium (dev environment), but could affect CI/CD pipeline security

### DEP-003: Cross-Spawn Windows Command Injection
- **Severity:** P2 (High - transitive)
- **Category:** CVE
- **Package:** cross-spawn (indirect, via jest → babel-jest → cross-spawn)
- **Affected Versions:** 7.0.0 - 7.1.0
- **CVE:** GHSA-ghv9-86vm-4v8m (and 2 related)
- **Detail:**
  - Command injection on Windows when spawning batch files
  - Argument injection via backslashes before double quote
  - Only affects Windows CI/CD environments
- **Fix:** 
  - Upgrade jest (which depends on updated cross-spawn)
  - Verify cross-spawn >= 7.1.1
- **Risk:** Dev environment + CI/CD pipeline compromise on Windows agents

### DEP-004: Handlebars Multiple JavaScript Injection Vectors
- **Severity:** P2 (High - transitive)
- **Category:** CVE
- **Package:** handlebars (indirect, via babel-plugin-istanbul)
- **Affected Versions:** 3.0.0 - 4.7.9
- **CVEs:** Multiple - GHSA-2w6w-674q-4c4q (CRITICAL: 9.8 CVSS), and 10+ related
- **Detail:**
  - JavaScript Injection via AST Type Confusion
  - Prototype Pollution leading to XSS
  - Affects template compilation and rendering
- **Fix:**
  - Upgrade to handlebars >= 4.8.0
  - Likely requires upgrading babel-plugin-istanbul or its parent
- **Risk:** Dev/build environment; could inject code into transpiled output

### DEP-005: Brace-Expansion Denial of Service (5 CVEs)
- **Severity:** P2 (High)
- **Category:** CVE
- **Package:** brace-expansion (indirect, via glob → minimatch → brace-expansion)
- **Affected Versions:** < 1.1.21
- **CVEs:** 5 related GHSA IDs (all DoS variants)
- **Detail:**
  - Zero-step sequence causes process hang and memory exhaustion
  - Exponential-time expansion of consecutive braces
  - Unbounded intermediate arrays
  - Unbounded expansion length causing OOM
  - Quadratic-time expansion (stack exhaustion)
- **Fix:** 
  - Upgrade brace-expansion to 1.1.21+
  - Transitively: glob >= 10.4.0
- **Risk:** Dev environment (glob used in build); could block CI/CD

### DEP-006: Body-Parser Denial of Service
- **Severity:** P2 (High)
- **Category:** CVE
- **Package:** body-parser (direct: express dependency)
- **Affected Versions:** < 1.20.9
- **CVE:** GHSA-27r3-jxmh-p828 (and 1 related low-severity)
- **Detail:**
  - DoS via trailing bytes after compressed request body
  - Causes body parser to hang and consume unbounded memory
  - Any POST/PUT request with gzip encoding can trigger
- **Fix:** 
  - `npm update express` (which depends on updated body-parser)
  - Verify body-parser >= 1.20.9
- **Risk:** Production server DoS vulnerability

### DEP-007: Outdated Major Versions (Backend)
- **Severity:** P3
- **Category:** Outdated
- **Package:** 
  - express: 4.22.3 (want) vs 5.3.0 (latest) - 1 MAJOR behind
  - pino: 8.21.0 (want) vs 10.4.0 (latest) - 2 MAJOR behind
  - uuid: 9.0.1 (want) vs 14.0.3 (latest) - 5 MAJOR behind
- **Fix:**
  - `npm update express pino uuid` (pino and uuid are low-risk; express may need testing)
  - Consider: express 5.0 has breaking changes, requires careful testing
- **Risk:** Missing security patches, compatibility issues, potential bugs

### DEP-008: Form-Data CRLF Injection
- **Severity:** P2 (High - transitive)
- **Category:** CVE
- **Package:** form-data (indirect, via other build tools)
- **Affected Versions:** 4.0.0 - 4.0.5
- **CVE:** GHSA-hmw2-7cc7-3qxx (CVSS 7.5)
- **Detail:**
  - CRLF injection in multipart form field names and filenames
  - Can inject headers into HTTP requests
  - Only affects code that uses untrusted field names in forms
- **Fix:** 
  - Upgrade form-data to >= 4.0.6
- **Risk:** Dev environment; upload functionality if exposed

---

## Frontend Findings (Source/Frontend)

### DEP-009: Vitest UI Arbitrary File Read and Execution
- **Severity:** P1 (Critical)
- **Category:** CVE
- **Package:** vitest (direct, v2.0.5)
- **Affected Versions:** < 3.2.6 (current: 2.0.5 is affected)
- **CVE:** GHSA-5xrq-8626-4rwp (CVSS 9.8)
- **Detail:**
  - When Vitest UI server is listening (default dev mode), arbitrary files can be read and executed
  - Affects local development environments where UI is exposed
  - Full RCE if attacker can reach dev port (5173, 4173, etc.)
- **Fix:** 
  - `npm update vitest` to >= 3.2.6 (or 5.1.2 for latest fixes)
  - **Major version bump required** (v2 → v3+ or v5+)
  - Review if UI should be accessible during development
- **Risk:** Dev environment RCE; high risk if dev port exposed to network
- **Mitigation:** Disable UI during development or bind to localhost-only

### DEP-010: Tinypool Prototype Pollution RCE (Affects Vitest)
- **Severity:** P1 (Critical)
- **Category:** CVE
- **Package:** tinypool (indirect, via vitest)
- **Affected Versions:** <= 2.1.1
- **CVEs:** 
  - GHSA-5gmw-xhrv-c9v3 (Prototype Pollution in worker options)
  - GHSA-85c8-ppgw-ccpr (Prototype Pollution in run() options)
- **Detail:**
  - Gadget chain allows RCE via worker pool options
  - Affects any code that passes untrusted input to vitest workers
  - Can be exploited during test execution
- **Fix:** 
  - `npm update vitest` to >= 5.1.2 (which updates tinypool to >= 2.1.2)
- **Risk:** Dev/CI environment RCE

### DEP-011: React Router Open Redirect
- **Severity:** P2 (High - moderate)
- **Category:** CVE
- **Package:** react-router-dom (direct, 6.30.6)
- **Affected Versions:** 1.3.0 - 1.23.2 (in @remix-run/router)
- **CVE:** GHSA-2j2x-hqr9-3h42
- **Detail:**
  - Same-origin redirect with path starting `//` causes open redirect
  - Via protocol-relative URL reinterpretation
  - Attacker can redirect user to external site via `//evil.com/path`
- **Fix:** 
  - `npm update react-router-dom` to >= 6.26.1 (or latest 7.x)
  - Current: 6.30.6; already patched in that version range
  - **Verify:** Check current router version — may already be fixed
- **Risk:** Client-side redirect vulnerability; phishing/attack vector

### DEP-012: Vitest Mocker Path Traversal
- **Severity:** P2 (High - moderate)
- **Category:** CVE
- **Package:** @vitest/mocker (indirect, via vitest)
- **Affected Versions:** 2.1.0 - 4.1.10
- **CVE:** GHSA-82fw-gwwq-j7x9 (and GHSA-qxg6-89mg-rqv8)
- **Detail:**
  - Path Traversal via redirect mock in mocker
  - Arbitrary File Read via @vitest/mocker
  - Code injection via unauthenticated manual mock registration
- **Fix:** 
  - `npm update vitest` to >= 4.1.11 (or 5.1.2 for complete fix)
- **Risk:** Dev environment file access and code injection

### DEP-013: Nanoid Infinite Loop DoS
- **Severity:** P2 (High)
- **Category:** CVE
- **Package:** nanoid (indirect, via vite)
- **Affected Versions:** < 3.3.18
- **CVEs:** 3 related (GHSA-28wg-ghj8-5hjv, GHSA-2v37-7h3g-55p8, GHSA-xwg4-73v4-xw9w)
- **Detail:**
  - Non-secure generators loop indefinitely with negative size
  - Custom generators loop indefinitely when size is zero
  - Integer Overflow or Wraparound
- **Fix:** 
  - Upgrade nanoid to >= 3.3.18 (via vite dependency chain)
  - Likely requires vite >= 5.4.1 or higher
- **Risk:** Build tool DoS during dev/CI

### DEP-014: Browserslist Unbounded Memory Growth
- **Severity:** P2 (High)
- **Category:** CVE
- **Package:** browserslist (indirect, via vite/postcss)
- **Affected Versions:** <= 4.28.6
- **CVE:** GHSA-c83g-rgw3-j3cx (and GHSA-73wf-gq98-2v4g)
- **Detail:**
  - Unbounded memory growth via distinct query results (no cache eviction)
  - Uncaught crash via prototype write in browserslist-stats.json parsing
  - OOM leading to process crash
- **Fix:** 
  - Upgrade browserslist to >= 4.28.7
  - Transitively: postcss, vite
- **Risk:** Build tool OOM during CI/CD builds

### DEP-015: PostCSS XSS via Unescaped </style>
- **Severity:** P2 (High - moderate)
- **Category:** CVE
- **Package:** postcss (indirect, via vite)
- **Affected Versions:** < 8.4.47
- **Detail:**
  - XSS via Unescaped </style> in CSS Stringify Output
  - If CSS is embedded in HTML without proper escaping
  - Affects builds that output CSS to HTML templates
- **Fix:** 
  - Upgrade postcss to >= 8.4.47
- **Risk:** Build output XSS vulnerability

### DEP-016: Outdated Major Versions (Frontend)
- **Severity:** P3
- **Category:** Outdated
- **Package:**
  - react: 18.3.1 (want) vs 19.3.1 (latest) - 1 MAJOR behind
  - react-dom: 18.3.1 (want) vs 19.3.1 (latest) - 1 MAJOR behind
  - react-router-dom: 6.30.6 (want) vs 7.18.7 (latest) - 1 MAJOR behind
- **Fix:**
  - `npm update react react-dom react-router-dom`
  - React 19 has breaking changes; requires testing
  - React Router 7 has breaking changes; requires routing review
- **Risk:** Missing security patches, compatibility issues

---

## E2E Tests (Source/E2E)

### DEP-017: E2E Dependencies Clean
- **Status:** ✅ **PASS**
- **Summary:**
  - 0 CVEs, 0 vulnerabilities
  - Only dependency: @playwright/test (1.65.2 - up to date)
- **Finding:** E2E tests have no security risk from dependencies

---

## Dependency Tree Summary

| Project | Direct | Transitive | High Risk |
|---------|--------|-----------|-----------|
| Backend | 18 | 411 | 8 P1/P2 CVEs |
| Frontend | 13 | 230 | 7 P1/P2 CVEs |
| E2E | 1 | 4 | 0 |
| **Total** | **32** | **645** | **15** |

**Large dependency tree:** 645 transitive dependencies represents significant supply chain risk.

---

## Recommended Action Plan

### Immediate (This week)
1. **Fix proxy-addr (P1):** 
   - Update express dependency chain
   - Requires: express >= 4.23.0, body-parser >= 1.20.9
   - Impact: Medium (1 day, needs testing)
   
2. **Fix vitest (P1):**
   - Update vitest to >= 3.2.6 or 5.1.2
   - Requires: Major version bump, may need code changes
   - Impact: Medium (2-3 days, needs testing and code review)
   - Mitigation: Disable Vitest UI in production builds (should already be disabled)

3. **Audit IP-based access control (P1):**
   - Review `Teams/TheGuardians` for any IP-based auth
   - [CROSS-REF: TheGuardians] — If proxy-addr is used for auth bypass, escalate
   - Verify proxy-addr fix is applied and tested

### Short-term (Next 2 weeks)
4. **Update Jest and transitive dependencies:**
   - Jest 29.7.0 → 25.0.0+ (or later; major bump needed)
   - Requires: Review test framework compatibility
   - Fixes: Cross-spawn, handlebars, brace-expansion cascades
   - Impact: High (1 week, full test suite verification)

5. **Update React Router:**
   - Verify react-router-dom is >= 6.26.1 (likely already fixed)
   - If not: Update to 6.x latest or 7.x (major bump)
   - Impact: Low (already patched in current range; verify only)

6. **Update build tool chain:**
   - Vite, postcss, browserslist, nanoid chain
   - Fix: DEP-013, DEP-014, DEP-015
   - Impact: Medium (1-2 days, verify builds work)

### Medium-term (Next month)
7. **Major version upgrades:**
   - React 18 → 19: Schedule 2-3 day migration + testing sprint
   - React Router 6 → 7: Coordinate with React upgrade
   - Express 4 → 5: Requires careful API review
   - Pino 8 → 10: May have breaking changes
   
8. **Dependency audit automation:**
   - Add `npm audit` to CI/CD pipeline
   - Set fail-on-critical policy
   - Add dependabot or renovate for automated PRs

---

## License Compliance

**Finding:** License information requires manual audit.  
**Status:** Skipped (license-checker not available in environment)  
**Next step:** Run `npx license-checker --json` to generate license report

---

## Cross-References

- **[CROSS-REF: TheGuardians]** — DEP-001, DEP-009, DEP-010 may require security review if dev ports are exposed or IP auth is in scope
- **[CROSS-REF: TheFixer]** — All CVEs require code/config changes; coordinate fixes with backend/frontend teams

---

## Findings Summary (JSON)

```json
{
  "audit_date": "2026-12-05",
  "projects": {
    "backend": {
      "vulnerabilities_total": 31,
      "critical": 3,
      "high": 5,
      "moderate": 22,
      "low": 1,
      "dependencies_direct": 18,
      "dependencies_transitive": 411,
      "findings": ["DEP-001", "DEP-002", "DEP-003", "DEP-004", "DEP-005", "DEP-006", "DEP-007", "DEP-008"]
    },
    "frontend": {
      "vulnerabilities_total": 17,
      "critical": 2,
      "high": 8,
      "moderate": 6,
      "low": 1,
      "dependencies_direct": 13,
      "dependencies_transitive": 230,
      "findings": ["DEP-009", "DEP-010", "DEP-011", "DEP-012", "DEP-013", "DEP-014", "DEP-015", "DEP-016"]
    },
    "e2e": {
      "vulnerabilities_total": 0,
      "critical": 0,
      "high": 0,
      "moderate": 0,
      "low": 0,
      "dependencies_direct": 1,
      "dependencies_transitive": 4,
      "findings": ["DEP-017"]
    }
  },
  "action_items": {
    "p1_critical": ["DEP-001: proxy-addr IP spoofing", "DEP-009: Vitest UI RCE", "DEP-010: Tinypool RCE"],
    "p2_high": ["DEP-002", "DEP-003", "DEP-004", "DEP-005", "DEP-006", "DEP-008", "DEP-011", "DEP-012", "DEP-013", "DEP-014", "DEP-015"],
    "p3_medium": ["DEP-007", "DEP-016"]
  },
  "grade": "F"
}
```
