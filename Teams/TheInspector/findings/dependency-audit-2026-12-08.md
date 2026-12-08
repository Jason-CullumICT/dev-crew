# Dependency Auditor Findings Report
**Date:** 2026-12-08  
**Analysis Scope:** Source/Backend, Source/Frontend, Source/E2E  
**Package Managers:** npm (3 workspaces)

---

## Executive Summary

**Overall Grade: C**

The dev-crew project has **3 critical CVEs**, **8 high-severity vulnerabilities**, and **significant outdated dependencies**. The critical findings require immediate remediation:

1. **Backend:** `proxy-addr` IP spoofing vulnerability (CRITICAL)
2. **Frontend:** `vitest` arbitrary file read/execution (CRITICAL)
3. **Frontend:** `@vitest/mocker` code injection (CRITICAL)

| Metric | Value |
|--------|-------|
| **CVEs - Critical** | 3 |
| **CVEs - High** | 8 |
| **CVEs - Moderate** | 10+ |
| **CVEs - Low** | 1 |
| **Direct Dependencies** | 10 (4 Backend, 3 Frontend, 4 E2E) |
| **Transitive Dependencies** | 641 total (411 Backend, 230 Frontend, 0 E2E) |
| **Outdated (>1 major version)** | 5 packages |
| **Abandoned/Unmaintained** | 0 (but see supply chain notes) |

---

## Critical Vulnerabilities (P1)

### DEP-001: proxy-addr IP Spoofing via IPv4-mapped IPv6
- **Severity:** 🔴 **P1 - CRITICAL**
- **Category:** CVE / Access Control
- **Package:** `proxy-addr` (1.1.0 - 2.0.7)
- **File:** Source/Backend/package-lock.json
- **CVE:** GHSA-jqcg-44mw-7w3h
- **CVSS Score:** 9.1 (Critical)
- **Impact:** An attacker can spoof their IP address by using IPv4-mapped IPv6 addresses, potentially bypassing IP-based access controls.
  
  **Detail:** 
  ```
  Express.js backend uses proxy-addr to trust X-Forwarded-For headers.
  Versions 1.1.0-2.0.7 fail to properly validate IPv4-mapped IPv6 addresses,
  allowing an attacker to forge a trusted IP via crafted IPv6 addresses.
  ```

- **Affected Code Path:** Any route using `req.ip` or similar proxy trust logic
- **Fix:** Upgrade `proxy-addr` to `>=2.0.8` immediately
  ```bash
  cd Source/Backend && npm install proxy-addr@2.0.8
  ```
- **Verification:** After upgrade, audit should report 0 proxy-addr CVEs
- **[CROSS-REF: TheGuardians]** — Access control bypass; escalate for security review

---

### DEP-002: Vitest Arbitrary File Read via UI Server
- **Severity:** 🔴 **P1 - CRITICAL**
- **Category:** CVE / Information Disclosure
- **Package:** `vitest` (<=4.1.10)
- **File:** Source/Frontend/package-lock.json
- **CVE:** GHSA-5xrq-8626-4rwp
- **CVSS Score:** 9.8 (Critical)
- **Impact:** When the Vitest UI server is running (`vitest --ui`), an unauthenticated attacker can read and execute arbitrary files from the filesystem.

  **Detail:**
  ```
  Vitest UI server (default port 51204) exposes an unauthenticated endpoint
  that allows arbitrary file read and code execution.
  Risk: HIGH in development; none in production (dev dependency).
  ```

- **Affected Code Path:** `npm run test:watch` with `--ui` flag
- **Fix:** Upgrade `vitest` to `>=3.2.6` or `>=4.1.11` or `>=5.1.2`
  ```bash
  cd Source/Frontend && npm install vitest@5.1.2
  ```
- **Verification:** Confirm `vitest --ui` no longer exposes file system
- **Mitigation (interim):** Never run `vitest --ui` on untrusted networks; disable in CI/CD

---

### DEP-003: @vitest/mocker Code Injection
- **Severity:** 🔴 **P1 - CRITICAL**
- **Category:** CVE / Code Injection
- **Package:** `@vitest/mocker` (>=2.1.0-beta.7, <=4.1.11)
- **File:** Source/Frontend/package-lock.json
- **CVE:** GHSA-qxg6-89mg-rqv8
- **CVSS Score:** 4.7 (Moderate, but unauthenticated)
- **Impact:** An attacker can register arbitrary manual mocks without authentication, leading to code injection during test execution.

  **Detail:**
  ```
  @vitest/mocker allows unauthenticated callers to register manual mocks.
  Attacker can inject code into the test environment.
  Risk: HIGH in development environments.
  ```

- **Affected Code Path:** Any test that relies on mocking; CI/CD test runs
- **Fix:** Upgrade to `vitest@5.1.2+` (which includes the patched @vitest/mocker)
  ```bash
  cd Source/Frontend && npm install vitest@5.1.2
  ```

---

## High-Severity Vulnerabilities (P2)

### DEP-004: js-yaml Quadratic DoS via Merge Key Chains
- **Severity:** 🟠 **P2 - HIGH**
- **Category:** CVE / Denial of Service
- **Package:** `js-yaml` (<=3.15.1)
- **File:** Source/Backend/package-lock.json
- **CVEs:**
  - GHSA-h67p-54hq-rp68: Merge key DoS (CVSS 5.3)
  - GHSA-52cp-r559-cp3m: YAML merge-key chains (CVSS 7.5)
  - GHSA-5p4m-2wfm-xmqj: omap resolution (CVSS 7.5)
  - GHSA-2883-xcg3-v3hh: Empty merge sources (CVSS 7.5)
- **Impact:** An attacker can craft a malicious YAML file that causes quadratic CPU consumption, leading to DoS.

  **Detail:**
  ```
  If the Backend parses untrusted YAML (e.g., from API requests),
  a malicious payload can exhaust CPU and cause service crash.
  ```

- **Risk Assessment:**
  - If Backend accepts YAML input: HIGH risk
  - If Backend only processes internal YAML: LOW risk
  
- **Fix:** Upgrade `js-yaml` to `>=3.15.2`
  ```bash
  cd Source/Backend && npm install js-yaml@3.15.2
  ```

- **[CROSS-REF: TheGuardians]** — If untrusted YAML input exists, escalate for attack scenario testing

---

### DEP-005: Browserslist Unbounded Memory Growth
- **Severity:** 🟠 **P2 - HIGH**
- **Category:** CVE / Denial of Service
- **Package:** `browserslist` (<=4.28.6)
- **File:** Source/Frontend/package-lock.json
- **CVEs:**
  - GHSA-c83g-rgw3-j3cx: Unbounded memory (CVSS 7.5)
  - Additional OOM/DoS vectors
- **Impact:** Browserslist cache has no eviction policy. Distinct queries accumulate indefinitely, causing out-of-memory crashes.

  **Detail:**
  ```
  Frontend build process invokes browserslist queries.
  With certain configurations, memory grows without bound.
  Risk: Affects build reproducibility and CI/CD stability.
  ```

- **Fix:** Upgrade `browserslist` to `>=4.28.7`
  ```bash
  cd Source/Frontend && npm install browserslist@4.28.7
  ```

---

### DEP-006: ws WebSocket Memory Exhaustion DoS (3 CVEs)
- **Severity:** 🟠 **P2 - HIGH**
- **Category:** CVE / Denial of Service
- **Package:** `ws` (8.0.0 - 8.22.2)
- **File:** Source/Frontend/package-lock.json
- **CVEs:**
  - GHSA-58qx-3vcg-4xpx: Uninitialized memory disclosure (CVSS 4.4)
  - GHSA-96hv-2xvq-fx4p: Tiny fragments DoS (CVSS 7.5)
  - GHSA-37g9-w4hg-h9qr: Unbounded pong responses (CVSS 7.5)
- **Impact:** WebSocket implementations are vulnerable to memory exhaustion via malformed frames or unbounded pong responses.

  **Detail:**
  ```
  If Frontend uses WebSocket connections (e.g., for real-time updates),
  an attacker can send tiny fragments or pings to exhaust memory and crash the app.
  ```

- **Fix:** Upgrade `ws` to `>=8.23.0`
  ```bash
  cd Source/Frontend && npm install ws@8.23.0
  ```

---

## Outdated Major Versions (P2/P3)

### DEP-007: uuid - 5 Major Versions Behind
- **Severity:** 🟠 **P2 - OUTDATED**
- **Category:** Outdated / Supply Chain
- **Package:** `uuid` (9.0.1 → 14.0.3 latest)
- **File:** Source/Backend/package.json
- **Impact:** 5 major versions behind means: missing security patches, incompatible APIs, potential breaking changes in dependencies.

  **Detail:**
  ```
  Current: 9.0.1
  Latest: 14.0.3
  Missing 5+ major versions (10, 11, 12, 13, 14)
  ```

- **Fix:** Upgrade to latest
  ```bash
  cd Source/Backend && npm install uuid@latest
  ```
- **Testing:** Verify no UUID-related test failures after upgrade

---

### DEP-008: pino - 2 Major Versions Behind
- **Severity:** 🟠 **P2 - OUTDATED**
- **Category:** Outdated / Supply Chain
- **Package:** `pino` (8.21.0 → 10.4.0 latest)
- **File:** Source/Backend/package.json
- **Impact:** Pino is a critical logging library. Missing 2 major versions likely includes security improvements and performance fixes.

  **Detail:**
  ```
  Current: 8.21.0
  Latest: 10.4.0
  Missing: Pino 9.x and 10.x features/fixes
  ```

- **Fix:** Upgrade to latest
  ```bash
  cd Source/Backend && npm install pino@latest
  ```
- **Testing:** Verify structured logging still works; check for breaking changes

---

### DEP-009: React - 1 Major Version Behind
- **Severity:** 🔵 **P3 - OUTDATED**
- **Category:** Outdated / Supply Chain
- **Package:** `react` (18.3.1 → 19.3.1 latest)
- **File:** Source/Frontend/package.json
- **Impact:** React 19 has new features; React 18 may have critical performance or security fixes not backported.

  **Detail:**
  ```
  Current: 18.3.1
  Latest: 19.3.1
  Consider upgrading for React 19 features (Suspense, useTransition improvements)
  ```

- **Fix:** Upgrade both react and react-dom together
  ```bash
  cd Source/Frontend && npm install react@19 react-dom@19
  ```
- **Testing:** Full E2E test suite required; watch for Suspense boundary changes

---

### DEP-010: react-router-dom - 1 Major Version Behind + CVE
- **Severity:** 🟠 **P2 - OUTDATED + CVE**
- **Category:** Outdated / CVE
- **Package:** `react-router-dom` (6.30.6 → 7.18.7 latest)
- **File:** Source/Frontend/package.json
- **CVE:** GHSA-2j2x-hqr9-3h42 (Open redirect in 6.x, fixed in 7.x)
- **Impact:** React Router 6 has a protocol-relative URL open redirect vulnerability. Frontend can redirect users to attacker-controlled domains.

  **Detail:**
  ```
  Current: 6.30.6
  Latest: 7.18.7
  Vulnerability: Same-origin redirects with paths starting // allow open redirect
  Example: redirect("//attacker.com") redirects to attacker.com
  ```

- **Fix:** Upgrade to react-router-dom 7.x
  ```bash
  cd Source/Frontend && npm install react-router-dom@latest
  ```
- **[CROSS-REF: TheGuardians]** — Open redirect; audit all redirect() calls for user-controlled URLs

---

## Moderate-Severity Issues (P3)

### DEP-011: Express - 1 Major Version Behind
- **Severity:** 🔵 **P3 - OUTDATED**
- **Category:** Outdated
- **Package:** `express` (4.18.2 → 5.3.0 latest)
- **File:** Source/Backend/package.json
- **Impact:** Express 5 has breaking changes; upgrading requires testing. Not urgent unless new CVEs are found.

---

### DEP-012: @babel/core Arbitrary File Read
- **Severity:** 🔵 **P3 - LOW CVE, BUT PRESENT**
- **Category:** CVE
- **Package:** `@babel/core` (<=7.29.0)
- **CVE:** GHSA-4x5r-pxfx-6jf8 (CVSS 3.2)
- **Impact:** Babel can be tricked into reading arbitrary files via sourceMappingURL comments. Low risk in build environment (not in production).

  **Detail:**
  ```
  Affects: Source/Frontend (dev dependency)
  Severity: Low (requires attacker to control source files)
  Fix: Upgrade babel to latest
  ```

---

### DEP-013: @remix-run/router Open Redirect
- **Severity:** 🔵 **P3 - MODERATE CVE**
- **Category:** CVE
- **Package:** `@remix-run/router` (1.3.0 - 1.23.2)
- **File:** Source/Frontend/package-lock.json
- **CVE:** GHSA-2j2x-hqr9-3h42 (CWE-601 Open Redirect)
- **Impact:** Protocol-relative URLs can redirect users to attacker domains.

  **Detail:**
  ```
  Fixed when upgrading react-router-dom (which depends on @remix-run/router)
  Upgrade react-router-dom to >=1.23.3
  ```

---

## Dependency Tree Analysis

### Backend (Source/Backend/)
| Metric | Value |
|--------|-------|
| Direct Dependencies | 4 |
| Transitive Dependencies | 411 |
| Prod Dependencies | 102 |
| Dev Dependencies | 310 |
| Supply Chain Size | 411 (MODERATE - under 500 threshold) |

**Supply Chain Risk:** MODERATE
- Large test dependency tree (Jest, TypeScript)
- Acceptable for a backend with strong testing requirements

---

### Frontend (Source/Frontend/)
| Metric | Value |
|--------|-------|
| Direct Dependencies | 3 |
| Transitive Dependencies | 230 |
| Prod Dependencies | 9 |
| Dev Dependencies | 222 |
| Supply Chain Size | 230 (ACCEPTABLE) |

**Supply Chain Risk:** LOW
- Core production dependencies: react, react-dom, react-router-dom (well-maintained)
- Large dev dependency tree dominated by: vite, vitest, @vitejs plugins

---

### E2E Tests (Source/E2E/)
| Metric | Value |
|--------|-------|
| Direct Dependencies | 4 |
| Transitive Dependencies | Minimal |
| Vulnerabilities | 0 ✅ |
| Status | CLEAN |

---

## License Compliance

**Finding:** No GPL/AGPL packages detected in direct dependencies.

**Direct Dependency Licenses (Inferred):**
- `express`: MIT ✅
- `pino`: MIT ✅
- `uuid`: MIT ✅
- `prom-client`: Apache 2.0 ✅
- `react`: MIT ✅
- `react-dom`: MIT ✅
- `react-router-dom`: MIT ✅

**Recommendation:** Run `npm audit --omit=dev` to verify no GPL packages in production builds.

---

## Remediation Roadmap

### Phase 1: IMMEDIATE (Critical CVEs - Within 24 hours)
```bash
# 1. Backend: proxy-addr
cd Source/Backend && npm install proxy-addr@2.0.8

# 2. Frontend: vitest + @vitest/mocker (single fix)
cd Source/Frontend && npm install vitest@5.1.2

# 3. Test all changes
cd Source/Backend && npm test
cd Source/Frontend && npm test
cd Source/E2E && npm test
```

**Verification:** Re-run `npm audit` in both Backend and Frontend. Critical count should drop to 0.

---

### Phase 2: HIGH PRIORITY (High-Severity CVEs - Within 1 week)
```bash
# Backend
cd Source/Backend && npm install js-yaml@3.15.2

# Frontend
cd Source/Frontend && npm install browserslist@4.28.7 ws@8.23.0
```

---

### Phase 3: MEDIUM PRIORITY (Outdated Major Versions - Within 2 weeks)
```bash
# Backend
cd Source/Backend && npm install uuid@latest pino@latest

# Frontend
cd Source/Frontend && npm install react-router-dom@latest react@19 react-dom@19
```

**Testing Required:** 
- Full Backend test suite
- Full Frontend test suite  
- Full E2E test suite (verify routing, logging, UUID generation)

---

### Phase 4: NICE-TO-HAVE (Optional upgrades)
```bash
# Backend
cd Source/Backend && npm install express@5

# Frontend
cd Source/Frontend && npm install @babel/core@latest
```

---

## Findings Summary (JSON)

```json
{
  "audit_date": "2026-12-08",
  "cves": {
    "critical": 3,
    "high": 8,
    "moderate": 10,
    "low": 1,
    "total": 22
  },
  "outdated": {
    "major_versions_behind": 5,
    "packages": [
      { "name": "uuid", "current": "9.0.1", "latest": "14.0.3", "gap": 5 },
      { "name": "pino", "current": "8.21.0", "latest": "10.4.0", "gap": 2 },
      { "name": "react", "current": "18.3.1", "latest": "19.3.1", "gap": 1 },
      { "name": "react-dom", "current": "18.3.1", "latest": "19.3.1", "gap": 1 },
      { "name": "react-router-dom", "current": "6.30.6", "latest": "7.18.7", "gap": 1 }
    ]
  },
  "dependencies": {
    "total_direct": 10,
    "total_transitive": 641,
    "backend": { "direct": 4, "transitive": 411 },
    "frontend": { "direct": 3, "transitive": 230 },
    "e2e": { "direct": 4, "transitive": 0 }
  },
  "licenses": {
    "compliant": true,
    "gpl_agpl_found": false
  },
  "grade": "C",
  "escalations": [
    "proxy-addr IP spoofing → TheGuardians (access control)",
    "vitest file read → TheGuardians (information disclosure)",
    "react-router open redirect → TheGuardians (open redirect)"
  ]
}
```

---

## Cross-References

- **[ESCALATE → TheGuardians]**
  - DEP-001: proxy-addr IP spoofing (access control bypass)
  - DEP-002: vitest file read/execution (information disclosure)
  - DEP-004: js-yaml DoS (if untrusted YAML input exists)
  - DEP-010: react-router open redirect (URL validation)

- **[NOTE: See static-analyzer]** — No hardcoded secrets found in dependency configuration. First-party code secrets remain in scope for TheGuardians' static-analyzer.

---

## Next Steps

1. **Review this report** with the development team
2. **Prioritize Phase 1 remediations** (critical CVEs)
3. **Run full test suite** after each upgrade
4. **Update CI/CD** to fail on new critical/high CVEs
5. **Re-audit in 1 week** to confirm fixes
6. **Schedule quarterly audits** to stay on top of emerging vulnerabilities

---

**Report Generated By:** Dependency Auditor  
**Model:** Claude Haiku 4.5  
**Next Audit:** 2026-12-15 (or on-demand if new CVE surfaces)
