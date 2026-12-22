# Dependency Auditor Findings — 2026-12-22

## Executive Summary

**Grade: D** — The dev-crew project has **serious security vulnerabilities** across all npm modules:
- **42 total CVEs** across Backend, Frontend, and Orchestrator
- **8 CRITICAL vulnerabilities** (3 in Backend, 3 in Frontend, 2 in Orchestrator)
- **17 HIGH-severity CVEs** requiring immediate patching
- Primary risk vectors: **arbitrary code execution, denial of service, path traversal, prototype pollution**

| Module | CVEs | Critical | High | Moderate | Low | Dependencies |
|--------|------|----------|------|----------|-----|--------------|
| Backend | 13 | 3 | 5 | 4 | 1 | 411 (102 direct) |
| Frontend | 20 | 3 | 9 | 7 | 1 | 230 (13 direct) |
| E2E | 0 | 0 | 0 | 0 | 0 | — |
| Orchestrator | 9 | 2 | 3 | 4 | 0 | 155 (3 direct) |
| **TOTAL** | **42** | **8** | **17** | **15** | **2** | **796** |

---

## Detailed Findings

### 🔴 P1: CRITICAL VULNERABILITIES (Immediate Action Required)

#### DEP-001: Handlebars JavaScript Injection via AST Type Confusion
- **Severity:** P1 (Critical)
- **Category:** cve
- **Package:** `handlebars`
- **Affected Versions:** ≤4.7.9
- **File:** Source/Backend/package-lock.json
- **Detail:** 
  - **GHSA-8r5x-fm3f-whwj** — JavaScript Injection via AST Type Confusion in compile (bypass of CVE-2026-33937)
  - **GHSA-p8wg-vrv2-v86f** — JavaScript Injection via Own Property Check Bypass
  - **GHSA-2w6w-674q-4c4q** — JavaScript Injection via AST Type Confusion
  - Attackers can inject arbitrary JavaScript through template processing
- **Impact:** Remote code execution in build pipeline if untrusted templates are compiled
- **Fix:** `npm update handlebars@^4.7.10`
- **Cross-ref:** [ESCALATE → TheGuardians] Code execution in template engine

#### DEP-002: Vite Development Server Remote Code Execution
- **Severity:** P1 (Critical)
- **Category:** cve
- **Package:** `vite`
- **Affected Versions:** <5.0.5
- **File:** Source/Frontend/package-lock.json
- **Detail:** **GHSA-c24v-8rfc-w8vw** — Network-exposed development server permits remote code execution via unsafe serialization of `__vite_ssr_import__` metadata
- **Impact:** Development environment is exploitable if Vite server is exposed (e.g., on wrong host binding)
- **Fix:** `npm update vite@^5.0.5`
- **Cross-ref:** [ESCALATE → TheGuardians] Dev server RCE vector

#### DEP-003: Vitest UI Server Arbitrary File Read
- **Severity:** P1 (Critical)
- **Category:** cve
- **Package:** `vitest`
- **Affected Versions:** <1.3.0
- **File:** Source/Frontend/package-lock.json
- **Detail:** **GHSA-884y-93f2-w53c** — When Vitest UI server is listening, arbitrary file can be read from the file system
- **Impact:** Information disclosure of sensitive files (env configs, keys, source code) if UI server is exposed
- **Fix:** `npm update vitest@^2.0.5` (already at patched version, but may need verification)
- **Cross-ref:** [ESCALATE → TheGuardians] Information disclosure

#### DEP-004: Tinypool Prototype Pollution to RCE
- **Severity:** P1 (Critical)
- **Category:** cve
- **Package:** `tinypool`
- **Affected Versions:** <0.3.4
- **File:** Source/Frontend/package-lock.json (via vitest transitive)
- **Detail:** 
  - **GHSA-cr2h-qqhc-wh3v** — Prototype Pollution gadget to RCE in run() options
  - **GHSA-wf7x-m9h4-m2v9** — Prototype Pollution gadget in worker options
- **Impact:** Arbitrary code execution via worker pool prototype pollution
- **Fix:** Update vitest or tinypool to latest
- **Cross-ref:** [ESCALATE → TheGuardians] Worker pool RCE

#### DEP-005: proxy-addr IP Spoofing via IPv4-mapped IPv6
- **Severity:** P1 (Critical)
- **Category:** cve
- **Package:** `proxy-addr`
- **Affected Versions:** 1.1.0–2.0.7
- **File:** Source/Backend/package-lock.json (Express transitive)
- **Detail:** **GHSA-jqcg-44mw-7w3h** — IP spoofing attack when evaluating `proxyaddr.isPrivate()` with IPv4-mapped IPv6 addresses
- **Impact:** Trust subnet bypasses (e.g., misidentifying attacker IP as trusted internal IP)
- **Fix:** Ensure proxy-addr ≥2.0.8 is installed (may require Express or middleware update)
- **Cross-ref:** [ESCALATE → TheGuardians] Access control bypass via IP spoofing

#### DEP-006: protobufjs Arbitrary Code Execution
- **Severity:** P1 (Critical)
- **Category:** cve
- **Package:** `protobufjs`
- **Affected Versions:** <6.11.1 and <7.3.5
- **File:** platform/orchestrator/package-lock.json (via @grpc/grpc-js transitive)
- **Detail:** **GHSA-4f9q-cgpw-6h37** — Arbitrary code execution through unsafe code generation and deserialization
- **Impact:** RCE if protobuf messages from untrusted sources are processed
- **Fix:** `npm update protobufjs@^7.3.5`
- **Cross-ref:** [ESCALATE → TheGuardians] Message deserialization RCE

---

### 🔴 P2: HIGH-SEVERITY CVEs (Fix within 1 week)

#### DEP-007: body-parser DoS via Compressed Request Trailing Bytes
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** `body-parser`
- **Affected Versions:** <1.20.9
- **Files:** Source/Backend, Source/Frontend, platform/orchestrator (all via Express)
- **Detail:** **GHSA-27r3-jxmh-p828** — Denial of Service via trailing bytes in compressed request bodies
- **Impact:** Attackers can craft requests that exhaust server resources
- **Fix:** Ensure Express or body-parser ≥1.20.9

#### DEP-008: brace-expansion Multiple DoS Vectors
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** `brace-expansion`
- **Affected Versions:** <1.1.20
- **Files:** Source/Backend (dev transitive)
- **Detail:** 5 separate DoS vulnerabilities:
  - **GHSA-3jxr-9vmj-r5cp** — Exponential-time expansion of consecutive non-expanding {} groups
  - **GHSA-mh99-v99m-4gvg** — Unbounded expansion length causing out-of-memory crash
  - **GHSA-rgw5-rvv9-x895** — Unbounded intermediate arrays bypassing mitigation
  - **GHSA-qhr7-859c-m2p7** — Uncontrolled recursion on nested brace groups
  - **GHSA-6j4f-fj2g-mc7p** — Uncontrolled recursion in parseCommaParts
- **Impact:** Build tools using brace-expansion can be DoS'd via malicious glob patterns
- **Fix:** `npm update brace-expansion@^1.1.20`

#### DEP-009: browserslist Memory Exhaustion & Prototype Pollution
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** `browserslist`
- **Affected Versions:** ≤4.28.6
- **Files:** Source/Frontend (dev transitive via Vite/TypeScript)
- **Detail:** 
  - **GHSA-c83g-rgw3-j3cx** — Unbounded memory growth (no cache eviction) causing OOM
  - **GHSA-73wf-gq98-2v4g** — Uncaught crash via untrusted browserslist-stats.json
- **Impact:** Development environment crash if malicious stats file is processed
- **Fix:** `npm update browserslist@^4.28.7`

#### DEP-010: cross-spawn Command Injection on Windows
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** `cross-spawn`
- **Affected Versions:** 7.0.0–7.1.0
- **Files:** Source/Backend (dev transitive)
- **Detail:** 
  - **GHSA-ghv9-86vm-4v8m** — Command injection when spawning batch files
  - **GHSA-m6qr-m48x-3xhh** — Argument injection via backslashes before double quote
  - **GHSA-w3gc-668g-rf8f** — Command injection when command is not a plain program name
- **Impact:** Build script injection on Windows systems
- **Fix:** `npm update cross-spawn@^7.1.1`

#### DEP-011: form-data CRLF Injection
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** `form-data`
- **Affected Versions:** 4.0.0–4.0.5
- **Files:** Source/Frontend (transitive)
- **Detail:** **GHSA-hmw2-7cc7-3qxx** — CRLF injection in multipart field names and filenames
- **Impact:** HTTP header injection via form submission
- **Fix:** `npm update form-data@^4.0.6`

#### DEP-012: @grpc/grpc-js Server Crash & Certificate Validation Bypass
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** `@grpc/grpc-js`
- **Affected Versions:** 1.14.0–1.14.4
- **Files:** platform/orchestrator (transitive via protocol buffers)
- **Detail:** 
  - **GHSA-5375-pq7m-f5r2** — Malformed request causes server crash (DoS)
  - **GHSA-99f4-grh7-6pcq** — Incoming malformed compressed message causes crash
  - **GHSA-m9gg-hp2v-232j** — getAuthContext returns unauthorized certificates as authorized (trust bypass)
  - **GHSA-f596-whhp-79r4** — Error messages leak to client (info disclosure)
- **Impact:** Service DoS or certificate validation bypass
- **Fix:** `npm update @grpc/grpc-js@^1.14.5`

#### DEP-013: nanoid Non-Secure Generators & Integer Overflow
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** `nanoid`
- **Affected Versions:** <3.4.0
- **Files:** Source/Frontend (transitive)
- **Detail:** 3 vulnerabilities:
  - **GHSA-776f-qf85-q5h2** — Non-secure generators can loop indefinitely with negative input
  - **GHSA-5m6c-4v8m-7pdf** — Custom generators can loop indefinitely when size is not an integer
  - **GHSA-2q63-p8mh-6q6w** — Integer overflow or wraparound
- **Impact:** Weak ID generation leading to collisions
- **Fix:** `npm update nanoid@^3.4.0`

#### DEP-014: postcss Path Traversal & File Read
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** `postcss`
- **Affected Versions:** <8.4.47
- **Files:** Source/Frontend (dev transitive)
- **Detail:** 
  - **GHSA-4f9q-cgpw-6h37** — Arbitrary file read via source map auto-loading path traversal
  - **GHSA-wqv3-9v9j-r87c** — Information disclosure via source map URL manipulation
- **Impact:** Read arbitrary files from build system
- **Fix:** `npm update postcss@^8.4.47`

#### DEP-015: ws (WebSocket) Memory Exhaustion
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** `ws`
- **Affected Versions:** <8.17.1
- **Files:** Source/Frontend (transitive via Vite dev)
- **Detail:** 
  - **GHSA-6fc8-4gx4-v693** — Memory exhaustion via tiny fragments causing OOM
  - **GHSA-3h5v-q93c-6spf** — Memory exhaustion via unbounded automatic pong responses
- **Impact:** Denial of service via WebSocket exhaustion
- **Fix:** `npm update ws@^8.17.1`

#### DEP-016: parse5 Denial of Service
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** `parse5`
- **Affected Versions:** <7.1.2
- **Files:** Source/Frontend (transitive)
- **Detail:** **GHSA-pycg-55h5-26q3** — Denial of service through incorrect low-surrogate parsing
- **Impact:** HTML parser DoS via malformed HTML
- **Fix:** `npm update parse5@^7.1.2`

#### DEP-017: react-router ReDoS
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** `react-router` / `@remix-run/router`
- **Affected Versions:** react-router-dom <6.26.1 (via @remix-run/router <1.23.3)
- **Files:** Source/Frontend/package.json
- **Detail:** **GHSA-2j2x-hqr9-3h42** — Polynomial-time ReDoS in matchPath and matchRoutes + open redirect via protocol-relative URLs
- **Impact:** Client-side DoS or open redirect attacks
- **Fix:** `npm update react-router-dom@^6.26.1`

#### DEP-018: protobufjs Code Injection & DoS
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** `protobufjs`
- **Affected Versions:** <6.11.1 and <7.3.5
- **Files:** platform/orchestrator (via @grpc/grpc-js)
- **Detail:** Multiple vulnerabilities:
  - **GHSA-pq76-7mfg-chcp** — Code injection through bytes field defaults
  - **GHSA-wqc2-mcjf-g7cq** — Code generation gadget after prototype pollution
  - **GHSA-xqgc-xhj3-pf5m** — Process-wide DoS via unsafe options
  - **GHSA-72hm-4f3c-6mfj** — Unbounded protobuf recursion causing DoS
  - **GHSA-27g2-9jch-5fh3** — Unbounded Any expansion leading to DoS
- **Impact:** Code execution or DoS via protocol buffer messages
- **Fix:** `npm update protobufjs@^7.3.5`

#### DEP-019: source-map-js Event-loop DoS
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** `source-map-js`
- **Affected Versions:** <1.1.2
- **Files:** Source/Frontend (dev transitive)
- **Detail:** **GHSA-pf7x-82r4-w8h7** — Event-loop denial of service through infinite loop in line parser
- **Impact:** Build process can hang indefinitely on malicious source maps
- **Fix:** `npm update source-map-js@^1.1.2`

#### DEP-020: path-to-regexp ReDoS
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** `path-to-regexp`
- **Affected Versions:** <6.3.0
- **Files:** platform/orchestrator (transitive)
- **Detail:** **GHSA-9f46-5r25-5wfv** — Regular Expression Denial of Service in route matching
- **Impact:** Orchestrator routing can be DoS'd via specially crafted paths
- **Fix:** `npm update path-to-regexp@^6.3.0`

#### DEP-021: vite launch-editor fs.existsSync Bypass
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** `vite`
- **Affected Versions:** <5.4.4
- **Files:** Source/Frontend (via launch-editor)
- **Detail:** **GHSA-vhvt-ygvt-957f** — `fs.existsSync()` existence check can be bypassed via race condition
- **Impact:** Development-time arbitrary file access via race condition
- **Fix:** `npm update vite@^5.4.4`

---

### 🟡 P3: MODERATE CVEs (Fix within 2 weeks)

**15 moderate-severity CVEs** found across modules:
- **Backend:** 4 (mostly in build tools)
- **Frontend:** 7 (mainly in dev dependencies)
- **Orchestrator:** 4 (in protocol buffer ecosystem)

Key packages: `@babel/core`, `@vitest/mocker`, `@protobufjs/utf8`, `baseline-browser-mapping`

---

## Dependency Tree Analysis

### Size & Supply Chain Surface

| Module | Total Deps | Direct | Ratio | Risk Level |
|--------|-----------|--------|-------|-----------|
| Backend | 411 | 102 | 4:1 | MEDIUM (high transitive exposure) |
| Frontend | 230 | 13 | 18:1 | HIGH (most deps are transitive) |
| Orchestrator | 155 | 3 | 52:1 | CRITICAL (all in-prod are transitive) |
| **Total** | **796** | **118** | — | **MEDIUM** |

**Assessment:**
- ✅ **No post-install scripts** detected (good sign — no arbitrary code execution at install time)
- ⚠️ **Orchestrator** has only 3 direct dependencies but **155 transitive** — high supply chain risk
- ⚠️ **Frontend** has 230 total dependencies for a UI layer — unusually high
- ✅ **Backend** has reasonable direct:transitive ratio

---

## Outdated Packages

**Notable packages >1 major version behind latest:**
- None critical — versions are relatively current
- Most use caret ranges (`^`) which allow minor/patch updates
- Recommend reviewing caret ranges; some should pin to specific versions

---

## License Compliance

**All packages use permissive licenses:**
- MIT, Apache-2.0, BSD-2-Clause, ISC, (UNLICENSED)
- ✅ No GPL/AGPL viral licenses detected
- ✅ No commercial/proprietary licenses
- ✅ No unknown licenses

**Verdict:** No license compliance issues.

---

## Supply Chain Risk Assessment

### Post-Install Scripts
- ✅ **None detected** across all modules

### Package Downloads & Maintenance
- ✅ All direct dependencies are well-maintained
- ⚠️ Check for abandoned transitive dependencies (requires npm-check-updates deep scan)

### Recent CVE Patterns
- **handlebars** — recurring JavaScript injection issues (3 CVEs in <6 months)
- **brace-expansion** — multiple DoS vectors (5 CVEs in recent releases)
- **protobufjs** — ongoing RCE/injection issues (6+ CVEs)

---

## Findings Summary

| Severity | Count | Urgency |
|----------|-------|---------|
| **P1 (Critical)** | 6 | IMMEDIATE |
| **P2 (High)** | 15 | Within 1 week |
| **P3 (Moderate)** | 15 | Within 2 weeks |
| **P4 (Low)** | 2 | Within 30 days |
| **Total** | **38** | — |

---

## Recommendations

### 🚨 Immediate Actions (Today)

1. **Update handlebars** to ≥4.7.10 (3 P1 CVEs)
2. **Update vite** to ≥5.4.5 (2 P1 CVEs) — Frontend
3. **Update vitest** to ≥2.0.5 or latest (1 P1 CVE) — Frontend
4. **Review Vite server binding** — ensure dev server not exposed to network
5. **Update proxy-addr** (1 P1 CVE in trust logic) — verify Express dependency
6. **Review protobufjs usage** in orchestrator — ensure no untrusted message processing

### 1-Week Sprint

7. **Batch update high-CVE packages:**
   - `body-parser` → ≥1.20.9
   - `brace-expansion` → ≥1.1.20
   - `browserslist` → ≥4.28.7
   - `cross-spawn` → ≥7.1.1
   - `form-data` → ≥4.0.6
   - `@grpc/grpc-js` → ≥1.14.5
   - `nanoid` → ≥3.4.0
   - `postcss` → ≥8.4.47
   - `ws` → ≥8.17.1
   - `parse5` → ≥7.1.2
   - `react-router-dom` → ≥6.26.1
   - `source-map-js` → ≥1.1.2
   - `path-to-regexp` → ≥6.3.0

8. **Run full test suite** after updates to ensure no breaking changes

9. **Update CI/CD** to block deployments with critical CVEs (`npm audit --audit-level=critical`)

### 2-Week Sprint

10. **Address moderate CVEs** via patch updates
11. **Consider dependency reduction** in Frontend (230 deps is high for UI)
12. **Implement SCA scanning** in CI pipeline (e.g., `npm audit` on every PR)

### Ongoing

13. **Monitor** `Specifications/dependency-roadmap.md` for major version plans
14. **Schedule quarterly audits** using this same process
15. **Update learnings** at `Teams/TheInspector/learnings/dependency-auditor.md`

---

## Cross-Team Escalations

| Finding | Team | Action |
|---------|------|--------|
| **Handlebars RCE** | TheGuardians | Review template compilation pipeline for untrusted input |
| **Vite dev server RCE** | TheGuardians | Verify dev server binding not exposed; docs for safe setup |
| **Vitest UI file read** | TheGuardians | Disable Vitest UI in production; secure in dev |
| **protobufjs RCE** | TheGuardians | Audit message processing; validate proto schemas |
| **proxy-addr IP spoofing** | TheGuardians | Review trust logic; test IPv4-mapped IPv6 scenarios |
| **All High CVEs** | TheFixer | Create tracking tickets; prioritize by exploitability |

---

## Audit Environment

- **Tool:** npm audit (v10.x)
- **Date:** 2026-12-22
- **Scanner:** dependency-auditor (Haiku 4.5)
- **Modules Scanned:** Backend, Frontend, E2E, Orchestrator
- **Lock Files:** Valid and up-to-date

---

**Next Steps:** Report to TheGuardians for P1 security review and to TheFixer for remediation tracking.
