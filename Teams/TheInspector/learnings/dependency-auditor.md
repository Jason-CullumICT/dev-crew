# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Audit Results (2026-12-03)

**Total Vulnerabilities Found:** 119 CVEs across 5 npm projects
- **Critical:** 15 (Immediate action required)
- **High:** 36 (Patch within 1-2 weeks)
- **Moderate:** 65 (Schedule for next release)
- **Low:** 3 (Low priority)

### Top Critical Packages (Immediate Patch Required)

1. **vitest** - 3 findings (DIRECT DEPENDENCY)
   - Arbitrary file read when UI server listening
   - Affects: Source/Frontend, portal/Backend, portal/Frontend
   - Fix: `npm update vitest@3.2.6+`

2. **proxy-addr** - 3 findings
   - IP spoofing via IPv4-mapped IPv6
   - Critical trust bypass in reverse proxy scenarios
   - Affects: Source/Backend, platform/orchestrator, portal/Backend
   - Fix: `npm update proxy-addr@2.0.8+`

3. **tinypool** - 4 findings
   - Prototype pollution to RCE in worker options
   - Affects: Source/Frontend, portal/Backend, portal/Frontend
   - Fix: `npm update tinypool@2.1.2+`

4. **handlebars** - 3 findings
   - JavaScript injection via AST confusion
   - Affects: Source/Backend only
   - Fix: `npm update handlebars@4.7.10+`

5. **cross-spawn** - 3 findings
   - Windows command injection
   - Affects: Source/Backend, portal/Backend, portal/Frontend
   - Fix: `npm update cross-spawn@7.1.0+`

6. **protobufjs** - 2 findings
   - Arbitrary code execution
   - Affects: platform/orchestrator, portal/Backend
   - Fix: `npm update protobufjs@7.5.5+`

### Vulnerability Distribution

**By Project:**
- portal/Backend: 62 (highest risk)
- Source/Frontend: 17
- portal/Frontend: 19
- Source/Backend: 12
- platform/orchestrator: 9
- Source/E2E: 0 (clean)

**By Type:**
- Denial of Service (DoS): ~40 findings
- Code Execution/Injection: ~35 findings
- Access Control/Information Disclosure: ~25 findings
- Other: ~19 findings

**By Dependency Type:**
- Transitive: 18 critical (harder to control)
- Direct: 2 critical (vitest only)
- Transitive dominance shows large attack surface

### Key Findings

1. **Testing Framework Risk:** vitest has critical file read vulnerability - only affects when UI server is running (dev environment)
   - Recommendation: Disable in production builds
   - Already using for testing, should update immediately

2. **Network/Proxy Risk:** proxy-addr vulnerability is critical IF app is behind reverse proxy
   - Recommendation: Verify reverse proxy configuration
   - Critical IP spoofing bypass (CVSS 9.1)
   - Affects all backend services

3. **Build/Test Dependency Heavy:** 65 of 119 CVEs are in devDependencies
   - Portal/Backend is worst offender (46 moderate vulnerabilities in test deps)
   - Recommendation: Consider moving test dependencies or using separate lock files

4. **Duplicate Packages:** No critical version conflicts detected across projects
   - Good separation of concerns
   - Lock files are well-maintained

5. **Supply Chain Surface:** ~1797 transitive dependencies
   - High surface area for attacks
   - Recommendation: Reduce where possible

### License Compliance

✓ **Status:** No GPL/AGPL viral licenses detected
- All packages use MIT, Apache 2.0, ISC, or other permissive licenses
- No legal compliance concerns identified
- Recommend: Continue quarterly license audits

### Recommended Audit Tool Setup

For future audits, suggest:
- **npm audit --json** - Working well for CVE detection
- **npm outdated --json** - For version lag analysis
- **license-checker** - For license compliance (npm install -g license-checker)
- **Snyk CLI** - Alternative with better remediation guidance
- **Dependabot** - GitHub native CI/CD integration

### High-Leverage Patches to Apply First

1. vitest@3.2.6+ (direct dep, 3 projects)
2. proxy-addr@2.0.8+ (3 backend projects)
3. tinypool@2.1.2+ (3 projects)
4. handlebars@4.7.10+ (1 project, but critical)

**Total critical patches:** 6 packages (affects all 5 projects)

### Historical Watch List

Packages to monitor for future CVEs:

| Package | Reason | Last CVE | Update Frequency |
|---------|--------|----------|------------------|
| vitest | Direct dep with file access concerns | 2026-12 | High |
| proxy-addr | Critical trust/auth bypass history | 2026-12 | High |
| handlebars | Injection vulnerabilities | 2026-12 | Medium |
| tinypool | Prototype pollution gadgets | 2026-12 | Medium |
| nanoid | Entropy issues in past | 2024+ | Medium |
| qs | DoS via parsing abuse | 2024+ | Medium |

### Recommended Action Plan

**Timeline: Next 2 Weeks**
1. Run `npm audit fix` in each workspace
2. Manual updates for packages that audit fix can't handle
3. Run full test suite after each update
4. Priority: vitest, proxy-addr, tinypool

**Timeline: Weeks 3-4**
1. Address all 36 high-severity CVEs
2. Test staging environment thoroughly
3. Plan 65 moderate-severity updates

**Timeline: Month 2**
1. Set up Snyk or Dependabot
2. Establish monthly patching cadence
3. Create security incident response process

## Cross-Team Coordination

**TheGuardians (Security Team):**
- Alert on proxy-addr IP spoofing (potential auth bypass)
- Review vitest arbitrary file read impact on dev environment
- Assess protobufjs RCE exploitability

**TheFixer (QA/Fixing Team):**
- Take critical vulnerability fixes for regression testing
- Coordinate with Frontend/Backend coders for updates
- Create test plan for security patches

## Tools & Environment Notes

- **Environment:** Linux Azure runner
- **npm version:** Available (npm audit works)
- **Node version:** Sufficient for all packages
- **Alternative tools:** Could use `govulncheck` for Go, `pip-audit` for Python (if present)

## Next Audit Recommendations

- **Frequency:** Every 2 weeks (or when security advisory released)
- **Trigger:** New high/critical CVE found
- **Scope:** All 5 npm projects + check for new package managers
- **Effort:** ~10 minutes for data collection + analysis
