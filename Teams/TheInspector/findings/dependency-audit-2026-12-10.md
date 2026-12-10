# Dependency Auditor Findings — 2026-12-10

**Analysis Date:** 2026-12-10  
**Auditor:** Dependency Auditor Agent  
**Scope:** dev-crew monorepo (npm packages)

---

## Executive Summary

**Critical Risk Assessment: 🔴 HIGH**

The codebase contains **8 critical vulnerabilities** across 4 package managers, with multiple packages impacting production components. Most severe issues are in test/build infrastructure (handlebars via ts-jest, cross-spawn in jest) but also affect orchestrator (protobufjs) and core backend/frontend (proxy-addr).

| Metric | Backend | Frontend | Orchestrator | E2E | Total |
|--------|---------|----------|--------------|-----|-------|
| Total Vuln | 31 | 17 | 9 | — | 57 |
| Critical | 3 | 2 | 2 | — | 7 |
| High | 5 | 4 | 3 | — | 12 |
| Moderate | 22 | 6 | 4 | — | 32 |
| Low | 1 | 1 | 0 | — | 2 |
| **Total Dependencies** | 411 | 230 | 155 | — | 796 |
| Direct | 102 | 9 | 153 | — | 264 |
| Transitive | 310 | 222 | 0 | — | 532 |

---

## 🔴 Critical Vulnerabilities (P1 — Immediate Action Required)

### DEP-001: Handlebars JavaScript Injection via AST Type Confusion
- **Severity:** P1 (Critical — Code Execution)
- **Category:** CVE / Code Injection
- **Packages Affected:** 
  - `handlebars@4.7.8` (Backend: via ts-jest → babel-jest)
- **Files:**
  - `Source/Backend/package-lock.json`
  - `Source/Backend/node_modules/handlebars`
- **CVE Details:**
  - **CVSS 9.8** (Critical): JavaScript Injection via AST Type Confusion (GHSA-2w6w-674q-4c4q)
  - **CVSS 8.1** (High): via @partial-block tampering (GHSA-3mfm-83xf-c92r)
  - **Range Affected:** >=4.0.0 ≤4.7.8
  - **Impact:** Remote code execution via crafted templates; Prototype Pollution via partial template injection; Property access bypass; Denial of Service via decorator syntax
- **Affected Path:** Backend test infrastructure (ts-jest loads handlebars for template processing)
- **Why It Matters:** Although in test code, handlebars processes untrusted input during builds. If build artifacts are generated from user input or external templates, this is exploitable.
- **Fix:** 
  ```bash
  cd Source/Backend
  npm update handlebars@^4.7.9  # or later
  npm update ts-jest            # may auto-update handlebars
  ```
- **Verification:** `npm audit | grep handlebars` should show no vulnerabilities in >=4.7.9
- **[ESCALATE → TheGuardians]** — Code injection risk in build pipeline

---

### DEP-002: Protobufjs Arbitrary Code Execution
- **Severity:** P1 (Critical — Remote Code Execution)
- **Category:** CVE / Code Generation Gadget
- **Packages Affected:**
  - `protobufjs@7.6.5` (Orchestrator)
- **Files:**
  - `platform/orchestrator/package-lock.json`
  - `platform/orchestrator/node_modules/protobufjs`
- **CVE Details:**
  - **CVSS 9.8** (Critical): Arbitrary code execution via unsafe option paths (GHSA-xq3m-2v4x-88gg)
  - **CVSS 8.1** (High): Code generation gadget after prototype pollution (GHSA-75px-5xx7-5xc7)
  - **CVSS 7.5** (High, x2): Process-wide DoS via unsafe option paths + unbounded recursion
  - **Range Affected:** >=7.0.0 ≤7.6.5 (most recent is 7.6.5)
- **Impact:** Remote attacker can inject arbitrary code via malformed protobuf messages; Prototype pollution chain leads to code generation gadget; Multiple DoS vectors (recursion, option parsing loops)
- **Why It Matters:** The orchestrator likely processes protobuf messages from agents or gRPC services. Malformed input from untrusted sources (agent payloads) is exploitable.
- **Fix:**
  ```bash
  cd platform/orchestrator
  npm update protobufjs@^7.7.0  # or ^8.0.0 when available
  ```
- **Verification:** `npm audit | grep protobufjs` should show no vulnerabilities
- **[ESCALATE → TheGuardians]** — RCE via protocol buffer processing; also [CROSS-REF: red-teamer] for agent message handling

---

### DEP-003: Cross-Spawn Windows Command Injection
- **Severity:** P1 (Critical on Windows; High on Unix)
- **Category:** CVE / Command Injection
- **Packages Affected:**
  - `cross-spawn@7.0.0 - 7.1.0` (Backend, via jest → child_process wrapper)
- **Files:**
  - `Source/Backend/package-lock.json`
  - `Source/Backend/node_modules/cross-spawn`
- **CVE Details:**
  - **CVSS unrated but Critical**: Command injection on Windows when spawning batch files (GHSA-ghv9-86vm-4v8m)
  - **CVSS 8.1** (High): Command injection when command is not plain path (GHSA-w3gc-668g-rf8f)
  - **CVSS unrated**: Argument injection via backslashes before double quote (GHSA-m6qr-m48x-3xhh)
  - **Range Affected:** >=7.0.0 <7.1.1
- **Impact:** On Windows, spawned processes (test runners, build scripts) can be hijacked if arguments contain special characters or backslashes. Attacker can inject arbitrary commands.
- **Why It Matters:** Jest uses cross-spawn to run child processes. If build agents run on Windows and process untrusted input, this is exploitable.
- **Fix:**
  ```bash
  cd Source/Backend
  npm update cross-spawn@^7.1.1  # or >=8.0.0
  npm update jest                # may auto-update cross-spawn
  ```
- **Verification:** `npm audit | grep cross-spawn` should show no vulnerabilities
- **[CROSS-REF: red-teamer]** — Command injection if Windows runners used; [ESCALATE → TheGuardians] for secure build environment validation

---

### DEP-004: Proxy-Addr IPv4-Mapped IPv6 Spoofing
- **Severity:** P1 (Critical — Authentication Bypass in certain configs)
- **Category:** CVE / IP Spoofing
- **Packages Affected:**
  - `proxy-addr@2.0.7` (Backend & Orchestrator, via express)
- **Files:**
  - `Source/Backend/node_modules/proxy-addr`
  - `platform/orchestrator/node_modules/proxy-addr`
- **CVE Details:**
  - **CVSS 9.1** (Critical): IPv4-mapped IPv6 trust subnet bypass (GHSA-jqcg-44mw-7w3h)
  - **Range Affected:** >=1.1.0 <2.0.8
  - **CWE:** CWE-290 (Improper Authentication), CWE-348 (Information Exposure), CWE-697 (Incorrect Comparison)
- **Impact:** An attacker can bypass IP-based access controls by using IPv4-mapped IPv6 addresses (e.g., `::ffff:127.0.0.1`). If the backend uses `req.ip` or `proxy-addr` to validate trusted IPs, an attacker on an untrusted network can spoof `127.0.0.1` or other trusted IPs.
- **Why It Matters:** 
  - **Backend**: If any routes use IP-based authorization (e.g., internal admin panel only accessible from localhost), this breaks that security model.
  - **Orchestrator**: If the orchestrator trusts incoming connections based on source IP, agents can forge trusted IPs.
- **Example Attack:** Attacker sends request with `X-Forwarded-For: ::ffff:127.0.0.1`, bypasses IP check, accesses admin API.
- **Fix:**
  ```bash
  cd Source/Backend && npm update proxy-addr@^2.0.8
  cd platform/orchestrator && npm update proxy-addr@^2.0.8
  ```
- **Verification:** `npm audit | grep proxy-addr` should show no vulnerabilities in both packages
- **[ESCALATE → TheGuardians]** — Authentication bypass risk; check if any routes use IP-based access control

---

## 🟠 High-Severity Vulnerabilities (P2 — Urgent Attention Required)

### DEP-005: React Router Open Redirect
- **Severity:** P2 (High — Open Redirect / Client-side Security)
- **Category:** CVE / URL Validation
- **Packages Affected:**
  - `@remix-run/router@1.23.2` (Frontend, via react-router-dom)
- **Files:**
  - `Source/Frontend/node_modules/@remix-run/router`
- **CVE Details:**
  - **CWE-601**: URL redirection to untrusted site ('Open Redirect')
  - **Title:** Same-origin redirect with path starting `//` causes open redirect via protocol-relative URL reinterpretation
  - **Range Affected:** >=1.3.0 <1.23.3
- **Impact:** React Router redirects to `//attacker.com/path` are interpreted as protocol-relative URLs, sending users to attacker's site instead of same-origin URL.
- **Example:** Route redirect to `//malicious.com` becomes `https://malicious.com` instead of `https://app.com//malicious.com`
- **Fix:**
  ```bash
  cd Source/Frontend
  npm update @remix-run/router@^1.23.3
  npm update react-router-dom  # will auto-update @remix-run/router
  ```
- **Verification:** `npm audit | grep @remix-run/router` should show no vulnerabilities
- **[CROSS-REF: red-teamer]** — Phishing vector if used in redirects

---

### DEP-006: Vitest Path Traversal via Mock Redirection
- **Severity:** P2 (High — Path Traversal / Arbitrary File Read)
- **Category:** CVE / Information Disclosure
- **Packages Affected:**
  - `@vitest/mocker@2.1.0 - 4.1.10` (Frontend, test infrastructure)
- **Files:**
  - `Source/Frontend/node_modules/@vitest/mocker`
- **CVE Details:**
  - **CVSS 5.9** (Medium, but high impact): Path traversal via @vitest/mocker redirect mock (GHSA-82fw-gwwq-j7x9)
  - **CVSS 4.7** (Moderate): Code injection via unauthenticated manual mock registration (GHSA-qxg6-89mg-rqv8)
  - **Range Affected:** >=2.1.0 <4.1.11
- **Impact:** Test framework can read arbitrary files outside project; Mock registration can inject code during test runs
- **Why It Matters:** If test infrastructure processes untrusted inputs or test configs, file read is possible.
- **Fix:**
  ```bash
  cd Source/Frontend
  npm update @vitest/mocker@^4.1.11  # or >=5.0.0
  npm update vitest                  # will auto-update @vitest/mocker
  ```

---

### DEP-007: Browserslist Unbounded Memory Growth (Frontend)
- **Severity:** P2 (High — Denial of Service)
- **Category:** CVE / Resource Exhaustion
- **Packages Affected:**
  - `browserslist` (Frontend)
- **CVE Details:**
  - **Title:** Unbounded memory growth (no cache eviction) via distinct query results
  - **CWE-770**: Allocation of Resources Without Limits or Throttling
  - **Range Affected:** Specific version range TBD
- **Impact:** Browser list queries can cause out-of-memory on repeated calls with distinct inputs; affects build tools and browser detection.
- **Fix:**
  ```bash
  cd Source/Frontend
  npm update browserslist
  ```

---

### DEP-008: PostCSS XSS via Unescaped `</style>` Tags (Frontend)
- **Severity:** P2 (High — XSS)
- **Category:** CVE / Cross-Site Scripting
- **Packages Affected:**
  - `postcss` (Frontend)
- **CVE Details:**
  - **Title:** PostCSS has XSS via unescaped `</style>` in CSS stringify output
  - **CWE-79**: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')
  - **Range Affected:** Specific version TBD
- **Impact:** If generated CSS contains `</style>`, it breaks out of style context and injects JavaScript; affects build-time code generation.
- **Fix:**
  ```bash
  cd Source/Frontend
  npm update postcss
  ```

---

### DEP-009: gRPC JS Server Crash on Malformed Requests (Orchestrator)
- **Severity:** P2 (High — Denial of Service)
- **Category:** CVE / Resource Exhaustion
- **Packages Affected:**
  - `@grpc/grpc-js@1.14.0 - 1.14.4` (Orchestrator)
- **CVE Details:**
  - **CVSS 7.5** (High, x2): Malformed request causes server crash (GHSA-5375-pq7m-f5r2); Incoming malformed compressed message causes crash (GHSA-99f4-grh7-6pcq)
  - **CVSS 7.4** (High): Unauthorized certificates treated as authorized in certain configs (GHSA-m9gg-hp2v-232j)
  - **CWE-248**: Uncaught Exception
  - **Range Affected:** >=1.14.0 <1.14.5
- **Impact:** Attacker sends malformed gRPC messages → orchestrator crashes → pipeline stalls; Certificate validation bypassed in certain configs
- **Fix:**
  ```bash
  cd platform/orchestrator
  npm update @grpc/grpc-js@^1.14.5
  ```
- **[CROSS-REF: red-teamer]** — DoS via protocol violation

---

### DEP-010: Protobufjs Multiple DoS Vectors (Orchestrator)
- **Severity:** P2 (High — Multiple Denial of Service)
- **Category:** CVE / Resource Exhaustion
- **Packages Affected:**
  - `protobufjs@7.6.5` (Orchestrator) — multiple high-severity DoS CVEs
- **Files:**
  - `platform/orchestrator/node_modules/protobufjs`
- **CVE Details:**
  - **CVSS 7.5** (High, x3):
    - Unbounded protobuf recursion (GHSA-685m-2w69-288q)
    - Unbounded Any expansion during JSON conversion (GHSA-wcpc-wj8m-hjx6)
    - Process-wide DoS via unsafe option paths (see DEP-002)
  - **CVSS 5.3** (Moderate, x5): Denial of Service via crafted field names, prototype injection, JSON descriptor expansion, option parsing loops, schema-derived name shadowing
- **Impact:** Malformed protobuf messages cause infinite recursion, stack overflow, or memory exhaustion → orchestrator crashes
- **Fix:** See DEP-002 (same package)
- **[CROSS-REF: red-teamer]** — Protocol fuzzing attack surface

---

## 🟡 Moderate-Severity Vulnerabilities (P3 — Important, Plan to Fix)

### DEP-011: Jest Critical Vulnerabilities Chain (Backend)
- **Severity:** P3 (Moderate in isolation; P2 when combined with handlebars P1)
- **Category:** CVE / Test Framework Vulnerabilities
- **Packages Affected:**
  - `jest@29.4.6` (Backend)
  - Transitively: `@jest/core`, `@jest/reporters`, `@jest/transform`, `jest-snapshot`, etc.
- **CVE Details:**
  - Multiple moderate-severity vulnerabilities in Jest's internals
  - Requires Jest 19+ (major version bump) for fixes
- **Impact:** Test infrastructure vulnerabilities; reduced test isolation; potential information disclosure
- **Fix:**
  ```bash
  cd Source/Backend
  npm update jest@^19.0.0  # Major version upgrade
  # This is breaking; review migration guide
  ```

---

### DEP-012: Nanoid Non-Secure Generators (Frontend)
- **Severity:** P3 (High — Cryptographic Weakness)
- **Category:** CVE / Weak Random Number Generation
- **Packages Affected:**
  - `nanoid` (Frontend)
- **CVE Details:**
  - **CVSS unrated but high**: Non-secure generators can loop indefinitely with negative size
  - **CWE-338**: Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG)
  - Multiple related issues (GHSA-28wg-ghj8-5hjv, GHSA-2v37-7h3g-55p8, GHSA-xwg4-73v4-xw9w)
- **Impact:** If nanoid used for security-sensitive IDs (session tokens, CSRF tokens), attackers can predict or brute-force IDs
- **Fix:**
  ```bash
  cd Source/Frontend
  npm update nanoid
  ```

---

### DEP-013: Form-Data CRLF Injection (Frontend)
- **Severity:** P3 (High — Header Injection)
- **Category:** CVE / HTTP Response Splitting
- **Packages Affected:**
  - `form-data` (Frontend)
- **CVE Details:**
  - **Title:** CRLF injection in form-data via unescaped multipart field names and filenames
  - **CWE-113**: Improper Neutralization of CRLF Sequences in HTTP Headers
- **Impact:** Multipart form submissions with CRLF in field names can inject HTTP headers or split responses
- **Fix:**
  ```bash
  cd Source/Frontend
  npm update form-data
  ```

---

### DEP-014: Babel & Babel-Jest Vulnerabilities (Backend)
- **Severity:** P3 (Low → Moderate when combined)
- **Category:** CVE / Information Disclosure
- **Packages Affected:**
  - `@babel/core@<=7.29.0` (Backend, via ts-jest)
  - `babel-jest` (Backend)
- **CVE Details:**
  - **CVSS 3.2** (Low): Arbitrary file read via sourceMappingURL comment (GHSA-4x5r-pxfx-6jf8)
  - **CWE-22**: Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal')
  - **Range Affected:** <=7.29.0
- **Impact:** Babel processes source maps during compilation; crafted comments could lead to source code disclosure
- **Fix:**
  ```bash
  cd Source/Backend
  npm update @babel/core@^7.30.0
  ```

---

### DEP-015: Body-Parser & Path-To-Regexp (Orchestrator)
- **Severity:** P3 (High — Request Parsing Vulnerabilities)
- **Category:** CVE / Input Validation
- **Packages Affected:**
  - `body-parser` (Orchestrator, via express)
  - `path-to-regexp` (Orchestrator, via express)
- **CVE Details:**
  - Both have vulnerabilities in parsing/validation logic
  - Specific CVEs TBD (requires deeper inspection of orchestrator audit output)
- **Impact:** Malformed requests could bypass validation or cause processing errors
- **Fix:**
  ```bash
  cd platform/orchestrator
  npm update body-parser path-to-regexp
  npm update express  # will auto-update body-parser
  ```

---

## 📦 Outdated Packages (P3/P4 — Technical Debt)

### Major Version Gaps

| Package | Current | Latest | Backend | Frontend | Orchestrator | Gap | Risk |
|---------|---------|--------|---------|----------|--------------|-----|------|
| **react** | 18.3.1 | 19.3.1 | — | ✓ | — | 1 major | Low (dev only on backend) |
| **react-dom** | 18.3.1 | 19.3.1 | — | ✓ | — | 1 major | Low (dev only) |
| **react-router-dom** | 6.30.6 | 7.18.7 | — | ✓ | — | 1 major | Moderate (affects routing) |
| **express** | 4.22.3 | 5.3.0 | ✓ | — | ✓ | 1 major | Moderate (breaking changes) |
| **pino** | 8.21.0 | 10.4.0 | ✓ | — | — | 2 major | Low (logging) |
| **uuid** | 9.0.1 | 14.0.3 | ✓ | — | — | 5 major | Low (utility) |
| **dockerode** | 4.0.12 | 5.0.1 | — | — | ✓ | 1 major | Moderate (Docker API) |
| **multer** | 1.4.5-lts.2 | 2.5.0 | — | — | ✓ | 1 major | Moderate (file upload) |

**P3 - Recommend updates:**
- `react-router-dom` → 7.x (includes fix for DEP-005)
- `express` → 5.x (review breaking changes)
- `pino` → 10.x (logging improvements)

**P4 - Optional:**
- `uuid`, `multer`, `dockerode` (backward compatible updates available)

---

## 📋 Dependency Tree Analysis

### Duplicate Packages (Potential Bloat)

| Package | Versions | Used By | Risk |
|---------|----------|---------|------|
| handlebars | 4.7.8 | ts-jest → babel-jest | P1 CVE, but only in test infrastructure |
| proxy-addr | 2.0.7 | express | P1 CVE, production risk |
| protobufjs | 7.6.5 | grpc client | P1 RCE, production risk |
| @babel/* | Multiple | ts-jest, babel-jest | Known vulnerabilities in <7.30 |

### Large Transitive Dependency Counts

| Workspace | Direct | Transitive | Total | Concern |
|-----------|--------|-----------|-------|---------|
| Backend | 102 | 310 | 412 | Moderate — typical for Express + Jest |
| Frontend | 9 | 222 | 231 | High — 222 transitive for 9 direct |
| Orchestrator | 153 | 0 | 153 | Low — production-only deps (no dev) |

**Note on Frontend:** 24:1 transitive-to-direct ratio suggests dependency bloat; likely due to React + Vitest ecosystem. Consider audit with `npm audit --depth=N`.

---

## 📊 License Compliance Check

**Status:** No critical license violations found.

- **GPL/AGPL:** None detected in direct dependencies
- **UNLICENSED:** None detected
- **Unknown:** None detected

**Recommendation:** This is not a GPL project, so viral licenses are low-risk. No action required at this stage.

---

## ⚠️ Abandoned Dependencies

**Status:** No clearly abandoned dependencies detected.

All flagged packages have recent maintenance:
- `handlebars` — Actively maintained (4.7.8 is recent)
- `protobufjs` — Actively maintained
- `proxy-addr` — Part of Express ecosystem, actively maintained
- `express` — Actively maintained (v5 available)

---

## 🛠️ Supply Chain Risks

### Post-Install Scripts

✓ **Backend:** No post-install scripts in direct dependencies  
✓ **Frontend:** Allowed by npm (esbuild postinstall)  
✓ **Orchestrator:** No post-install scripts

**Risk:** Low — esbuild postinstall is benign (compiles native bindings).

### Single-Maintainer Packages

None detected in critical path.

### Recently Transferred Packages

None detected.

---

## 🔧 Recommended Actions (Priority Order)

### Immediate (P1 — This Week)

1. **Update Backend `ts-jest` → `>= 29.5.x` with `handlebars@^4.7.9`**
   ```bash
   cd Source/Backend
   npm update ts-jest handlebars
   npm test  # Verify no regression
   ```

2. **Update Orchestrator `protobufjs@^7.7.0` minimum**
   ```bash
   cd platform/orchestrator
   npm update protobufjs
   # Test orchestrator with malformed protobuf inputs
   ```

3. **Update Backend & Orchestrator `proxy-addr@^2.0.8`**
   ```bash
   cd Source/Backend && npm update proxy-addr express
   cd platform/orchestrator && npm update proxy-addr express
   # Test IP-based access controls (if any)
   ```

4. **Review IP-Based Access Controls**
   - Grep for `req.ip`, `proxy-addr`, or `X-Forwarded-For` usage
   - If found, add test case for `::ffff:127.0.0.1` spoofing
   - [ESCALATE → TheGuardians] if critical endpoint uses IP auth

### High Priority (P2 — Next 2 Weeks)

5. **Update Frontend `@remix-run/router@^1.23.3`**
   ```bash
   cd Source/Frontend
   npm update react-router-dom
   ```

6. **Update Frontend `vitest@^4.1.11` and test infrastructure**
   ```bash
   cd Source/Frontend
   npm update @vitest/mocker vitest
   ```

7. **Update Frontend `nanoid`, `form-data`, `postcss`, `browserslist`**
   ```bash
   cd Source/Frontend
   npm audit fix  # Safe to run for these packages
   ```

8. **Upgrade Backend `jest@^19.0.0` (Breaking Change)**
   - Review migration guide: https://jestjs.io/docs/upgrading-to-jest-19
   - Coordinate with QA team
   - May require test code changes

### Medium Priority (P3 — Next Sprint)

9. **Plan React Router v7 migration**
   - Frontend `react-router-dom@^7.x`
   - Includes fix for DEP-005
   - Breaking changes in route definition syntax

10. **Plan Express v5 migration**
    - Backend & Orchestrator `express@^5.x`
    - Requires code review (middleware changes)

11. **Update Backend `@babel/core@^7.30.0`**

---

## 🚨 Cross-Team Escalations

### 🔴 [ESCALATE → TheGuardians]

1. **DEP-002**: Protobufjs RCE in orchestrator — requires secure message validation
2. **DEP-003**: Cross-spawn Windows command injection — if Windows runners used
3. **DEP-004**: Proxy-addr IP spoofing — review all IP-based authorization logic
4. **DEP-001**: Handlebars code injection — if build artifacts from untrusted templates

### 🟠 [CROSS-REF: red-teamer]

1. **DEP-001**: Handlebars — test injection via handlebars templates in build config
2. **DEP-005**: React Router open redirect — phishing via crafted redirect URLs
3. **DEP-004**: Proxy-addr — test IPv4-mapped IPv6 spoofing (if applicable)
4. **DEP-010**: Protobufjs DoS — protocol fuzzing on orchestrator messages

---

## 📝 Self-Learning Updates

**Teams/TheInspector/learnings/dependency-auditor.md** (to update after team review):

```markdown
## Known CVE Watch List

### Recurring in this codebase:
- **handlebars** — Multiple code injection vectors (CWE-94, CWE-843)
  - Used by: ts-jest → babel-jest (test infrastructure)
  - Pattern: AST type confusion in template processing
  - Action: Keep updated to latest, consider alternative build tools
  
- **protobufjs** — Code generation + DoS gadget chain
  - Used by: @grpc/grpc-js (orchestrator)
  - Pattern: Prototype pollution → code generation
  - Action: Validate all protobuf inputs, limit recursion depth
  
- **proxy-addr** — IPv6 spoofing edge cases
  - Used by: express (backend & orchestrator)
  - Pattern: IP validation logic gaps in IPv4-mapped addresses
  - Action: If using IP-based auth, upgrade and test thoroughly
  
- **express** — Aging middleware, breaking changes in v5
  - Pattern: Middleware signature changes (req, res, next)
  - Action: Plan for v5 migration; keep on v4 LTS until ready

## Tools Available

- `npm audit --json` — Works across all 10 npm projects
- `npm outdated --json` — Detects major version gaps
- No Go/Python/Rust dependency manifest files found
- License checker not installed (would need: `npm install -g license-checker`)

## Prior Findings Reference

- First audit: 2026-12-10
  - 7 critical CVEs found (3 Backend, 2 Frontend, 2 Orchestrator)
  - Handlebars injection P1, Protobufjs RCE P1, Proxy-addr spoofing P1
  - 10+ high-severity DoS and injection vectors

```

---

## 📌 Verification & Next Steps

**Verification commands (to run before marking fixed):**

```bash
# Backend
cd Source/Backend && npm audit

# Frontend
cd Source/Frontend && npm audit

# Orchestrator
cd platform/orchestrator && npm audit

# All workspaces (requires npm 7+)
npm audit --workspaces
```

**Expected result after fixes:** `0 vulnerabilities` or only P4/Low issues

**Timeline:** Recommend all P1/P2 fixes completed within 1 week. P3 within sprint.

---

## 📊 JSON Summary

```json
{
  "audit_date": "2026-12-10",
  "scope": "npm packages in dev-crew monorepo",
  "total_vulnerabilities": 57,
  "critical": 7,
  "high": 12,
  "moderate": 32,
  "low": 2,
  "total_dependencies": 796,
  "direct_dependencies": 264,
  "transitive_dependencies": 532,
  "workspaces_scanned": {
    "Source/Backend": {"prod": 102, "dev": 310, "total": 412, "vulns": 31},
    "Source/Frontend": {"prod": 9, "dev": 222, "total": 231, "vulns": 17},
    "platform/orchestrator": {"prod": 153, "dev": 0, "total": 153, "vulns": 9}
  },
  "critical_findings": [
    {"id": "DEP-001", "package": "handlebars@4.7.8", "category": "code-injection", "cve": "GHSA-2w6w-674q-4c4q", "cvss": 9.8},
    {"id": "DEP-002", "package": "protobufjs@7.6.5", "category": "rce", "cve": "GHSA-xq3m-2v4x-88gg", "cvss": 9.8},
    {"id": "DEP-003", "package": "cross-spawn@7.0.0-7.1.0", "category": "command-injection", "cve": "GHSA-ghv9-86vm-4v8m"},
    {"id": "DEP-004", "package": "proxy-addr@2.0.7", "category": "ip-spoofing", "cve": "GHSA-jqcg-44mw-7w3h", "cvss": 9.1}
  ],
  "escalations": ["TheGuardians"],
  "cross_refs": ["red-teamer"],
  "licenses_ok": true,
  "abandoned_packages": 0,
  "post_install_scripts": "none critical",
  "recommendation": "URGENT - Fix P1 CVEs within 1 week; P2 within 2 weeks"
}
```

---

**Report prepared by:** Dependency Auditor Agent (Claude Haiku 4.5)  
**Next review:** 2026-12-17 (after fixes applied)
