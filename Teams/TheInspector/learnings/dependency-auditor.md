# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Audit Run: 2026-12-25

### Critical Findings Recorded
1. **proxy-addr IP spoofing (GHSA-jqcg-44mw-7w3h)** - Directly affects trust boundaries in work-item access control due to NO authentication layer in this application
2. **handlebars JS injection (10 CVEs, CVSS up to 9.8)** - Arbitrary code execution in template processing
3. **cross-spawn command injection** - Windows CI/CD exposure

### Watch List (Recurring/High-Priority Packages)
- **handlebars** - 10 known CVEs, complex attack surface; monitor for updates
- **postcss** - Multiple source-map related disclosures; dev-only but affects build
- **brace-expansion** - 7 DoS pathways; appears in glob/npm ecosystem
- **proxy-addr** - Core trust boundary component; audit required
- **@opentelemetry/** - Unbounded memory issues in portal/Backend (50+ packages depending on it)

### Audit Tool Availability
- ✅ npm audit (available, working across all workspaces)
- ✅ npm outdated (available, shows major version gaps)
- ❓ license-checker - Not installed, recommend `npx license-checker` for each workspace
- ❓ govulncheck - No Go modules detected in repo
- ❓ pip-audit - No Python projects detected

### Environment Notes
- **Workspace structure:** Monorepo with npm (no yarn/pnpm)
- **Package managers:** npm only (10+ package-lock.json files)
- **Highest risk area:** portal/Backend (63 CVEs, 550+ dependencies)
- **Cleanest area:** Source/E2E (0 vulnerabilities)
- **Major concern:** Source/Frontend outdated (Vite 3+ versions behind, vitest 3+ versions behind)

### Recommended Policies
1. **Pre-commit hook:** `npm audit --production` with P1/P2 blocking
2. **Automated updates:** Use Dependabot or Renovate for automatic PRs
3. **Audit cadence:** Weekly scans, monthly deep reviews
4. **License policy:** Establish GPL/AGPL acceptance policy before next audit
5. **Monorepo cleanup:** Consolidate semver (appears 5+ times due to npm deduplication failure)

### Next Steps
- Monitor cross-spawn, handlebars, proxy-addr for patch releases
- Schedule emergency security review for portal/Backend (63 CVEs)
- Coordinate with backend-coder for Source/Backend P1 fixes
- Coordinate with frontend-coder for major version updates

---

## Learnings