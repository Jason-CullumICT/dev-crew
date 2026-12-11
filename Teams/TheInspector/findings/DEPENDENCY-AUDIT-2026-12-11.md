# Dependency Audit Report
**Date:** December 11, 2026  
**Grade:** F (Critical vulnerabilities block deployment)  
**Auditor:** dependency_auditor (TheInspector)

---

## Executive Summary

A comprehensive scan of the codebase's npm dependencies has identified **138 total vulnerabilities across 6 projects**, including **15 critical CVEs** that must be addressed before deployment.

**Key Findings:**
- ✗ **15 critical vulnerabilities** blocking main branch
- ✗ **36 high-severity vulnerabilities** needing immediate attention
- ✗ **portal/Backend** has 62 vulnerabilities (highest risk)
- ✓ **Source/E2E** is clean (0 vulnerabilities)
- ⚠️ **Frontend dependency sprawl** (230 deps for 9 prod packages)

---

## Vulnerability Summary by Severity

| Level | Count | Status | Action Required |
|-------|-------|--------|-----------------|
| **Critical** | 15 | 🔴 BLOCKS DEPLOYMENT | Fix this week |
| **High** | 36 | ⚠️ Urgent | Fix within 1 week |
| **Moderate** | 84 | ⚠️ Important | Fix within 2 weeks |
| **Low** | 3 | ✓ Monitor | Standard SLA |

---

## Project-by-Project Breakdown

### Source/Backend
- **Status:** 31 vulnerabilities (3 critical, 5 high)
- **Dependencies:** 411 total (102 prod, 310 dev, 2 optional)
- **Risk Level:** Medium
- **Critical Issues:**
  - proxy-addr IP spoofing (CVSS 9.1)
  - handlebars JavaScript injection (CVSS 9.8)
  - cross-spawn command injection

### Source/Frontend  
- **Status:** 17 vulnerabilities (2 critical, 8 high)
- **Dependencies:** 230 total (9 prod, 222 dev, **50 optional** ⚠️)
- **Risk Level:** High - Dev environment compromise
- **Critical Issues:**
  - vitest arbitrary file read/execution (CVSS 9.8) - **DIRECT DEPENDENCY**
  - tinypool prototype pollution to RCE
- **Concern:** 50 optional dependencies is unusual - audit needed

### Source/E2E
- **Status:** 0 vulnerabilities ✓
- **Risk Level:** Clean

### platform/orchestrator
- **Status:** 9 vulnerabilities (2 critical, 3 high)
- **Critical Issues:**
  - protobufjs code injection in generated code

### portal/Backend
- **Status:** 62 vulnerabilities (5 critical, 11 high) ⚠️ **HIGHEST RISK**
- **Risk Level:** Very High
- **Action:** Requires separate comprehensive audit
- **Note:** Significantly worse than Source/Backend despite similar purpose

### portal/Frontend
- **Status:** 19 vulnerabilities (3 critical, 9 high)
- **Risk Level:** High

---

## Critical Vulnerabilities (P1)

### 1. ✗ VITEST - Dev-Time Arbitrary File Read/Execution
- **Location:** Source/Frontend (DIRECT DEPENDENCY)
- **CVE:** GHSA-5xrq-8626-4rwp
- **CVSS Score:** 9.8
- **Impact:** 
  - All developer machines using Frontend are vulnerable
  - Arbitrary file read and code execution when UI server listening
  - Blocks main branch deployment
- **Fix:** `npm install vitest@>=5.1.2` (MAJOR VERSION CHANGE)
- **Priority:** IMMEDIATE - **This week**
- **Breaking Changes:** Yes - requires testing

### 2. ✗ HANDLEBARS - JavaScript Injection / Remote Code Execution
- **Location:** Source/Backend (via babel/jest dependencies)
- **CVEs:** 
  - GHSA-2w6w-674q-4c4q (CVSS 9.8)
  - GHSA-8r5x-fm3f-whwj (CVSS 9.8)
  - GHSA-p8wg-vrv2-v86f (critical)
- **Impact:** 
  - Arbitrary code execution through template injection
  - Multiple AST type confusion vulnerabilities
  - 11+ related CVEs across versions
- **Fix:** `npm install handlebars@>=4.7.10`
- **Priority:** IMMEDIATE
- **Escalate To:** TheGuardians (RCE vector)

### 3. ✗ PROXY-ADDR - IPv4-Mapped IPv6 Trust Subnet Spoofing
- **Location:** Source/Backend (via express dependency chain)
- **CVE:** GHSA-jqcg-44mw-7w3h
- **CVSS Score:** 9.1
- **Impact:** 
  - Authentication bypass in trust chain validation
  - Affects X-Forwarded-For header processing
  - IPv6 addresses crafted to spoof IPv4 allowlists
- **Fix:** `npm install proxy-addr@>=2.0.8`
- **Priority:** IMMEDIATE
- **Escalate To:** TheGuardians (Auth bypass)

### 4. ✗ CROSS-SPAWN - Windows Command Injection
- **Location:** Source/Backend and portal/Backend (via jest/babel)
- **CVEs:**
  - GHSA-ghv9-86vm-4v8m (critical)
  - GHSA-m6qr-m48x-3xhh (high)
  - GHSA-w3gc-668g-rf8f (CVSS 8.1)
- **Impact:**
  - Arbitrary OS command execution on Windows CI/CD
  - Affects all Windows-based build pipelines
  - Multiple injection vectors
- **Fix:** `npm install cross-spawn@>=7.1.1`
- **Priority:** IMMEDIATE
- **Escalate To:** TheGuardians (OS-level command injection)

### 5. ✗ TINYPOOL - Prototype Pollution to Remote Code Execution
- **Location:** Source/Frontend (via vitest)
- **CVEs:**
  - GHSA-5gmw-xhrv-c9v3 (critical)
  - GHSA-85c8-ppgw-ccpr (critical)
- **Impact:**
  - Code execution through vitest worker pool
  - Prototype pollution gadget chain
- **Fix:** `npm install vitest@>=5.1.2` (covered by vitest update)
- **Priority:** IMMEDIATE

### 6. ✗ PROTOBUFJS - Code Injection in Generated Code
- **Location:** platform/orchestrator
- **CVE:** GHSA-66ff-xgx4-vchm
- **Impact:**
  - Code injection through bytes field defaults
  - Affects generated protobuf processing code
- **Fix:** `npm install protobufjs@>=7.5.6`
- **Priority:** IMMEDIATE
- **Escalate To:** TheGuardians (Code injection)

---

## High-Severity Vulnerabilities (P2 - Sample)

| Package | CVE | Title | CVSS | Action |
|---------|-----|-------|------|--------|
| body-parser | GHSA-27r3-jxmh-p828 | DoS via trailing bytes after compression | 7.5 | Update |
| brace-expansion | Multiple | DoS via unbounded expansion (3 CVEs) | 7.5 | Update |
| browserslist | GHSA-c83g-rgw3-j3cx | Unbounded memory growth | 7.5 | Update |
| form-data | GHSA-hmw2-7cc7-3qxx | CRLF injection in multipart fields | 7.5 | Update |
| nanoid | GHSA-28wg-ghj8-5hjv | Infinite loop with negative size | 5.9 | Update |

**Additional 31 high-severity vulnerabilities across all projects**

---

## Outdated Major Versions

### Backend
- **express:** 4.22.3 → 5.3.0 (1 major behind)
  - Breaking changes expected
  - Requires testing
  - Medium priority

- **pino:** 8.21.0 → 10.4.0 (2 majors behind) ⚠️
  - 2 major versions behind
  - May be missing security patches
  - Upgrade planning needed

- **uuid:** 9.0.1 → 14.0.3 (5 majors behind) ⚠️
  - 5 major versions behind
  - Well behind upstream
  - Requires testing

### Frontend
- **react:** 18.3.1 → 19.3.1 (1 major behind)
- **react-dom:** 18.3.1 → 19.3.1 (1 major behind)
- **react-router-dom:** 6.30.6 → 7.18.7 (1 major behind)

**All major version upgrades require comprehensive testing and may introduce breaking changes.**

---

## Dependency Tree Analysis

### Frontend Dependency Sprawl ⚠️
```
Production dependencies: 9
Total dependencies:      230
Ratio:                   25.6:1

Breakdown:
├── Production: 9
├── Development: 222
├── Optional: 50 ← CONCERNING
└── Peer: 8
```

**Concern:** 50 optional dependencies is unusual for a React app. This significantly increases the attack surface. Recommendation: Audit each optional dependency and remove if not strictly necessary.

### Backend Dependency Structure (Healthy)
```
Production: 102
Development: 310
Optional: 2
Total: 411
```

Well-structured for a comprehensive backend with testing.

---

## Supply Chain Risk Assessment

### High-Priority Mitigations

1. **Windows CI/CD Environments** 🔴
   - Risk: cross-spawn command injection
   - Impact: Build pipeline compromise on Windows runners
   - Affected: Any Windows-based CI jobs
   - Mitigation: Update cross-spawn >=7.1.1

2. **Template Processing** 🔴
   - Risk: Handlebars JavaScript injection
   - Impact: RCE if dynamic templates processed with untrusted input
   - Affected: Any template rendering operations
   - Mitigation: Update handlebars >=4.7.10

3. **Developer Environment** 🔴
   - Risk: Vitest dev-time RCE
   - Impact: All developer machines at risk
   - Affected: Frontend development environment
   - Mitigation: Update vitest >=5.1.2 (this week)

4. **Network Trust Chain** 🔴
   - Risk: proxy-addr IPv6 spoofing bypass
   - Impact: Authentication bypass via X-Forwarded-For headers
   - Affected: If using reverse proxy authentication
   - Mitigation: Update proxy-addr >=2.0.8

5. **Dependency Optional Sprawl** ⚠️
   - Risk: 50 optional dependencies in Frontend
   - Impact: Increased attack surface, unclear necessity
   - Affected: Frontend codebase
   - Mitigation: Audit and remove unused optional dependencies

### Abandoned Dependencies
- None identified - all packages have recent updates available

---

## License Compliance Status

⚠️ **License information not yet extracted**

**Recommendation:** Run full license audit across all projects
```bash
npm audit --json | jq '.metadata.licenses'
```

**Watch for:**
- GPL/AGPL in non-GPL projects (viral license risk)
- UNLICENSED packages
- Unusual license combinations

---

## Recommendations (Prioritized)

### 🚨 IMMEDIATE (This Week)
1. **Update Source/Frontend vitest to >=5.1.2**
   - Direct dependency causing dev environment compromise
   - Blocks main branch
   - Command: `cd Source/Frontend && npm install vitest@>=5.1.2`

2. **Patch Source/Backend critical CVEs**
   ```bash
   cd Source/Backend
   npm install proxy-addr@>=2.0.8
   npm install handlebars@>=4.7.10
   npm install cross-spawn@>=7.1.1
   npm audit --fix
   ```

3. **Update platform/orchestrator**
   ```bash
   cd platform/orchestrator
   npm install protobufjs@>=7.5.6
   ```

4. **Verify no breaking changes**
   - Run test suites for all projects
   - Smoke test deployment pipeline

### ⚠️ SHORT-TERM (This Sprint)
1. Plan major version upgrades:
   - Backend: express 4→5, pino 8→10, uuid 9→14
   - Frontend: react 18→19, react-router-dom 6→7
   - Create separate tickets for each major upgrade

2. Investigate portal/Backend separately
   - 62 vulnerabilities warrants dedicated analysis
   - Possible legacy/unmanaged code
   - May need separate remediation plan

3. Frontend dependency optimization
   - Audit 50 optional dependencies
   - Identify and remove unnecessary packages
   - Reduce overall attack surface

4. License compliance audit
   - Extract licenses from all projects
   - Document compliance decisions
   - Identify GPL/AGPL risks

### 📈 ONGOING (Establish Pattern)
1. Set up automated dependency checks
   - GitHub Dependabot or Renovate
   - Automated PRs for updates
   - Scheduled audit runs (weekly minimum)

2. Establish SLA for fixes
   - Critical: 24 hours
   - High: 1 week
   - Moderate: 2 weeks
   - Low: Monthly review

3. Regular audit cadence
   - Weekly automated scans
   - Monthly manual review
   - Quarterly trend analysis

4. Dependency governance
   - Document approved/blocked packages
   - Maintain watch list for recurring issues
   - Track abandoned libraries

---

## Cross-Team Escalations

### → TheGuardians (Security Team)

**Escalation:** All 15 critical CVEs require security assessment

**Findings:**
- proxy-addr enables authentication bypass via IPv6 spoofing
- Handlebars/Vitest/Tinypool enable arbitrary code execution paths
- RCE gadget chains need threat modeling
- Dev toolchain compromise (Vitest) affects all developers
- Generated code injection (protobufjs) needs threat analysis

**Action Items:**
- Assess exploitability of each critical CVE
- Determine CVSS vs real-world risk
- Provide security sign-off for upgrades
- Monitor for active exploits

---

### → TheFixer (Code Quality Team)

**Escalation:** Code quality and upgrade planning

**Findings:**
- Major version upgrades needed with breaking changes
- portal/Backend requires comprehensive separate audit (62 vulns)
- Dependency tree sprawl in Frontend needs right-sizing
- Heavy dev dependencies should be optimized

**Action Items:**
- Create upgrade tickets for major versions
- Plan phased rollout for express, pino, react upgrades
- Conduct portal/Backend assessment
- Optimize optional dependencies

---

### → Quality Oracle (Architecture Team)

**Escalation:** Architecture and design concerns

**Findings:**
- Frontend has 230 dependencies for 9 production packages (25.6:1 ratio)
- 50 optional dependencies is unusual and unexplained
- Dev/prod dependency separation could be improved
- Dependency tree growth trending upward

**Action Items:**
- Justify optional dependency usage
- Recommend tools and best practices for reduction
- Review and optimize build tooling dependencies
- Establish dependency budget guidelines

---

## Files Generated

| File | Purpose |
|------|---------|
| `Teams/TheInspector/findings/audit-2026-12-11-F.json` | Machine-readable findings (JSON) |
| `Teams/TheInspector/learnings/dependency-auditor.md` | Agent learnings and history |
| `Teams/TheInspector/findings/DEPENDENCY-AUDIT-2026-12-11.md` | This report (markdown) |

---

## Verification Checklist

- [x] All npm projects scanned with `npm audit --json`
- [x] CVEs categorized by severity (P1/P2/P3/P4)
- [x] Critical issues identified and analyzed
- [x] Supply chain risks assessed
- [x] Outdated packages identified
- [x] Dependency tree sizes calculated
- [x] Findings documented and escalated
- [x] Learnings updated for future audits
- [ ] Portal/Backend requires separate dedicated audit
- [ ] License compliance audit pending
- [ ] Pipeline state reporting skipped (no RUN_ID provided)

---

## Next Steps

1. **Immediate:** Contact TheGuardians for security assessment of critical CVEs
2. **This Week:** Apply critical patches to all projects
3. **Sprint Planning:** Schedule major version upgrade work
4. **Follow-up Audit:** 2-3 weeks after patches to verify remediation

---

**Audit completed by:** dependency_auditor  
**Team:** TheInspector  
**Date:** 2026-12-11  
**Status:** Complete - Escalations sent to affected teams
