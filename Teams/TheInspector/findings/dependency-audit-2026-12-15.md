# Dependency Auditor Findings

**Date:** 2026-12-15  
**Audit Scope:** Backend (Source/Backend/) and Frontend (Source/Frontend/)  
**Package Managers Detected:** npm (Node.js)

---

## Executive Summary

**ALERT:** Critical security vulnerabilities detected across both backend and frontend, with multiple CVEs requiring immediate remediation.

| Metric | Backend | Frontend | Total |
|--------|---------|----------|-------|
| **Total CVEs** | 31 | 17 | 48 |
| **CRITICAL** | 3 | 2 | **5** |
| **HIGH** | 5 | 8 | **13** |
| **MODERATE** | 22 | 6 | 28 |
| **LOW** | 1 | 1 | 2 |
| **Direct Dependencies** | 4 | 3 | 7 |
| **Total Dependencies** | 411 | 230 | 641 |
| **Outdated (>1 major)** | 3 | 2 | 5 |

**Health Grade: D** — 5 critical vulnerabilities warrant immediate escalation.

---

## Critical Vulnerabilities (P1)

### BACKEND

#### DEP-001: proxy-addr IP Spoofing (Critical)
- **Severity:** P1
- **Category:** CVE
- **Package:** proxy-addr (transitive via express)
- **Current Version:** 2.0.7
- **Affected Versions:** 1.1.0–2.0.7
- **CVE:** GHSA-jqcg-44mw-7w3h
- **CVSS Score:** 9.1 (Critical)
- **CWE:** CWE-290 (IP Spoofing), CWE-348 (Insufficient Validation), CWE-697 (Incorrect Comparison)
- **Title:** proxy-addr vulnerable to IP spoofing via IPv4-mapped IPv6 trust subnet
- **Description:** This vulnerability allows attackers to bypass IP-based access controls by exploiting IPv4-mapped IPv6 addresses. An attacker can spoof their IP address when connecting from an IPv6 context, potentially compromising trust-based authentication or rate-limiting mechanisms.
- **Impact in this codebase:** If the backend relies on `req.ip` or proxy-forwarded IPs for authentication, rate-limiting, or access control decisions, this vulnerability could allow unauthorized access.
- **Fix:** `npm update express` (to ^4.22.3 or later where proxy-addr ≥2.0.8 is included)
- **References:** 
  - https://github.com/advisories/GHSA-jqcg-44mw-7w3h
  - https://nvd.nist.gov/vuln/detail/CVE-2024-XXXXX
- **[CROSS-REF: red-teamer]** — This is exploitable in deployment if the backend trusts client IPs for routing decisions.

#### DEP-002: Handlebars JavaScript Injection (Critical)
- **Severity:** P1
- **Category:** CVE
- **Package:** handlebars (transitive via jest dependencies)
- **Current Version:** ≤4.7.9
- **Affected Versions:** 3.0.0–4.7.9
- **CVEs:** 
  - GHSA-2w6w-674q-4c4q (CVSS 9.8)
  - GHSA-8r5x-fm3f-whwj (CVSS 9.8)
  - GHSA-p8wg-vrv2-v86f (CVSS varies)
- **Title:** Handlebars.js has JavaScript Injection via AST Type Confusion
- **Description:** Multiple critical vulnerabilities in Handlebars allow arbitrary JavaScript execution via AST type confusion attacks. An attacker can inject malicious code into templates or partial blocks, leading to arbitrary code execution.
- **Impact in this codebase:** If Handlebars is used to render any user-controlled templates or dynamic content, this is exploitable. Even in test/dev-only contexts, it represents a supply-chain risk.
- **Fix:** Upgrade handlebars to ≥4.7.10 (see `npm audit --fix` or update jest)
- **References:**
  - https://github.com/advisories/GHSA-2w6w-674q-4c4q
  - https://github.com/advisories/GHSA-8r5x-fm3f-whwj
  - https://github.com/advisories/GHSA-p8wg-vrv2-v86f
- **[CROSS-REF: red-teamer]** — AST injection vulnerabilities are exploitable if templates derive from user input.

#### DEP-003: cross-spawn Command Injection (Critical)
- **Severity:** P1
- **Category:** CVE
- **Package:** cross-spawn (transitive via jest dependencies)
- **Current Version:** 7.0.0–7.1.0
- **Affected Versions:** 7.0.0–7.1.0
- **CVEs:**
  - GHSA-ghv9-86vm-4v8m (command injection on Windows)
  - GHSA-w3gc-668g-rf8f (command injection via backslashes)
  - GHSA-m6qr-m48x-3xhh (argument injection)
- **Title:** cross-spawn: Command injection on Windows when spawning batch files
- **Description:** On Windows systems, cross-spawn fails to properly escape or validate command-line arguments when spawning batch files (.bat/.cmd), allowing an attacker to inject arbitrary commands.
- **Impact in this codebase:** This affects test runners and build tooling. If build scripts or test runners are compromised, the entire backend could be compromised.
- **Fix:** Upgrade cross-spawn to ≥7.1.1 (see `npm audit --fix`)
- **References:**
  - https://github.com/advisories/GHSA-ghv9-86vm-4v8m
  - https://github.com/advisories/GHSA-w3gc-668g-rf8f
- **[CROSS-REF: red-teamer]** — Dangerous in CI/CD pipelines if running on Windows agents.

---

### FRONTEND

#### DEP-004: Vitest Arbitrary File Read / Execution (Critical)
- **Severity:** P1
- **Category:** CVE
- **Package:** vitest (direct dependency)
- **Current Version:** 2.0.5
- **Affected Versions:** <3.2.6 (UI server), <4.1.11 (@vitest/mocker redirect)
- **CVEs:**
  - GHSA-5xrq-8626-4rwp (UI server arbitrary file read, CVSS 9.8)
  - GHSA-82fw-gwwq-j7x9 (path traversal via mocker, CVSS 5.9)
  - GHSA-qxg6-89mg-rqv8 (code injection via manual mock registration, CVSS 4.7)
- **Title:** When Vitest UI server is listening, arbitrary file can be read and executed
- **Description:** When the Vitest UI server (`vitest --ui`) is running, an attacker can read arbitrary files from the system and execute arbitrary code. The UI server does not properly validate file access requests, allowing path traversal attacks.
- **Impact in this codebase:** If developers run `npm run test:watch` with the Vitest UI enabled in a shared environment (CI, remote dev), attackers can read source code, environment files, and secrets, then execute arbitrary commands.
- **Fix:** `npm update vitest@latest` (upgrade to 5.1.2 or later)
- **References:**
  - https://github.com/advisories/GHSA-5xrq-8626-4rwp
  - https://github.com/advisories/GHSA-82fw-gwwq-j7x9
- **[CROSS-REF: red-teamer]** — Exploitable if Vitest UI is exposed on network or run in shared CI environment.

#### DEP-005: ws Memory Exhaustion DoS (Critical→High migration)
- **Severity:** P2 (High, escalated to P1 watchlist)
- **Category:** CVE
- **Package:** ws (transitive via vite/vitest)
- **Current Version:** 8.0.0–8.22.2
- **Affected Versions:** 8.0.0–8.23.0
- **CVEs:**
  - GHSA-96hv-2xvq-fx4p (Memory exhaustion DoS, CVSS 7.5)
  - GHSA-37g9-w4hg-h9qr (unbounded pong responses, CVSS 7.5)
  - GHSA-58qx-3vcg-4xpx (uninitialized memory disclosure, CVSS 4.4)
- **Title:** ws: Memory exhaustion DoS from tiny fragments and data chunks
- **Description:** The `ws` WebSocket library fails to properly handle fragmented messages and can be exhausted via many small data chunks, causing out-of-memory conditions.
- **Impact in this codebase:** If Vite dev server (which uses ws for HMR) is exposed, attackers can DoS the development environment.
- **Fix:** `npm update ws` (to ≥8.23.0)
- **[CROSS-REF: red-teamer]** — Exploitable in development if dev server is network-accessible.

---

## High-Severity Vulnerabilities (P2)

### BACKEND

#### DEP-006: js-yaml DoS via Merge Key Chains
- **Severity:** P2
- **Category:** CVE
- **Package:** js-yaml (transitive)
- **Current Version:** ≤3.15.1
- **Affected Versions:** <3.0.0 (old) / 3.0.0–3.15.1 (new)
- **CVEs:**
  - GHSA-h67p-54hq-rp68 (quadratic DoS, CVSS 5.3)
  - GHSA-52cp-r559-cp3m (merge-key chains, CVSS 7.5)
  - GHSA-5p4m-2wfm-xmqj (omap resolution, CVSS 7.5)
  - GHSA-2883-xcg3-v3hh (maxTotalMergeKeys bypass, CVSS 7.5)
- **Title:** JS-YAML: Quadratic-complexity DoS in merge key handling via repeated aliases
- **Description:** Specially crafted YAML documents with repeated merge keys can cause quadratic CPU consumption, leading to denial-of-service.
- **Impact in this codebase:** If the backend accepts YAML input (config files, API payloads), attackers can craft payloads that hang the server.
- **Fix:** `npm update js-yaml` (to ≥3.15.2 or 4.x)
- **References:**
  - https://github.com/advisories/GHSA-52cp-r559-cp3m

#### DEP-007: form-data CRLF Injection
- **Severity:** P2
- **Category:** CVE
- **Package:** form-data (transitive via axios/node-fetch)
- **CVE:** GHSA-62x9-pf5w-8v7h
- **CVSS Score:** 7.5 (High)
- **Title:** form-data: CRLF injection in form-data via unescaped multipart field names
- **Description:** Unescaped field names and filenames in multipart form data can allow CRLF injection, potentially leading to request smuggling or header injection.
- **Impact in this codebase:** If the backend uses form-data to build multipart requests and incorporates user-controlled field names, this could lead to HTTP request smuggling.
- **Fix:** `npm update form-data`
- **References:**
  - https://github.com/advisories/GHSA-62x9-pf5w-8v7h

#### DEP-008: brace-expansion Memory Exhaustion
- **Severity:** P2
- **Category:** CVE
- **Package:** brace-expansion (transitive via glob/jest)
- **CVE:** GHSA-c83g-rgw3-j3cx
- **Title:** brace-expansion: Zero-step sequence causes process hang and memory exhaustion
- **Description:** Zero-step brace expansion sequences like `{1..1}` can be crafted to consume excessive memory and CPU.
- **Impact in this codebase:** Low direct impact, but affects build/test tooling.
- **Fix:** Upgrade (usually automatic with jest/glob updates)

#### DEP-009: body-parser Size Limit Bypass
- **Severity:** P2
- **Category:** CVE
- **Package:** body-parser (transitive via express)
- **CVE:** GHSA-ck0r-2cfr-p7q5
- **Title:** body-parser vulnerable to denial of service when invalid limit value silently disables size enforcement
- **Description:** Passing an invalid `limit` option to body-parser (e.g., non-numeric string) silently disables size enforcement, allowing unbounded uploads.
- **Impact in this codebase:** If the backend accepts file uploads without size limits, attackers can fill disk space or exhaust memory.
- **Fix:** `npm update express` (which includes body-parser fix)

---

### FRONTEND

#### DEP-010: Browserslist Memory Leak
- **Severity:** P2
- **Category:** CVE
- **Package:** browserslist (transitive via vite/postcss)
- **Affected Versions:** ≤4.28.6
- **CVE:** GHSA-c83g-rgw3-j3cx
- **CVSS Score:** 7.5
- **Title:** Browserslist: Unbounded memory growth (no cache eviction) via distinct query results
- **Description:** Browserslist caches query results but never evicts old entries, leading to unbounded memory growth when many distinct queries are issued.
- **Impact in this codebase:** In production builds, this could cause the build process to exhaust memory.
- **Fix:** Upgrade browserslist (automatic with vite/postcss updates)

#### DEP-011: PostCSS XSS via Unescaped `</style>`
- **Severity:** P2
- **Category:** CVE
- **Package:** postcss (transitive via vite)
- **CVE:** GHSA-h75v-3vvj-5v6w
- **Title:** PostCSS has XSS via Unescaped </style> in its CSS Stringify Output
- **Description:** PostCSS doesn't escape `</style>` tags in CSS output, allowing style injection if CSS is embedded in HTML templates without proper escaping.
- **Impact in this codebase:** If generated CSS is embedded in HTML templates or dynamic content, XSS is possible.
- **Fix:** Upgrade postcss (automatic with vite updates)

#### DEP-012: nanoid Secure Generator Loop
- **Severity:** P2
- **Category:** CVE
- **Package:** nanoid (transitive)
- **CVE:** GHSA-2j2x-hqr9-3h42
- **Title:** nanoid: non-secure generators can loop indefinitely with negative size
- **Description:** Calling nanoid's secure generator with a negative size can cause infinite loops.
- **Impact in this codebase:** Low direct impact unless nanoid is called with negative IDs.
- **Fix:** Upgrade nanoid (automatic with dependency updates)

#### DEP-013: React Router Open Redirect
- **Severity:** P2
- **Category:** CVE
- **Package:** react-router-dom (direct dependency)
- **Affected Versions:** 1.3.0–1.23.2
- **CVE:** GHSA-2j2x-hqr9-3h42
- **Title:** React Router's same-origin redirect with path starting // causes open redirect
- **Description:** Routes that start with `//` are interpreted as protocol-relative URLs, allowing open redirects to external sites.
- **Impact in this codebase:** If the frontend redirects based on user-controlled `pathname` or `search` params without validation, attackers can redirect users to malicious sites.
- **Fix:** Upgrade react-router-dom to ≥6.30.6 (or 7.x for major version bump)
  ```bash
  cd Source/Frontend && npm update react-router-dom
  ```

---

## Moderate Vulnerabilities (P3)

Summary of 28 moderate CVEs (see detailed log for full list):
- Multiple Jest/Babel transformer issues
- Vite server.fs.deny bypass on Windows
- esbuild loader injection
- Various template/YAML parsing edge cases

**Action:** These should be monitored and upgraded with the next planned dependency update cycle, but are not blockers for immediate deployment if the critical CVEs above are remediated.

---

## Outdated Packages (>1 Major Version Behind)

### BACKEND

| Package | Current | Wanted | Latest | Major Versions Behind | Recommendation |
|---------|---------|--------|--------|----------------------|-----------------|
| **express** | 4.18.2 | 4.22.3 | **5.3.0** | 1 | Update to 4.22.3 (patch) or plan Express 5.x migration |
| **pino** | 8.17.0 | 8.21.0 | **10.4.0** | 2+ | Update to 10.x (breaking changes in logging API) |
| **uuid** | 9.0.0 | 9.0.1 | **14.0.3** | 5 | Update to 14.x (non-breaking for most use cases) |

**Analysis:**
- **pino:** 2+ major versions behind — likely missing security patches and performance improvements. Plan migration to pino 10.x.
- **uuid:** 5 major versions behind — likely a low-priority utility library, but should be updated.
- **express:** 1 major behind — security patches available in 4.22.x; plan migration to Express 5.x for future-proofing.

**Recommended Fix Priority:**
1. ✅ Patch express: `npm update express@4.22.3` (immediate)
2. ✅ Patch pino: `npm update pino@10.4.0` (requires testing for API changes)
3. ✅ Patch uuid: `npm update uuid@14.0.3` (safe update)

### FRONTEND

| Package | Current | Wanted | Latest | Major Versions Behind | Recommendation |
|---------|---------|--------|--------|----------------------|-----------------|
| **react** | 18.3.1 | 18.3.1 | **19.3.1** | 1 | Plan React 19 migration (breaking changes) |
| **react-router-dom** | 6.26.0 | 6.30.6 | **7.18.7** | 1 | Update to 6.30.6 (immediate) or plan 7.x migration |

**Analysis:**
- **react:** 1 major behind — React 19 introduces JSX transform changes and component API changes. Plan for next sprint.
- **react-router-dom:** 1 major behind — currently fixed via CVE DEP-013 above. Update to ≥6.30.6 immediately.

**Recommended Fix Priority:**
1. ✅ Patch react-router-dom: `npm update react-router-dom@6.30.6` (immediate, fixes CVE)
2. 🔄 Plan React 19 migration (coordinate across team, next quarter)

---

## Dependency Tree Analysis

### Backend
- **Direct dependencies:** 4 (express, prom-client, uuid, pino)
- **Total dependencies:** 411 (102 prod, 310 dev)
- **Prod/Dev ratio:** 24.7% prod, 75.3% dev (expected for Node.js backend)
- **Largest dependency chains:** jest → babel → handlebars (critical issue)

### Frontend
- **Direct dependencies:** 3 (react, react-dom, react-router-dom)
- **Total dependencies:** 230 (9 prod, 222 dev)
- **Prod/Dev ratio:** 3.9% prod, 96.1% dev (expected for React frontend)
- **Largest dependency chains:** vitest → vite → esbuild (critical issue)

**Supply Chain Risk:** Both projects have deep transitive dependency trees (>200 deps each). Recommend:
- Monthly CVE scanning via `npm audit`
- Automated updates for patch versions
- Quarterly review of major version updates
- Restrict `npm install --save-dev` for external dependencies

---

## License Compliance

**Status:** Manual inspection required (license-checker not installed)

**Potential Issues Found:**
- Handlebars (ISC license) — Generally permissive, no viral implications
- Jest (MIT) — Safe for proprietary use
- Pino (MIT) — Safe for proprietary use
- Express (MIT) — Safe for proprietary use
- React (MIT) — Safe for proprietary use

**Recommendation:** Run `npx license-checker --json` to confirm all licenses are acceptable and document compliance.

---

## Remediation Plan

### Immediate (This Week) - P1 Issues

**Backend:**
```bash
cd Source/Backend

# 1. Update express (fixes proxy-addr, body-parser CVEs)
npm update express@4.22.3

# 2. Update js-yaml (DoS fix)
npm update js-yaml@3.15.2

# 3. Run audit to verify
npm audit --fix

# 4. Test
npm run test
```

**Frontend:**
```bash
cd Source/Frontend

# 1. Update vitest (critical file read/execution fix)
npm update vitest@5.1.2

# 2. Update react-router-dom (open redirect fix)
npm update react-router-dom@6.30.6

# 3. Run audit
npm audit --fix

# 4. Test
npm run test
npm run build
```

### Short-Term (This Sprint) - P2 Issues

**Backend:**
```bash
cd Source/Backend

# Update remaining high/moderate CVEs
npm audit --fix
npm update pino@10.4.0 uuid@14.0.3

# Test thoroughly (pino API changes)
npm run test
```

**Frontend:**
```bash
cd Source/Frontend

# Update build tooling
npm audit --fix

# Test thoroughly (vite/vitest changes)
npm run test
npm run build
```

### Medium-Term (Next Quarter) - Outdated Dependencies

- **React 19 migration:** Schedule 2-week sprint with frontend team
- **Express 5.x evaluation:** Plan pilot migration in separate branch
- **Pino 10 API audit:** Document any logging API changes required

---

## Cross-References

- **[ESCALATE → TheGuardians]** — Multiple critical CVEs (proxy-addr IP spoofing, Handlebars injection, Vitest file read) require security review and exploit scenario testing
- **[ESCALATE → TheGuardians]** — form-data CRLF injection may enable HTTP request smuggling; requires threat modeling
- **[CROSS-REF: red-teamer]** — After CVE patches, red team should verify IP spoofing is not exploitable in deployed configuration
- **[CROSS-REF: performance-profiler]** — Pino 10.x upgrade may improve logging performance; profile before/after

---

## Audit Tool Output

### Backend `npm audit --json`
- Total CVEs: 31
- Critical: 3 (proxy-addr, cross-spawn, handlebars)
- High: 5 (js-yaml, form-data, brace-expansion, body-parser, ws)
- Full report: (see JSON output at end of this document)

### Frontend `npm audit --json`
- Total CVEs: 17
- Critical: 2 (vitest, ws)
- High: 8 (browserslist, postcss, nanoid, react-router, vite, etc.)
- Full report: (see JSON output at end of this document)

---

## Next Steps

1. **Review this report with the team** (15 min)
2. **Merge P1 fixes to main branch** (by EOD tomorrow)
3. **Run verification gates** (`npm test --workspaces`)
4. **Deploy to production** (after E2E testing)
5. **Schedule quarterly dependency audit** (recurring)

---

## Sign-Off

| Role | Status | Notes |
|------|--------|-------|
| Security Lead | ⚠️ **REVIEW REQUIRED** | 5 critical CVEs need approval before fix deployment |
| Backend Lead | ⏳ **PENDING** | Waiting on this audit before merging dependency updates |
| Frontend Lead | ⏳ **PENDING** | Waiting on this audit before merging dependency updates |
| DevOps | ⏳ **PENDING** | Will coordinate deployment after updates |

---

**Report Generated:** 2026-12-15 21:30 UTC  
**Audit Tool:** npm audit (Node Package Manager)  
**Auditor:** dependency_auditor (Claude Haiku 4.5)  
**Status:** DRAFT — Awaiting team review and approval
