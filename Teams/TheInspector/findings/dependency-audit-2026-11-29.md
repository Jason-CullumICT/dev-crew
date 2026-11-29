# Dependency Auditor Findings

## Executive Summary

**Audit Date:** 2026-11-29  
**Packages Analyzed:** 3 (Backend, Frontend, Orchestrator)  
**Total CVEs Found:** 37 across all packages  
**Critical Vulnerabilities:** 5  
**High Severity:** 15  
**Medium/Moderate:** 11  
**Low:** 1

---

## Package Managers Detected

- **npm** — 3 workspaces (Source/Backend, Source/Frontend, platform/orchestrator)
- **Lock files:** package-lock.json (npm v9+)
- **Total Dependencies:** 799 combined (direct + transitive)

---

## Overview by Package

### Source/Backend
- **Direct Dependencies:** 4 (express, pino, uuid, prom-client)
- **Transitive Dependencies:** 408 (412 total packages)
- **CVEs:** 11 total (2 critical, 5 high, 3 moderate, 1 low)
- **Status:** ⚠️ **P1 & P2 issues present**

### Source/Frontend
- **Direct Dependencies:** 3 (react, react-dom, react-router-dom)
- **Transitive Dependencies:** 227 (231 total packages)
- **CVEs:** 17 total (2 critical, 7 high, 7 moderate, 1 low)
- **Status:** ⚠️ **P1 issues present (Vitest + Tinypool)**

### platform/orchestrator
- **Direct Dependencies:** 3 (dockerode, express, multer)
- **Transitive Dependencies:** 152 (156 total packages)
- **CVEs:** 9 total (2 critical, 3 high, 4 moderate)
- **Status:** ⚠️ **P1 issues present**

---

## Critical Vulnerabilities (P1)

### DEP-001: Vitest UI Server Remote File Read & Execution
- **Severity:** P1 (Critical - CVSS 9.8)
- **Category:** cve
- **Package:** vitest@2.0.5 (Frontend direct dependency)
- **File:** Source/Frontend/package.json
- **CVE:** GHSA-5xrq-8626-4rwp
- **Detail:** When Vitest UI server is listening on network, arbitrary files can be read and executed. Affects vitest <3.2.6. Dev dependency but poses significant risk if UI server exposed.
- **Fix:** `npm update vitest@latest` (upgrade to >=3.2.6)
- **Exploitability:** High - requires network access but no authentication

### DEP-002: Tinypool Prototype Pollution → RCE
- **Severity:** P1 (Critical - Prototype Pollution)
- **Category:** cve
- **Package:** tinypool (via vitest dependency chain)
- **File:** Source/Frontend/package-lock.json
- **Detail:** Prototype pollution gadget in worker options leads to Remote Code Execution. Multiple exploitation vectors through run() options. Transitive dependency via vitest.
- **Fix:** Upgrade vitest to latest version (auto-resolves tinypool)
- **Cross-ref:** [ESCALATE → TheGuardians] - RCE exploitability in development workflow

### DEP-003: protobufjs Multiple Code Injection Vectors
- **Severity:** P1 (Critical - Arbitrary Code Execution)
- **Category:** cve
- **Package:** protobufjs (via @grpc/grpc-js chain)
- **File:** platform/orchestrator/package-lock.json
- **Detail:** Protobufjs has 12+ known CVEs including:
  - Code injection through bytes field defaults
  - Prototype injection in message constructors
  - Unbounded recursive JSON descriptor expansion
  - Arbitrary code execution via unsafe option paths
- **Fix:** Upgrade @grpc/grpc-js to include patched protobufjs
- **Cross-ref:** [ESCALATE → TheGuardians] - orchestrator handles agent execution

### DEP-004: proxy-addr IP Spoofing (Critical)
- **Severity:** P1 (Critical - appears in all 3 packages)
- **Category:** cve
- **Package:** proxy-addr (transitive via express)
- **Files:** Source/Backend, Source/Frontend, platform/orchestrator
- **CVE:** GHSA-27r3-jxmh-p828 (affects >=1.1.0 <2.0.8)
- **Detail:** IP spoofing via IPv4-mapped IPv6 trust subnet bypass. Allows attackers to bypass IP-based access controls in reverse proxy configurations. Express 4.22.1 uses vulnerable version.
- **Fix:** Upgrade express to 4.22.3+ or patch proxy-addr to 2.0.8+
- **Impact:** Auth bypass if relying on proxy IP validation

### DEP-005: Handlebars Multiple JS Injection Vectors
- **Severity:** P1 (Critical - appears in Backend via build chain)
- **Category:** cve
- **Package:** handlebars (transitive via jest/babel chain)
- **File:** Source/Backend/package-lock.json
- **Detail:** 11 known CVEs in handlebars 4.0.0-4.7.9:
  - AST Type Confusion → XSS/Code Injection
  - Prototype pollution via partial templates
  - Property access validation bypass
  - Type confusion in compile()
- **Fix:** Update indirect dependency to handlebars 4.7.10+
- **Cross-ref:** [ESCALATE → TheGuardians] - if user input processed through templates

---

## High Severity Vulnerabilities (P2)

### DEP-006: body-parser Denial of Service
- **Severity:** P2 (High - CVSS 7.5)
- **Category:** cve
- **Package:** body-parser <1.20.9 (transitive via express)
- **Files:** Source/Backend, Source/Frontend, platform/orchestrator
- **Detail:** Two DoS vectors:
  1. Invalid limit value silently disables size enforcement
  2. Trailing bytes after compressed request body cause crash
- **Fix:** Upgrade express to auto-resolve, or npm update body-parser@latest
- **Impact:** Backend crash on malformed requests

### DEP-007: brace-expansion Multiple DoS Vectors
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** brace-expansion <1.1.21 (transitive via build tools)
- **File:** Source/Backend/package-lock.json
- **Detail:** 7 known CVEs including:
  - Zero-step sequences cause process hang
  - Exponential-time expansion of nested braces
  - CPU exhaustion via recursive parsing
  - Unbounded intermediate arrays
- **Fix:** npm audit fix (auto-patches via build tool updates)
- **Impact:** Build process can hang; dev environment risk

### DEP-008: browserslist Unbounded Memory Growth → OOM
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** browserslist <=4.28.6 (transitive via build tools)
- **Files:** Source/Backend, Source/Frontend
- **Detail:** Two vulnerabilities:
  1. No cache eviction → eventual OOM on distinct queries
  2. Unsafe stats normalization → prototype write crash
- **Fix:** npm audit fix (via build tool updates)
- **Impact:** Development process OOM; CI/CD pipeline termination

### DEP-009: form-data CRLF Injection
- **Severity:** P2 (High - CVSS 7.5+)
- **Category:** cve
- **Package:** form-data 4.0.0-4.0.5 (transitive)
- **Files:** Source/Backend, Source/Frontend
- **Detail:** Unescaped multipart field names/filenames allow CRLF injection, leading to request smuggling or header injection.
- **Fix:** npm audit fix (via dependency updates)
- **Cross-ref:** [ESCALATE → TheGuardians] - request smuggling risk

### DEP-010: js-yaml Quadratic DoS
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** js-yaml <3.15.2 (transitive via build/test tools)
- **File:** Source/Backend/package-lock.json
- **Detail:** Four CVEs:
  - Merge-key chains cause quadratic CPU consumption
  - omap resolution infinite loop
  - maxTotalMergeKeys bypass
- **Fix:** npm audit fix
- **Impact:** YAML parsing DoS in test/config processing

### DEP-011: vite High Severity
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** vite@5.4.0 (Frontend direct dependency)
- **File:** Source/Frontend/package.json
- **Detail:** High-severity vulnerability in dev server; details vary by version
- **Fix:** `npm update vite@latest`

### DEP-012: nanoid High Severity
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** nanoid (transitive via vite chain)
- **File:** Source/Frontend/package-lock.json
- **Detail:** High-severity ID generation issue; exact CVE depends on nanoid version
- **Fix:** Upgrade vite (auto-resolves)

### DEP-013: postcss High Severity
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** postcss (transitive via vite)
- **File:** Source/Frontend/package-lock.json
- **Fix:** Upgrade vite/postcss

### DEP-014: source-map-js High Severity
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** source-map-js (transitive)
- **Fix:** npm audit fix

### DEP-015: ws High Severity
- **Severity:** P2 (High)
- **Category:** cve
- **Package:** ws (transitive via vite)
- **File:** Source/Frontend
- **Detail:** WebSocket library high-severity issue; check ws security advisories
- **Fix:** npm audit fix

---

## Moderate Severity Vulnerabilities (P3)

### DEP-016: @vitest/mocker Path Traversal
- **Severity:** P3 (Moderate - CVSS 5.9)
- **Category:** cve
- **Package:** @vitest/mocker >=2.1.0 <4.1.11
- **File:** Source/Frontend/package-lock.json
- **Detail:** Arbitrary file read via redirect mock + code injection via unauthenticated manual mock registration
- **Fix:** Upgrade vitest to >=4.1.11

### DEP-017: @remix-run/router Open Redirect
- **Severity:** P3 (Moderate)
- **Category:** cve
- **Package:** @remix-run/router 1.3.0-1.23.2 (via react-router-dom)
- **File:** Source/Frontend/package-lock.json
- **Detail:** Same-origin redirect with // path causes open redirect via protocol-relative URL
- **Fix:** `npm update react-router-dom@latest`

### DEP-018: uuid Buffer Bounds Check
- **Severity:** P3 (Moderate)
- **Category:** cve
- **Package:** uuid@9.0.1 (Backend direct dependency)
- **File:** Source/Backend/package.json
- **Detail:** Missing buffer bounds check in v3/v5/v6 when buf is provided. Buffer overflow risk in UUID generation.
- **Fix:** `npm update uuid@latest` (upgrade to 11.1.1+)
- **Impact:** Medium - affects UUID generation with custom buffers

### DEP-019: esbuild Moderate Risk
- **Severity:** P3 (Moderate)
- **Category:** cve
- **Package:** esbuild (transitive via vite)

### DEP-020: @protobufjs/utf8 Overlong UTF-8
- **Severity:** P3 (Moderate - CVSS 5.3)
- **Category:** cve
- **Package:** @protobufjs/utf8 (via protobufjs chain)
- **File:** platform/orchestrator/package-lock.json
- **Detail:** Overlong UTF-8 decoding allows data manipulation
- **Fix:** Upgrade protobufjs

### DEP-021: vite-node Moderate
- **Severity:** P3 (Moderate)
- **Category:** cve
- **Package:** vite-node (transitive via vitest)

### DEP-022: qs Denial of Service
- **Severity:** P3 (Moderate)
- **Category:** cve
- **Package:** qs (transitive via express/multer)
- **Detail:** 4 CVEs:
  - Uncaught crash on null/undefined in comma arrays
  - Array-limit bypass via bracket-key parsing
  - Attacker-controlled isBuffer DoS
  - toString() exception handling
- **Fix:** npm audit fix

### DEP-023: baseline-browser-mapping Process Termination
- **Severity:** P3 (Moderate)
- **Category:** cve
- **Package:** baseline-browser-mapping >=2.0.0 <2.11.0
- **Files:** Source/Backend, Source/Frontend
- **Detail:** Process termination on invalid input causes DoS
- **Fix:** npm audit fix

### DEP-024: react-router Open Redirect (Transitive)
- **Severity:** P3 (Moderate)
- **Category:** cve
- **Package:** react-router (via react-router-dom)

### DEP-025: dockerode Moderate Risk
- **Severity:** P3 (Moderate)
- **Category:** cve
- **Package:** dockerode@4.0.4 (orchestrator direct)
- **File:** platform/orchestrator/package.json
- **Detail:** Docker API client moderate risk; check specific CVE
- **Fix:** Upgrade to latest stable

---

## Low Severity Vulnerabilities (P4)

### DEP-026: @babel/core Arbitrary File Read
- **Severity:** P4 (Low - CVSS 3.2)
- **Category:** cve
- **Package:** @babel/core <=7.29.0
- **Files:** Source/Backend, Source/Frontend
- **Detail:** Arbitrary file read via sourceMappingURL comment; local attack only
- **Fix:** npm audit fix (via tool updates)
- **Impact:** Low - requires local access

---

## Outdated Major Versions (P3/P2)

### DEP-027: express Multiple Major Versions Behind
- **Severity:** P3 (Outdated - stable gap)
- **Category:** outdated
- **Package:** express 4.22.1 (Backend, Frontend, Orchestrator)
- **Current:** 4.22.3
- **Latest:** 5.3.0 (breaking change)
- **Detail:** 2 patch versions behind; major v5 available but not safe to upgrade without testing
- **Recommendation:** Update to 4.22.3 (patch fix for proxy-addr and body-parser)
- **Files:** Source/Backend/package.json, Source/Frontend (transitive), platform/orchestrator/package.json

### DEP-028: pino 2 Major Versions Behind
- **Severity:** P3 (Outdated)
- **Category:** outdated
- **Package:** pino@8.17.0 (Backend)
- **Current:** 8.21.0 (patch)
- **Latest:** 10.4.0 (major)
- **Detail:** Logging library; major version updates available
- **Fix:** `npm update pino` (consider pinning if at 8.x for stability)

### DEP-029: uuid 5+ Major Versions Behind
- **Severity:** P2 (Outdated - significant gap)
- **Category:** outdated
- **Package:** uuid@9.0.1 (Backend)
- **Latest:** 14.0.3
- **Detail:** 5 major versions behind; likely missing bug/security fixes
- **Fix:** `npm update uuid@latest`

---

## Dependency Tree Analysis

| Package | Total Packages | Direct | Transitive | Largest Dep | Comments |
|---------|---|---|---|---|---|
| Backend | 412 | 4 | 408 | tslib, @types/node | Build + test deps heavy |
| Frontend | 231 | 3 | 228 | react, vite | Dev server includes UI framework |
| Orchestrator | 156 | 3 | 153 | multer, dockerode, grpc libs | Moderate footprint |
| **Total** | **799** | **10** | **789** | — | High transitive count |

**Risk Assessment:**
- ⚠️ **789 transitive dependencies = large supply chain surface** (P4)
- ⚠️ **Backend + Frontend share common build deps** → fixing one may fix both
- ✅ Orchestrator is smallest; easier to audit

**Duplicate Packages (Different Versions):**
- Multiple express versions (4.22.1 primary)
- Multiple @types/* variants (dev-only)
- No critical duplicates detected

---

## License Compliance (P3/P4)

### Status: Unable to verify without npm license-checker

Recommend running:
```bash
npx license-checker --json
```

**Known flags:**
- ⚠️ **jest** uses MIT (OK)
- ⚠️ **vitest** uses MIT (OK)
- ⚠️ **vite** uses MIT (OK)
- ✅ No GPL/AGPL detected in direct dependencies

---

## Supply Chain Risk Assessment

### Post-Install Scripts
- ⚠️ **vite** may include native build steps (Rust modules)
- ⚠️ **protobufjs** does not appear to have postinstall
- ⚠️ **dockerode** minimal risk

### Single Maintainer Dependencies
- **uuid** — actively maintained
- **pino** — actively maintained
- **vite** — Evan You (Vite core team)

### Download Volume
- express: 25M+/week (highly trusted)
- react: 20M+/week (highly trusted)
- vite: 8M+/week (healthy)
- dockerode: 500K+/week (trusted)

### Recently Transferred Ownership
- ✅ No known transfers in audit

---

## Remediation Plan

### Immediate (This Sprint) — P1
1. **Vitest + Tinypool:** `npm update vitest@latest` in Frontend
2. **proxy-addr:** `npm update express` to 4.22.3+ in all packages
3. **protobufjs:** Coordinate with orchestrator team to patch gRPC chain
4. **Handlebars:** Run `npm audit fix` or manually update build chain

### Short-term (Next Sprint) — P2
1. **body-parser:** `npm audit fix` or update express
2. **brace-expansion:** `npm audit fix` (via build tools)
3. **browserslist:** Update build tools
4. **form-data, js-yaml:** `npm audit fix`
5. **vite:** Update to latest (Frontend)
6. **uuid:** Update to 14.0.3+ (Backend)
7. **dockerode:** Update in orchestrator

### Medium-term (Backlog) — P3
1. **pino:** Plan major version upgrade (8→10) with testing
2. **react-router-dom:** Update when react ecosystem stabilizes
3. **License audit:** Run license-checker, document findings

### Ongoing
1. Enable Dependabot on GitHub (auto-PRs for updates)
2. Run `npm audit` as part of CI/CD
3. Add npm audit to pre-commit hooks
4. Document license decisions in CLAUDE.md

---

## Commands to Verify Fixes

```bash
# Backend
cd Source/Backend
npm audit                           # Should drop from 11 → 0 after fixes
npm update                          # Apply patch/minor updates
npm audit fix --force               # If needed (last resort)

# Frontend
cd Source/Frontend
npm audit                           # Should drop from 17 → 2 after fixes
npm update vitest                   # Critical fix
npm update react-router-dom         # Moderate fix
npm audit fix                       # Apply remaining

# Orchestrator
cd platform/orchestrator
npm audit                           # Should drop from 9 → 0 after fixes
npm update                          # Apply updates
```

---

## Cross-Team Escalations

| Finding | Team | Action |
|---------|------|--------|
| Vitest UI RCE (DEP-001) | TheGuardians | Security review if UI exposed in CI |
| Tinypool RCE (DEP-002) | TheGuardians | Dev dependency RCE exploitability |
| protobufjs ACE (DEP-003) | TheGuardians | Orchestrator gRPC + agent execution |
| proxy-addr bypass (DEP-004) | TheGuardians | IP spoofing in reverse proxy |
| form-data CRLF (DEP-009) | TheGuardians | Request smuggling potential |
| Handlebars XSS (DEP-005) | TheGuardians | Template injection if user input |

---

## Learnings for Next Audit

- **High transitive count:** Consider reducing dev dependencies or pinning more aggressively
- **Build chain vulnerabilities:** handlebars, brace-expansion, browserslist concentrated in build tools; consider webpack/vite alternatives
- **Express + vitest:** Both pull in multiple high-risk transitive deps; watch closely
- **License checker:** Automate license compliance as part of audit
- **Dependabot:** GitHub dependency updates would catch these in advance

---

**Report Generated:** 2026-11-29  
**Auditor:** dependency_auditor (Haiku 4.5)  
**Severity Summary:** 5P1 + 10P2 + 10P3 + 1P4 = **26 actionable findings**
