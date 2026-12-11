# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Audit Run 2026-12-11

### Critical Findings Summary
- **Total vulnerabilities across all projects:** 138 (15 critical, 36 high, 84 moderate, 3 low)
- **Most critical package:** vitest (direct dep in Frontend, enables dev-time RCE)
- **Highest-risk project:** portal/Backend (62 vulns, likely legacy/unmanaged code)
- **Cleanest project:** Source/E2E (0 vulnerabilities)

### Critical CVEs Requiring Immediate Action
1. **proxy-addr (GHSA-jqcg-44mw-7w3h)** - IPv4-mapped IPv6 spoofing (CVSS 9.1)
   - Affects: Source/Backend (via express dependency chain)
   - Action: npm update proxy-addr to >=2.0.8

2. **handlebars (GHSA-2w6w-674q-4c4q, GHSA-8r5x-fm3f-whwj)** - JavaScript injection (CVSS 9.8)
   - Affects: Source/Backend (via babel/jest deps)
   - Action: npm update handlebars to >=4.7.10

3. **cross-spawn (GHSA-ghv9-86vm-4v8m)** - Windows command injection
   - Affects: Source/Backend, portal/Backend (via jest/babel)
   - Action: npm update cross-spawn to >=7.1.1
   - Windows CI/CD environments are at risk

4. **vitest (GHSA-5xrq-8626-4rwp)** - Dev-time arbitrary file read/execution (CVSS 9.8)
   - Affects: Source/Frontend (DIRECT DEPENDENCY)
   - Action: npm update vitest to >=5.1.2 (MAJOR VERSION CHANGE)
   - Blocks deployment - dev environment compromise vector
   - Breaking changes likely; requires testing

5. **tinypool (GHSA-5gmw-xhrv-c9v3)** - Prototype pollution to RCE
   - Affects: Source/Frontend (via vitest)
   - Action: npm update vitest (brings tinypool >=2.1.2)

6. **protobufjs (GHSA-66ff-xgx4-vchm)** - Code injection in generated code
   - Affects: platform/orchestrator
   - Action: npm update protobufjs to >=7.5.6

### Packages with Recurring Issues
- **handlebars**: Multiple related CVEs (11+ across versions)
- **brace-expansion**: 3 related DoS CVEs
- **browserslist**: 2 memory/prototype pollution issues

### Optional Dependencies Concern
- Source/Frontend has **50 optional dependencies** (unusual for a React app)
  - Increases supply chain attack surface
  - Recommendation: Audit and remove unused optional deps

### Dependency Tree Analysis
| Project | Total | Prod | Dev | Optional | Status |
|---------|-------|------|-----|----------|--------|
| Backend | 411 | 102 | 310 | 2 | Moderate - well-structured |
| Frontend | 230 | 9 | 222 | 50 | ⚠️ High sprawl - 50 optional |
| E2E | - | - | - | - | ✓ Clean (0 vulns) |
| Orchestrator | - | - | - | - | 2 critical CVEs |
| portal/Backend | - | - | - | - | 5 critical (worst project) |
| portal/Frontend | - | - | - | - | 3 critical |

### Outdated Major Versions Requiring Major Upgrades
- Backend: express 4→5, pino 8→10, uuid 9→14
- Frontend: react 18→19, react-dom 18→19, react-router-dom 6→7
- These are breaking changes requiring comprehensive testing

### License Compliance
- **Status:** Not yet audited
- **Action:** Run `npm audit --json` and extract license metadata
- **Watch for:** GPL/AGPL in non-GPL projects (viral license risk)

### Audit Tool Availability
- npm audit: ✓ Available (npm 10+)
- pip-audit: Not tested
- go vuln check: Not needed (no Go modules detected)
- Recommended: Set up Dependabot/Renovate for continuous monitoring

### Team Coordination Needed
- **TheGuardians (Security):** Assess all 15 critical CVEs, especially RCE vectors
- **TheFixer (Code Quality):** Plan major version upgrades with breaking changes
- **Quality Oracle:** Justify 50 optional deps in Frontend, reduce if unused

## Recommendations for Next Audit
1. Focus on portal/Backend separately (62 vulnerabilities warrants investigation)
2. Establish automated weekly audit checks
3. Document license decisions for compliance trail
4. Create upgrade plan for major version changes
5. Implement SLA: Critical fixes within 24h, High within 1 week
