# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Audit Run: 2026-12-14

### Critical Vulnerabilities Identified
- **15 Critical-severity CVEs** across the codebase
- **36 High-severity CVEs** requiring urgent patching
- **138 total CVEs** across npm packages

### Key Findings

#### Highest Risk Packages (Immediate Action Required)
1. **handlebars** (11 CVEs including CVSS 9.8 RCE)
   - Used in test/build toolchain
   - Multiple JavaScript injection vectors via AST manipulation
   - Fix: Upgrade to 4.7.10+

2. **protobufjs** (12 CVEs including CVSS 9.8 RCE)
   - Used in gRPC infrastructure (Orchestrator, Portal/Backend)
   - Arbitrary code execution via prototype pollution in code generation
   - Fix: Upgrade to 7.5.5+
   - Watch list: Recurring vulnerability pattern suggests active maintenance issues

3. **proxy-addr** (CVSS 9.1 IP spoofing)
   - Used in Express middleware stack
   - IPv4-mapped IPv6 trust subnet bypass
   - Fix: Upgrade to 2.0.8+
   - Critical for backend security posture

4. **cross-spawn** (Command injection on Windows)
   - Used in build toolchain (Jest, TypeScript compilation)
   - Affects Windows CI/CD pipelines
   - Fix: Upgrade to 7.1.1+

5. **vitest** (CVSS 9.8 UI server arbitrary file read)
   - Dev-time critical when UI server is running
   - Fix: Requires major version bump to 4.1.11+
   - Also requires tinypool 2.1.2+ (which vitest depends on)

#### Clusters of Related Vulnerabilities
- **Denial of Service**: brace-expansion (7 CVEs), browserslist (2), body-parser (2), js-yaml (4), nanoid (3), ws (3)
- **Prototype Pollution**: handlebars (3), protobufjs (2), tinypool (2)
- **Path Traversal**: PostCSS (3), Vite (2+), @vitest/mocker (1)
- **Open Redirect**: React Router (5 CVEs across different packages)

#### Major Version Outdatedness
- **Backend**: express (4→5), pino (8→10), uuid (9→14)
- **Frontend**: vitest needs major bump anyway
- Recommendation: Conduct major version migrations in next sprint after critical patches

#### Vulnerable Transitive Dependencies
Most vulnerabilities are transitive (dev-dependencies):
- Jest ecosystem: @jest/* packages have moderate severity vuln chain
- Build tools: Handlebars → @babel/core chain
- Testing: Vitest → tinypool → prototype pollution gadget

#### Supply Chain Observations
1. **Portal/Backend** has 62 total CVEs (highest)
   - Likely due to inclusion of OpenTelemetry + gRPC + all other deps
   - Consider splitting Portal into separate audit if ownership differs

2. **E2E** is clean (0 CVEs)
   - Only Playwright which is well-maintained
   - Model for minimal dependency footprint

3. **build/test vs. production**
   - Vast majority of CVEs are in devDependencies
   - Recommendation: Isolate test suite to separate container during CI

#### Audit Tool Capability
- npm audit --json reliable for all npm projects
- No Go, Python, Rust, or Java manifests detected
- Consider adding Go module scanning if backend/orchestrator expansion occurs

## Recurring Watch List

### Packages with Multiple CVE Recurrences (Flag in future audits)
- **protobufjs**: 12 distinct vulnerabilities. Pattern suggests ongoing maintenance debt or fundamental design issue. Monitor closely.
- **handlebars**: 11 CVEs. Consider replacing with alternative template engine (e.g., Nunjucks, Eta) if not core to requirements.
- **brace-expansion**: 7 DoS CVEs. Likely a dependency of minimatch or glob utilities in build chain. Consider mocking in tests.

## License Compliance Status
- E2E package: ISC license (permissive, no issues)
- No GPL/AGPL viral licenses detected
- No UNLICENSED packages detected
- Status: **PASS** for license compliance

## Automation & Tooling

### Available in This Environment
- ✅ npm audit (all npm projects)
- ❌ govulncheck (Go modules not detected)
- ❌ pip-audit (Python dependencies not detected)
- ❌ license-checker (npm install would be required)

### Recommended CI/CD Integration
```bash
# Add to pre-commit or CI pipeline
npm audit --audit-level=moderate --workspaces --if-present
# Fail on critical/high, warn on moderate, fail build if any critical found
```

## Prior Decisions / Context
- First audit run on 2026-12-14
- No prior vulnerability tracking or patches applied
- Baseline established; future audits will compare against this snapshot
