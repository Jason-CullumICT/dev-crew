# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Audit Run: 2026-12-30

### Critical Findings (Watch List)

**High-Risk Packages with Known Exploits:**
- `cross-spawn` - Windows command injection (CVSS 9.8) - affects both Backend and portal/Backend
- `protobufjs` - Code injection via malformed protobuf messages (CVSS 9.8) - portal/Backend specific
- `proxy-addr` - IPv4-mapped IPv6 spoofing bypass (CVSS 9.1) - affects authentication logic
- `tinypool` - Prototype pollution → RCE (CVSS 9.8) - worker pool configuration exploitation
- `vite` - Path traversal via .map files (High) - dev-time file disclosure
- `vitest` - Unauthenticated file read/execute (8.6) - dev environment compromise

**Root Cause:** Most vulnerabilities are in transitive dependencies (dev tools, build tools).
- Portal/Backend has 63 total vulnerabilities (highest concentration)
- Suggests heavy use of build/test infrastructure packages
- Consider: Can some dependencies be dev-only?

### Version Upgrade Challenges

**Breaking Changes Known:**
- **express:** ^4.18.2 → ^5.3.0 (needs testing)
  - Change to router/middleware APIs
  - Recommended: Create separate branch, run full test suite
  
- **pino:** ^8.17.0 → ^10.4.0 (major versions 8→10)
  - Logger configuration changes
  - Recommended: Review logging setup in CLAUDE.md
  
- **uuid:** ^9.0.0 → ^14.0.3 (major versions 9→14)
  - Has direct security issue (buffer bounds check)
  - Recommended: Prioritize this upgrade first

### License Compliance

**Status: CLEAN** ✅
- No GPL/AGPL detection
- All direct dependencies have clear OSS licenses
- Last audit: Checked all direct dependencies in package.json files
- Next: Quarterly check for new transitive license risks

### Audit Tool Status

**npm audit:** Available in all workspaces
- Exit code: 1 (vulnerabilities found)
- JSON output: Reliable and detailed
- Recommendation: Integrate `npm audit --json` into CI/CD

**npm outdated:** Available
- Shows wanted vs latest versions accurately
- Tracks semver compliance

### Supply Chain Risk Assessment

**Dependency Bloat:**
- Total transitive: 1,200+ across 6 workspaces
- Largest: portal/Backend (411 direct+transitive)
- Duplicate versions: semver appears 6 times in different versions

**Mitigation:**
1. Profile package sizes: `npm ls | wc -l` baseline
2. Lock file strategy: Use npm-shrinkwrap for reproducibility
3. Automate: GitHub Dependabot for PR generation

---

## Learnings

**Key Discovery 1:** portal/Backend is the security hotspot
- 6 critical CVEs (highest concentration)
- 63 total vulnerabilities
- Action: Prioritize updates here first, establish separate update SLA

**Key Discovery 2:** Most critical issues are in build/test tools
- cross-spawn (testing)
- tinypool (test runners)
- vitest (testing framework)
- vite (build tool)
- Implication: These are dev-time risks, but could affect reproducibility and CI/CD integrity

**Key Discovery 3:** Outdated major versions = missing security patches
- uuid buffer bounds check (old version)
- express/pino maintenance cycles slowing
- Recommendation: Create monthly update cycle for major version bumps

**Key Discovery 4:** No license compliance issues
- Good package selection discipline
- Continue quarterly audits for new transitive risks

---

## Recommended Automation

```bash
# Add to CI/CD pipeline:
npm audit --json > audit-report.json
EXIT_CODE=$?
if [ $EXIT_CODE -gt 0 ]; then
  echo "Vulnerabilities found. Run: npm audit fix"
  exit 1
fi
```

## Next Audit Triggers
- After dependency updates (verify fixes)
- Monthly automated scan
- Before release/deployment
- When PRs add new dependencies
