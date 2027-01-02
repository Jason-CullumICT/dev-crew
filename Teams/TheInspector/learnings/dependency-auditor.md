# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Audit Runs

### 2025-01-02: Initial Full Audit

**Summary:** Critical vulnerabilities detected in 13 package.json workspaces. 58 total CVEs across npm dependencies.

**Critical Packages (Watch List):**
1. `handlebars` <= 4.7.9 — Multiple JavaScript injection CVEs (CRITICAL)
   - AST type confusion vulnerabilities
   - Prototype pollution issues
   - Immediate update to 4.7.10+ required
   
2. `proxy-addr` 1.1.0-2.0.7 — IPv4-mapped IPv6 spoofing (CRITICAL)
   - IP whitelist bypass in X-Forwarded-For parsing
   - Affects authentication/authorization
   - Update to 2.0.8+ required
   
3. `protobufjs` <= 7.6.5 — Arbitrary code execution (CRITICAL)
   - Multiple exploit chains (code injection, prototype pollution, gadgets)
   - Requires audit of .proto file sources
   - Update to 7.6.6+ required
   
4. `cross-spawn` 7.0.0-7.1.0 — Command injection on Windows (CRITICAL)
   - Batch file argument injection
   - Only affects Windows environments
   - Update to 7.0.4+ required

5. `uuid` 9.0.1 vs 14.0.3 — Outdated (5 major versions)
   - Missing buffer bounds check patch
   - Multiple security fixes in newer versions
   - Recommend upgrade to 14.x

6. `js-yaml` <= 3.15.2 — DoS via merge keys (7 separate CVEs)
   - Quadratic/exponential time complexity vulnerabilities
   - Multiple attack vectors (merge chains, omaps, empty sources)
   - All require update to 3.15.3+

7. `brace-expansion` <= 1.1.20 — DoS vulnerabilities (7 CVEs)
   - Stack exhaustion via recursion
   - OOM via unbounded arrays
   - All require update to 1.1.21+

**Audit Tool Availability:**
- ✅ `npm audit --json` — Fully functional across all workspaces
- ✅ `npm outdated --json` — Functional for detecting major version gaps
- ❌ `license-checker` — Not installed; manual license checking done via package.json inspection

**License Compliance Findings:**
- All direct dependencies use standard OSS licenses (MIT, ISC, Apache-2.0, BSD)
- No GPL/AGPL viral licenses detected
- Project is safe for commercial use

**Supply Chain Risk Assessment:**
- 13 package.json manifests across monorepo
- ~1,400+ transitive dependencies total
- Large surface area for supply chain compromise
- Recommendation: Enable npm audit in CI/CD, consider SCA tooling

**Prior CVE Patterns (For Future Audits):**
- Handlebars: Template injection is recurring issue — audit template input sources
- Protobufjs: Code generation vulnerabilities are endemic — review generated .proto usage
- JS-YAML: DoS vulnerabilities are recurring — audit YAML parsing complexity
- Brace-expansion: Building block for many tools — low-level DoS patterns common

**Environment Notes:**
- Node.js version: ~18-20 (inferred from package lockfiles)
- npm version: 10+
- All packages use caret (^) versioning — allows minor/patch updates
- Some transitive duplicates detected (semver, cross-spawn across dev/prod)

**Recommendations for Next Audit (2025-01-09):**
1. Re-audit after applying all P1 fixes
2. Check for abandoned dependency takeovers (esp. low-download packages)
3. Implement Dependabot or npm audit automation in CI
4. Review package.json versioning strategy (consider stricter pinning for security-critical)
5. Add npm audit to pre-commit hooks
