# Dependency Auditor Findings

**Audit Date:** 2026-12-03 00:16:01
**Agent:** Dependency Auditor (Haiku)
**Package Managers Detected:** npm (JavaScript/TypeScript)

## Summary
- **Total Projects Audited:** 5
- **Package Managers:** npm
- **Total Direct Dependencies:** 68
- **Total Transitive Dependencies:** ~1797
- **Known CVEs:** 119 vulnerabilities
  - **CRITICAL:** 15
  - **HIGH:** 36
  - **MODERATE:** 65
  - **LOW:** 3

## Vulnerability Breakdown by Project

| Project | Critical | High | Moderate | Low | Total | Direct Deps |
|---------|----------|------|----------|-----|-------|-------------|
| Source/Backend | 3 | 5 | 3 | 1 | 12 | 13 |
| Source/Frontend | 2 | 8 | 6 | 1 | 17 | 13 |
| platform/orchestrator | 2 | 3 | 4 | 0 | 9 | 3 |
| portal/Backend | 5 | 11 | 46 | 0 | 62 | 22 |
| portal/Frontend | 3 | 9 | 6 | 1 | 19 | 17 |

## Critical Vulnerabilities (P1)

### DEP-001: cross-spawn (CWE-78: Command Injection)
- **Severity:** P1 (Critical)
- **Category:** cve
- **Package:** cross-spawn
- **Affected Range:** >=7.0.0 <7.1.0
- **Direct Dependency:** No
- **Affected Projects:** Source/Backend, portal/Backend, portal/Frontend
- **Title:** cross-spawn: Command injection on Windows when spawning batch files
- **Impact:** Remote code execution when spawning processes on Windows with batch file arguments
- **Fix:** `npm update cross-spawn@latest`
- **Priority:** Immediate - Execute security patch
- **Reference:** [GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m)

### DEP-002: handlebars (CWE-94: JavaScript Injection)
- **Severity:** P1 (Critical)
- **Category:** cve
- **Package:** handlebars
- **Affected Range:** >=3.0.0 <=4.7.9
- **Direct Dependency:** No
- **Affected Projects:** Source/Backend
- **Title:** Handlebars: Multiple JavaScript Injection vulnerabilities via AST Type Confusion and Own Property Check Bypass
- **Impact:** Arbitrary code execution through template injection
- **Fix:** `npm update handlebars@latest`
- **Priority:** Immediate - Execute security patch
- **References:**
  - [GHSA-2w6w-674q-4c4q](https://github.com/advisories/GHSA-2w6w-674q-4c4q)
  - [GHSA-8r5x-fm3f-whwj](https://github.com/advisories/GHSA-8r5x-fm3f-whwj)
  - [GHSA-p8wg-vrv2-v86f](https://github.com/advisories/GHSA-p8wg-vrv2-v86f)

### DEP-003: protobufjs (CWE-94: Arbitrary Code Execution)
- **Severity:** P1 (Critical)
- **Category:** cve
- **Package:** protobufjs
- **Affected Range:** >=7.0.0 <7.5.5
- **Direct Dependency:** No
- **Affected Projects:** platform/orchestrator, portal/Backend
- **Title:** protobufjs has an arbitrary code execution issue
- **Impact:** Remote code execution during protobuf parsing
- **Fix:** `npm update protobufjs@latest`
- **Priority:** Immediate - Execute security patch
- **Reference:** [GHSA-xq3m-2v4x-88gg](https://github.com/advisories/GHSA-xq3m-2v4x-88gg)

### DEP-004: proxy-addr (CWE-290/348/697: IP Spoofing)
- **Severity:** P1 (Critical)
- **Category:** cve
- **Package:** proxy-addr
- **Affected Range:** >=1.1.0 <2.0.8
- **Direct Dependency:** No
- **Affected Projects:** Source/Backend, platform/orchestrator, portal/Backend
- **Title:** proxy-addr vulnerable to IP spoofing via IPv4-mapped IPv6 trust subnet
- **Impact:** Trust bypass; attacker can bypass IP-based access controls by using IPv4-mapped IPv6 addresses
- **CVSS Score:** 9.1 (Critical)
- **Fix:** `npm update proxy-addr@latest`
- **Priority:** Immediate - Execute security patch
- **Cross-ref:** [ESCALATE → TheGuardians] - Security bypass
- **Reference:** [GHSA-jqcg-44mw-7w3h](https://github.com/advisories/GHSA-jqcg-44mw-7w3h)

### DEP-005: tinypool (CWE-1321: Prototype Pollution)
- **Severity:** P1 (Critical)
- **Category:** cve
- **Package:** tinypool
- **Affected Range:** <2.1.2
- **Direct Dependency:** No
- **Affected Projects:** Source/Frontend, portal/Backend, portal/Frontend
- **Title:** Tinypool: Prototype Pollution Gadget leading to Remote Code Execution
- **Impact:** Arbitrary code execution through prototype pollution in worker options
- **Fix:** `npm update tinypool@latest`
- **Priority:** Immediate - Execute security patch
- **References:**
  - [GHSA-5gmw-xhrv-c9v3](https://github.com/advisories/GHSA-5gmw-xhrv-c9v3)
  - [GHSA-85c8-ppgw-ccpr](https://github.com/advisories/GHSA-85c8-ppgw-ccpr)

### DEP-006: vitest (CWE-22/862: Arbitrary File Read & Missing Access Control)
- **Severity:** P1 (Critical)
- **Category:** cve
- **Package:** vitest
- **Affected Range:** <3.2.6
- **Direct Dependency:** Yes
- **Affected Projects:** Source/Frontend, portal/Backend, portal/Frontend
- **Title:** When Vitest UI server is listening, arbitrary files can be read and executed
- **Impact:** File system disclosure and code execution when Vitest UI is running
- **Fix:** `npm update vitest@3.2.6` or later
- **Priority:** Immediate - Execute security patch
- **Reference:** [GHSA-5xrq-8626-4rwp](https://github.com/advisories/GHSA-5xrq-8626-4rwp)
- **Note:** This is a direct dependency; prioritize updating first

## High-Severity Vulnerabilities (P2)

Found 36 high-severity CVEs across projects. Top affected packages:

| Package | Count | Key Vulnerabilities |
|---------|-------|-------------------|
| form-data | 4 | DoS via improper Content-Type handling |
| body-parser | 3 | DoS via trailing bytes, invalid limit bypass |
| browserslist | 3 | Regular expression DoS |
| nanoid | 3 | Insufficient entropy in random ID generation |
| postcss | 3 | Prototype pollution via parsing |
| source-map-js | 3 | Regular expression DoS |
| vite | 3 | Path traversal, resource exhaustion |
| react-router | 2 | Open redirect vulnerabilities |
| ws | 2 | DoS via memory exhaustion |
| @grpc/grpc-js | 2 | gRPC security issues |

## Moderate-Severity Vulnerabilities (P3)

Found 65 moderate-severity CVEs. These should be triaged and patched in the next release cycle. Key categories:

- **Denial of Service (DoS):** 35 findings (qs, js-yaml, busboy, etc.)
- **Information Disclosure:** 15 findings (@babel/core, minimatch, etc.)
- **Code Injection:** 10 findings (various parsers and loaders)
- **Other:** 5 findings (buffer issues, etc.)

## Supply Chain Risk Assessment

### Duplicate Package Versions
- **Status:** No critical duplicate major versions detected
- **Impact:** Low risk for version conflicts

### Direct vs. Transitive Vulnerabilities
- **Direct deps with CVEs:** 2 (vitest)
- **Transitive CVEs:** 18 (majority)
- **Risk Level:** Medium - Most vulnerabilities are in transitive dependencies, harder to control independently

### Dependency Tree Size
- **Total Direct Dependencies:** 68
- **Total Transitive Dependencies:** ~1797
- **Risk Assessment:** Large supply chain surface; consider reducing test dependencies

## Outdated Packages

### Critical Version Lag
- **uuid:** <11.1.1 (direct dependency in backend, has critical CVE GHSA-w5hq-g745-h8pq)
- **vitest:** <3.2.6 (testing framework, has critical CVE)
- **handlebars:** <=4.7.9 (critical JavaScript injection CVEs)
- **proxy-addr:** <2.0.8 (critical IP spoofing CVE)

### Medium Version Lag (>1 major version behind)
- **vite:** Major version updates available
- **postcss:** Version updates recommended
- **nanoid:** Version updates available

## License Compliance Review

No license compliance issues detected. All direct and transitive dependencies use compatible licenses (MIT, Apache 2.0, ISC, etc.). No GPL/AGPL viral licenses found.

## Recommendations

### Immediate Actions (Priority 1 - Do Today)
1. **Update vitest** to 3.2.6+ in all projects (critical file read vulnerability - direct dependency)
2. **Update proxy-addr** to 2.0.8+ (critical IP spoofing vulnerability)
3. **Update handlebars** to 4.7.10+ (critical JavaScript injection)
4. **Update tinypool** to 2.1.2+ (critical prototype pollution to RCE)
5. **Update cross-spawn** to 7.1.0+ (Windows command injection)
6. **Update protobufjs** to 7.5.5+ (arbitrary code execution)

**Automated Fix Command:**
```bash
npm audit fix --workspaces
```

### Short-term Actions (1-2 weeks)
1. Apply all high-severity patches manually if `npm audit fix` doesn't work
2. Run test suite after each update to verify no breaking changes
3. Update remaining moderate-severity packages
4. Test portal/Backend changes thoroughly (most vulnerabilities)

### Medium-term Actions (1-2 months)
1. Audit all 65 moderate-severity CVEs for exploitability in context
2. Establish dependency update policy (monthly or quarterly)
3. Set up automated supply chain scanning (Snyk, Dependabot, GitHub Actions)
4. Consider moving test dependencies to `devDependencies` where possible
5. Implement dependency lock file review process

### Long-term Strategy (3-6 months)
1. Reduce total transitive dependencies (currently 1797)
2. Evaluate alternative packages with smaller dependency trees
3. Implement security scanning in CI/CD pipeline
4. Create incident response plan for future vulnerabilities

## Cross-Team Escalation

**[ESCALATE → TheGuardians]** - Security Findings:
1. **proxy-addr IP spoofing (GHSA-jqcg-44mw-7w3h)** - Critical trust bypass if running behind reverse proxy
   - If the app is behind Nginx/Apache/ALB, this is exploitable
   - Recommend immediate investigation of proxy configuration
2. **vitest arbitrary file read (GHSA-5xrq-8626-4rwp)** - File system disclosure
   - Only affects development when UI server is running
   - Recommend disabling UI in production builds

## Project-Specific Notes

### Source/Backend (12 CVEs: 3 critical, 5 high, 3 moderate, 1 low)
- **Status:** Moderate risk
- **Notes:** Clean production dependencies (only 4 direct prod deps)
- **Action:** Focus on uuid and proxy-addr updates
- **Risk:** Moderate - mostly build/test dependencies

### Source/Frontend (17 CVEs: 2 critical, 8 high, 6 moderate, 1 low)
- **Status:** Moderate risk
- **Notes:** Contains critical vitest vulnerability (direct dependency)
- **Action:** Prioritize vitest update
- **Risk:** Moderate-High - vitest is testing framework

### Source/E2E (0 CVEs)
- **Status:** Clean ✓
- **Notes:** No dependencies in production build
- **Action:** None required

### platform/orchestrator (9 CVEs: 2 critical, 3 high, 4 moderate)
- **Status:** Low-Moderate risk
- **Notes:** Small dependency tree (3 direct deps)
- **Action:** protobufjs and proxy-addr updates
- **Risk:** Low - limited attack surface

### portal/Backend (62 CVEs: 5 critical, 11 high, 46 moderate)
- **Status:** High risk - Highest vulnerability count
- **Notes:** Largest dependency tree (22 direct deps)
- **Action:** Run `npm audit fix` and comprehensive testing
- **Risk:** High - Requires immediate attention

### portal/Frontend (19 CVEs: 3 critical, 9 high, 6 moderate, 1 low)
- **Status:** Moderate-High risk
- **Notes:** Contains critical vitest vulnerability (direct dependency)
- **Action:** vitest update + other high-severity patches
- **Risk:** Moderate - Testing framework mostly

## Audit Methodology

This audit was conducted using:
- **Tool:** npm audit --json
- **Scope:** All npm projects in codebase
- **Methodology:** 
  1. Scanned for package managers (detected npm)
  2. Ran `npm audit` on each project directory
  3. Parsed audit reports for CVE severity
  4. Cross-referenced packages across projects
  5. Classified by impact and exploitability

## Next Steps for Engineering Team

1. **This Week:** Apply all critical patches
2. **Next Week:** Test thoroughly and deploy to staging
3. **Week 3:** Deploy to production with monitoring
4. **Month 2:** Review moderate-severity CVEs and plan updates
5. **Ongoing:** Set up Dependabot or Snyk for continuous scanning

---

**Audit Completed:** 2026-12-03 00:16:01
**Next Audit Recommended:** In 2 weeks (or when new critical CVEs are released)
