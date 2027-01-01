# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Learnings

### Audit Run: 2025-01-01

#### Critical Vulnerabilities Identified (21 Total)
- **cross-spawn** (Windows RCE) - Present in 5/6 packages, urgent update to >=7.1.0
- **vite/vitest** (Path traversal + file read) - Frontend tooling, update to latest
- **tinypool** (Prototype pollution RCE) - Worker thread library, critical in portal
- **handlebars** (AST injection RCE) - Template engine, update to >=4.7.9
- **proxy-addr** (IPv6 spoofing) - Access control bypass in express middleware
- **protobufjs** (Code injection) - Portal/Backend specific, update to latest

#### High-Priority Issues (47 Total)
- **body-parser** - DoS via unbounded limit parameter
- **brace-expansion** - ReDoS/memory exhaustion
- **browserslist** - OOM via unbounded cache growth
- **form-data** - CRLF injection attacks

#### Supply Chain Observations
- No post-install scripts found ✅
- Portal/Backend has 578 transitive deps (142x multiplier) - very large attack surface
- All main packages exceed 200 transitive dependencies
- License compliance check needed (use `npx license-checker`)

#### Tools Availability
- ✅ npm audit available and working
- ✅ npm outdated working
- ✅ jq available for JSON processing
- ✅ Can parse package-lock.json for transitive dep counts
- ⚠️ License-checker not installed globally; recommend adding to CI

#### Recommendations for Future Audits
1. Add npm audit failure gates to CI/CD (fail on critical)
2. Implement Dependabot or Renovate for automated updates
3. Monthly audit schedule + event-driven audits on major dependency changes
4. Dependency consolidation review - too many transitive deps
5. Disable Vitest UI in production/CI environments
6. Pin lock files with `npm ci` in CI/CD

#### Watch List
- **cross-spawn**: Repeated critical issue across multiple projects - consider alternative or tight pinning
- **vite/vitest**: Rapidly evolving security posture, recommend staying on latest
- **browserslist**: OOM pattern suggests under-tested with high load - monitor
