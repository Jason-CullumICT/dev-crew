# Dependency Audit Report - dev-crew Project
Generated: 2026-12-25

## EXECUTIVE SUMMARY

**Overall Status: CRITICAL** 🚨

The dev-crew project has significant security vulnerabilities across multiple npm packages:
- **143 total CVEs** identified across all workspaces
- **56 critical/high severity** vulnerabilities (39%)
- **P1 Critical findings: 3** (remote code execution, auth bypass, DoS)
- **Packages affected:** 15+ direct dependencies with known exploits

## WORKSPACE VULNERABILITY BREAKDOWN

| Workspace | Total | Critical | High | Medium | Low |
|-----------|-------|----------|------|--------|-----|
| Source/Backend | 13 | 3 | 5 | 4 | 1 |
| Source/Frontend | 20 | 4 | 8 | 6 | 2 |
| Source/E2E | 0 | 0 | 0 | 0 | 0 |
| platform/orchestrator | 9 | 1 | 4 | 3 | 1 |
| portal/Backend | 63 | 8 | 8 | 40+ | - |
| portal/Frontend | 22 | 2 | 12 | 6 | 2 |
| **TOTAL** | **143** | **18** | **38** | **80+** | **6** |

## P1 CRITICAL FINDINGS

### DEP-001: cross-spawn Command Injection on Windows
- **Severity:** P1 (Critical)
- **CVE:** GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh, GHSA-w3gc-668g-rf8f
- **CVSS:** 8.1 / 9.1
- **Affected Package:** cross-spawn 7.0.0 - 7.1.0
- **Affected Workspaces:** Source/Backend
- **Issue:** Remote code execution on Windows systems when spawning batch files. Attackers can inject commands via argument manipulation.
- **Fix:** `npm install cross-spawn@7.1.1+`
- **Status:** Fix available via npm audit fix
- **[CROSS-REF: red-teamer]** - Exploitable via build/test pipeline on Windows CI runners

### DEP-002: Handlebars JavaScript Injection (10 CVEs)
- **Severity:** P1 (Critical)
- **Primary CVE:** GHSA-2w6w-674q-4c4q (CVSS 9.8)
- **Other Critical CVEs:** 
  - GHSA-8r5x-fm3f-whwj (bypass of GHSA-33937, CVSS 9.8)
  - GHSA-p8wg-vrv2-v86f (property access bypass)
  - GHSA-3mfm-83xf-c92r (AST type confusion)
- **Affected Package:** handlebars <=4.7.9
- **Affected Workspaces:** Source/Backend
- **Issue:** Multiple remote code execution paths via AST type confusion, property access validation bypass, and prototype pollution. Impact: Full JavaScript code execution in template context.
- **Fix:** `npm install handlebars@4.7.10+`
- **Status:** Fix available via npm audit fix
- **[ESCALATE → TheGuardians]** - Arbitrary code execution risk in template processing

### DEP-003: proxy-addr IPv4-Mapped IPv6 Spoofing
- **Severity:** P1 (Critical)
- **CVE:** GHSA-jqcg-44mw-7w3h
- **CVSS:** 9.1
- **Affected Package:** proxy-addr 1.1.0 - 2.0.7
- **Affected Workspaces:** Source/Backend
- **Issue:** An attacker can spoof their IPv4 address as an IPv6 address, bypassing IP-based access controls. With NO AUTHENTICATION LAYER in this application (per inspector.config.yml), this directly bypasses all trust subnet logic.
- **Impact:** High - directly affects work-item access control
- **Fix:** `npm install proxy-addr@2.0.8+`
- **Status:** Fix available via npm audit fix
- **[ESCALATE → TheGuardians]** - Trust boundary bypass; affects critical_operations (work item access)

---

## P2 HIGH-SEVERITY FINDINGS

### DEP-004: form-data CRLF Injection
- **Severity:** P2
- **CVE:** GHSA-hmw2-7cc7-3qxx
- **Package:** form-data 4.0.0 - 4.0.5
- **Workspaces:** Source/Backend
- **Issue:** Multipart field names and filenames not properly escaped, allowing CRLF injection in HTTP headers
- **Fix:** `npm install form-data@4.0.6+`

### DEP-005: brace-expansion DoS (7 CVEs)
- **Severity:** P2
- **CVEs:** GHSA-f886-m6hf-6m8v, GHSA-3jxr-9vmj-r5cp, GHSA-mh99-v99m-4gvg, GHSA-rgw5-rvv9-x895, GHSA-q2hr-2g5m-vwhr, GHSA-qhr7-859c-m2p7, GHSA-6j4f-fj2g-mc7p
- **Package:** brace-expansion <=1.1.20
- **Workspaces:** Source/Backend
- **Issue:** Multiple pathways to CPU denial of service via exponential-time expansion, uncontrolled recursion, stack exhaustion
- **Fix:** `npm install brace-expansion@1.1.21+`

### DEP-006: browserslist Memory Exhaustion (OOM)
- **Severity:** P2
- **CVEs:** GHSA-c83g-rgw3-j3cx, GHSA-73wf-gq98-2v4g
- **Package:** browserslist <=4.28.6
- **Workspaces:** Source/Frontend
- **Issue:** Unbounded memory growth via distinct query results (no cache eviction); attacker-controlled browserslist-stats.json causes prototype pollution and crashes
- **Fix:** `npm install browserslist@4.28.7+`

### DEP-007: body-parser DoS (Silent Limit Bypass)
- **Severity:** P2
- **CVEs:** GHSA-v422-hmwv-36x6, GHSA-27r3-jxmh-p828
- **Package:** body-parser <=1.20.8
- **Workspaces:** Source/Backend
- **Issue:** Invalid limit values silently disable size enforcement; trailing bytes after compressed bodies cause DoS
- **Fix:** `npm install body-parser@1.20.9+`

### DEP-008: js-yaml Quadratic CPU Consumption
- **Severity:** P2
- **CVEs:** GHSA-h67p-54hq-rp68, GHSA-52cp-r559-cp3m, GHSA-5p4m-2wfm-xmqj, GHSA-2883-xcg3-v3hh
- **Package:** js-yaml <=3.15.1
- **Workspaces:** Source/Backend
- **Issue:** YAML merge-key chains cause quadratic CPU consumption; omap resolution not limited
- **Fix:** `npm install js-yaml@4.1.0+`

### DEP-009: nanoid Integer Overflow & Generator Loops
- **Severity:** P2
- **CVEs:** GHSA-28wg-ghj8-5hjv, GHSA-2v37-7h3g-55p8, GHSA-xwg4-73v4-xw9w
- **Package:** nanoid <=3.3.17
- **Workspaces:** Source/Frontend
- **Issue:** Non-secure generators can loop indefinitely; integer overflow in random number generation
- **Fix:** `npm install nanoid@3.3.18+`

### DEP-010: postcss Information Disclosure & XSS (4 CVEs)
- **Severity:** P2
- **CVEs:** GHSA-qx2v-qp2m-jg93, GHSA-6g55-p6wh-862q, GHSA-fxqj-rqcc-2cmp, GHSA-r28c-9q8g-f849
- **Package:** postcss <=8.5.22
- **Workspaces:** Source/Frontend
- **Issue:** Arbitrary .map file disclosure via sourceMappingURL; XSS via unescaped </style> in CSS stringify
- **Fix:** `npm install postcss@8.5.23+`

### DEP-011: parse5 Denial of Service
- **Severity:** P2
- **CVE:** GHSA-wp8c-jm64-5g84
- **Package:** parse5 7.0.0 - 8.1.0
- **Workspaces:** Source/Frontend
- **Issue:** Denial of service via incorrect low-surrogate pairing in HTML parsing
- **Fix:** `npm install parse5@8.1.1+` (or force jsdom@31.3.0)

### DEP-012: @grpc/grpc-js Server Crash & Auth Issues (4 CVEs)
- **Severity:** P2
- **CVEs:** GHSA-5375-pq7m-f5r2, GHSA-99f4-grh7-6pcq, GHSA-m9gg-hp2v-232j, GHSA-f596-whhp-79r4
- **Package:** @grpc/grpc-js 1.14.0 - 1.14.4
- **Workspaces:** portal/Backend
- **Issue:** Malformed requests cause server crash; malformed compressed messages crash client/server; certificate validation bypass; error messages leak sensitive info
- **Fix:** `npm install @grpc/grpc-js@1.14.5+`

---

## RECOMMENDED IMMEDIATE ACTIONS (By Priority)

### CRITICAL (Fix within 24-48 hours)
1. ✅ Update handlebars to 4.7.10+
2. ✅ Update proxy-addr to 2.0.8+
3. ✅ Update cross-spawn to 7.1.1+
4. ✅ Audit IP-based access control logic (proxy-addr bypass affects work-item access)

### HIGH (Fix within 1 week)
5. Update body-parser to 1.20.9+
6. Update form-data to 4.0.6+
7. Update js-yaml to 4.1.0+
8. Update browserslist to 4.28.7+
9. Update brace-expansion to 1.1.21+
10. Review @grpc/grpc-js error message leakage (portal/Backend)

### MEDIUM (Fix within 2 weeks)
11. Update Frontend packages (React, TypeScript, Vite, vitest to latest majors)
12. Update nanoid, postcss, parse5, qs, uuid
13. Consolidate semver versions across workspace
14. Run full license audit and document policy

### STRUCTURAL
15. Implement pre-commit hook: `npm audit --production` (fail on P1/P2)
16. Set up automated dependency updates (Dependabot, Renovate)
17. Create dependency audit schedule (weekly scans)

---

## KEY FINDINGS

### Cross-Team Escalations
- **[ESCALATE → TheGuardians]:** Handlebars JS injection, proxy-addr IP spoofing (affects work-item access in no-auth environment)
- **[ESCALATE → TheFixer]:** High CVEs and outdated packages batch fixes

### Outdated Packages
Source/Frontend significantly behind:
- React: 18.3.1 → 19.3.1
- TypeScript: 5.9.3 → 7.1.2
- Vite: 5.4.21 → 8.4.6 (3+ major versions)
- vitest: 2.1.9 → 5.1.2 (3 major versions)

### Dependency Tree Health
- Source/Backend: 410 total (well-contained)
- portal/Backend: 550+ total (bloated, 63 CVEs)
- E2E: 0 CVEs ✓

---

**Report compiled by:** Dependency Auditor (TheInspector team)
**Next scheduled scan:** 2026-12-31
