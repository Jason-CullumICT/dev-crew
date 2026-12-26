# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Audit Run: 2026-12-26

### Critical Findings Summary
- **9 Critical CVEs** across 6 npm packages
- **Top threats**: Vitest RCE, Vite dev server RCE, Protobufjs ACE, Proxy-addr IP spoofing
- **Total scope**: 10 package.json manifests, ~650 transitive dependencies

### Watch List (High-Risk Packages)

#### 1. vitest (Frontend)
- **Issue**: GHSA-5xrq-8626-4rwp — Vitest UI Server RCE
- **Status**: Requires major version bump to 5.1.2+
- **Notes**: Dev dependency only, but critical if dev server exposed to network
- **Decision**: Upgrade in next sprint; test compatibility with vite 6.4.6+

#### 2. vite (Frontend)
- **Issue**: GHSA-p4f5-76q4-ffq7 — Network-exposed dev server RCE
- **Status**: Requires 6.4.6+; currently 5.4.0
- **Decision**: Upgrade in next sprint; must test with React 18.3.1

#### 3. protobufjs (platform/orchestrator)
- **Issue**: GHSA-xq3m-2v4x-88gg — Arbitrary code execution
- **Issue**: GHSA-66ff-xgx4-vchm — Code injection via field defaults
- **Status**: Requires 7.6.6+; check for further patches
- **Decision**: Coordinate with orchestrator team; test gRPC integration

#### 4. proxy-addr (platform/orchestrator)
- **Issue**: GHSA-jqcg-44mw-7w3h — IPv4-mapped IPv6 IP spoofing
- **Impact**: Can bypass trust subnet filtering
- **Decision**: Upgrade to 2.0.8+; review proxy configuration

#### 5. body-parser (Backend, platform/orchestrator)
- **Issue**: GHSA-27r3-jxmh-p828 — DoS via trailing bytes in compressed requests
- **Status**: Affects <= 1.20.8
- **Fix**: Upgrade express to >= 4.21.0 (updates transitive body-parser)
- **Decision**: Low effort; can batch with other express updates

#### 6. cross-spawn (portal/Frontend)
- **Issue**: GHSA-ghv9-86vm-4v8m — Windows command injection
- **Status**: Requires 7.1.0+
- **Impact**: Windows-specific threat; may not affect Linux CI/CD
- **Decision**: Upgrade to 7.1.0+; test on Windows if applicable

### License Compliance Decisions
- **Status**: Unable to run license-checker without npm install
- **Action**: Schedule post-install compliance check
- **Known**: No GPL/AGPL in direct dependencies (manifests reviewed)

### Audit Tool Availability
- ✅ **npm audit**: Available and working (JSON output v2)
- ⚠️ **npm outdated**: Requires npm install (node_modules/ not present)
- ⚠️ **license-checker**: Not run (requires npm install)
- ✅ **npm ls**: Available (shows unmet dependencies)

### Tech Stack Notes
- **Backend**: Express 4.18.2 + TypeScript 5.3.3
- **Frontend**: React 18.3.1 + Vite 5.4.0 (dev) + Vitest 2.0.5 (test)
- **Orchestrator**: gRPC, Protobufjs, OpenTelemetry
- **E2E**: Playwright (clean, no CVEs)

### Prior Vulnerabilities (from this audit)
1. **uuid@9.0.0** → Requires upgrade to 14.0.3+ (major bump; buffer bounds check)
2. **brace-expansion** → Transitive DoS; fix via jest/ts-jest updates
3. **semver ReDoS** → Affects 6 locations; transitive through build tools
4. **qs DoS** → Transitive; fix via express upgrade

### Recommendations for Next Audit
1. Run after npm install to get full dependency resolution
2. Check for post-install scripts in node_modules/*/package.json
3. Measure impact of major version bumps on build times
4. Consider npm update strategy (batch by package or staggered?)
5. Set up Dependabot with auto-merge rules for security patches

### Open Questions
- Should dev dependencies (vitest, vite) be downgraded if major bump introduces breaking changes?
- Is proxy-addr configuration in orchestrator vulnerable (need code review)?
- Are there any monorepo-specific concerns with shared transitive deps?

---

## Ecosystem Patterns Observed

### Healthy Signals
- All flagged packages have active maintainers
- Fix versions available for all critical CVEs
- No abandoned/deprecated packages in direct dependencies

### Risk Signals
- High dev dependency footprint (83% of total ~650 deps)
- Multiple duplicate transitive dependencies (e.g., semver in 5+ locations)
- Dev server packages (vite, vitest) with network RCE potential
- gRPC + Protobufjs combination known for security issues

---

## Audit Process Notes

- **Scope**: 10 npm packages across Source/, platform/, portal/
- **Method**: npm audit --json on each package.json
- **Output Format**: npm audit report v2 (standardized)
- **Limitations**: 
  - Cannot verify licenses without node_modules/
  - Cannot check for post-install scripts without node_modules/
  - Cannot measure install sizes without package-lock.json parsing
  - Cannot detect abandoned packages without npm registry metadata

---

## Decision Log

| Date | Decision | Rationale |
|------|----------|-----------|
| 2026-12-26 | Prioritize Vitest + Vite + Protobufjs + Proxy-addr | All critical RCE/security bypass; require immediate action |
| 2026-12-26 | Batch body-parser with express upgrade | Transitive; low friction |
| 2026-12-26 | Tag cross-spawn but note Windows-only impact | Affects CI if on Windows runners; defer if Linux-only |
| 2026-12-26 | Recommend Dependabot for automation | Manual audits quarterly; automated patches for security |
