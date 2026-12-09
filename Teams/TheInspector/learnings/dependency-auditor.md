# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Audit Run: 2026-12-09

### Key Findings

**CVE Summary:**
- **Total CVEs across all packages:** 138
- **Critical:** 15 (handlebars, proxy-addr, cross-spawn, etc.)
- **High:** 44 (brace-expansion, body-parser, browserslist, postcss, react-router, etc.)
- **Moderate:** 72+ across all packages

**Most Severe Packages (Watch List):**
1. **handlebars** — 11+ JavaScript injection CVEs, all severity critical/high
2. **brace-expansion** — 7+ DoS CVEs via recursive expansion
3. **postcss** — 4+ path traversal/file read CVEs via sourceMappingURL
4. **react-router** — 5+ open redirect + ReDoS CVEs
5. **proxy-addr** — IP spoofing (critical, impacts Express trust chain)
6. **js-yaml** — Quadratic CPU consumption via merge-key chains
7. **nanoid** — Integer overflow + infinite loop

**Severely Outdated Packages:**
- **uuid:** 9.0.1 (should be 14.0.3) — 5 major versions behind
- **pino:** 8.21.0 (should be 10.4.0) — 2 major versions behind
- **express:** 4.22.3 (latest 5.3.0) — breaking change, requires careful migration

### Supply Chain Observations

1. **Portal/Backend has the largest footprint:** 578 total dependencies (397 prod + 181 dev)
   - 62 CVEs in this single package
   - Should be pruned — debug UI shouldn't be this complex
   
2. **Portal/Frontend:** 425 total dependencies (416 dev)
   - Excessive dev dependencies for a minimal UI
   - Candidate for dependency reduction

3. **Source/E2E:** Cleanest package — 4 deps, 0 CVEs ✓
   - Model for minimal dependency footprint

### Audit Tool Status

- **npm audit:** Works perfectly in this environment (v11.19.1)
- **npm outdated:** Useful for tracking major version gaps
- **Lock files:** All projects have lock files (193 KB backend, 75 KB frontend)
- **Post-install scripts:** None detected in direct dependencies (good security posture)

### License Compliance Notes

- No GPL/AGPL libraries detected in direct dependencies
- All major packages use MIT/Apache 2.0 (permissive licenses)
- No UNLICENSED packages found

### Recommendations for Next Run

1. **Post-update:** Rerun `npm audit` after applying patches to confirm CVE remediation
2. **Dependency pruning:** Analyze and reduce Portal package dependencies
3. **Automated scanning:** Set up Dependabot/Renovate for continuous monitoring
4. **Major version planning:** Plan uuid and pino upgrades (breaking changes)
5. **React 19 migration:** Plan React/React-DOM upgrade to 19.x (1 major behind)

### Known Non-Issues

- Express 5.x migration is optional (4.x is LTS-compatible); stay on 4.x for stability
- React 18.x is still widely supported; React 19 migration is not urgent but recommended
- Cross-spawn Windows CVE only affects Windows deployment path

---

## Learnings

**Watch List (High Recurrence):**
- handlebars: Consistently has high-severity code injection CVEs. Keep pinned to latest.
- brace-expansion: Fundamental DoS issues in glob expansion. Likely to have recurring CVEs.
- react-router: Multiple open redirect bypasses. Upgrade when new versions available.
- postcss: Sourcemap handling has persistent security issues. Monitor closely.

**Team Decisions:**
- None yet — awaiting team consensus on upgrade strategy

**Environment Notes:**
- npm is v11.19.1 (modern)
- npm audit JSON output is reliable and machine-parseable
- All lock files are present and up-to-date
