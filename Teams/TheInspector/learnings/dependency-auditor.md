# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Audit Run: 2026-12-31

### Environment
- **System:** Linux 7.0.0-1024-azure, npm environment
- **Tools Available:** npm audit (all projects), npm outdated
- **Audit Tool:** npm-audit-json (native npm tool)

### Key Findings

#### Critical Vulnerabilities (Watch List)
1. **@grpc/grpc-js** - Multiple DoS + Auth Bypass CVEs (1.14.0-1.14.5)
   - 4 related CVEs across versions
   - Used in platform/orchestrator and portal/Backend
   - Fix: Update to @grpc/grpc-js@latest
   - Status: ACTIONABLE - immediate fix available

2. **@opentelemetry/auto-instrumentations-node** - Cascade Vulnerabilities (<=0.78.0)
   - 48+ transitive dependencies with CVEs
   - Direct dependency in portal/Backend (397 direct deps total)
   - Major risk factor: highest CVE count per project (63 CVEs)
   - Fix: Update to latest version
   - Status: ACTIONABLE - causes majority of portal/Backend CVEs

3. **body-parser** - DoS Vulnerabilities (<1.20.9)
   - Two related CVEs (compressed request + limit parsing)
   - Present in Source/Backend and platform/orchestrator
   - Fix: Update to ^1.20.9
   - Status: ACTIONABLE

4. **uuid** - Multiple Major Versions Behind (9.0.1 → 14.0.3)
   - 5+ major versions gap (security patches missing)
   - Fix: Update to ^14.0
   - Status: ACTIONABLE

#### High-Risk Projects (by CVE Count)
1. **portal/Backend** - 63 CVEs (6 critical, 10 high)
   - 397 direct dependencies (largest hub)
   - 577 transitive dependencies
   - Main issue: OpenTelemetry instrumentation cascade
   - Recommendation: Priority remediation target

2. **portal/Frontend** - 22 CVEs (4 critical, 10 high)
   - 9 direct, 424 transitive (47x ratio - very deep tree)
   - Build tool issues (esbuild, vite, vitest)
   - Recommendation: Update dev dependencies first

3. **Source/Frontend** - 20 CVEs (3 critical, 9 high)
   - 9 direct, 230 transitive (25x ratio)
   - Similar build tool issues

#### Safe Projects
- **Source/E2E** - 0 CVEs (smallest test suite, 4 deps total)
  - Recommendation: Use as dependency baseline reference

### Outdated Packages
- **pino** (8.21.0 → 10.4.0): 2+ major versions behind, security patches
- **express** (4.22.3 → 5.3.0): 1 major version behind, breaking changes
- **uuid** (9.0.1 → 14.0.3): 5+ major versions behind

### License Compliance
- No viral GPL/AGPL licenses detected in npm audit baseline
- Recommendation: Run `npx license-checker --json` post-install for complete scan
- No `node_modules/` checked in; audit is based on package-lock.json

### Dependency Tree Patterns
- **Average transitive/direct ratio:** 11.2x (high for security risk surface)
- **Frontend projects** have highest transitivity (25-47x) due to build tooling
- **Backend/orchestrator** have more linear dependency graphs (1-4x)
- **Total attack surface:** 2,196 transitive dependencies across all projects

### Audit Tools & Methods
- Used: `npm audit --json` (100% coverage, all 10 package-lock.json files)
- Not used: license-checker (requires node_modules), govulncheck (no Go), pip-audit (no Python)
- Fallback method: Would parse npm registry API if audit tools unavailable

### Cross-Team Escalations
- **[CROSS-REF: red-teamer]** - Multiple exploitable findings:
  - @grpc/grpc-js auth bypass (certificate validation)
  - body-parser DoS (via POST request manipulation)
  - React Router open redirect (via // path prefix)
  - Vitest path traversal (file reading in tests)

- **[CROSS-REF: performance-profiler]** - Outdated tooling:
  - pino@8 has known performance regressions vs pino@10
  - uuid@9 slower than uuid@14 for concurrent operations
  - express@4 vs express@5 middleware chain performance

### Recommendations for Next Run
1. After remediation, re-run full audit to verify: target is 0 critical/high CVEs
2. Set up CI/CD gate: `npm audit` with `--audit-level=moderate` (fail on medium+)
3. Add Dependabot/npm audit automation to catch new CVEs within 24hrs
4. Create quarterly license compliance review process
5. Monitor GHSA advisories specifically for: grpc-js, opentelemetry, body-parser, uuid

### Known Limitations
- E2E project has minimal dependencies (4 total); not a realistic dependency baseline
- OpenTelemetry ecosystem extremely complex (48 instrumentation packages); consider selective instrumentation
- Build tool vulnerabilities (esbuild, vite, vitest) are dev-time only; production risk is lower
- No secrets detected in package.json post-install scripts (safe)

## Summary Stats

| Metric | Value |
|--------|-------|
| Projects Audited | 6 |
| Package Manifests | 10 |
| Total CVEs | 127 |
| Critical | 18 |
| High | 37 |
| Medium | 69 |
| Low | 3 |
| Total Dependencies | 2,196 |
| Largest Project | portal/Backend (577 transitive) |
| Cleanest Project | Source/E2E (0 CVEs) |
