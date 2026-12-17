# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Audit Run: 2026-12-17

### Key Findings

#### Recurring Critical Packages (Watch List)
1. **cross-spawn** (v7.0.0-7.1.0)
   - Multiple Windows-specific command injection CVEs
   - Used by: Jest, Vite, build tools
   - Action: Keep Jest/Vite updated to 25.0.0+ / 5.0.0+
   - Status: Monitor npm registry for updates

2. **protobufjs** (<=7.2.5)
   - 15+ CVEs including code injection, RCE, prototype pollution
   - Used by: portal/Backend (direct dependency on gRPC stack)
   - Action: Determine if parsing untrusted protobuf data
   - Status: ESCALATE to TheGuardians if yes

3. **handlebars** (<=4.7.6)
   - 11+ template injection and XSS CVEs
   - Used by: Jest (indirect)
   - Action: Upgrade to 4.7.7+
   - Status: Monitor for new CVEs

4. **tinypool** (<=2.9.2)
   - Prototype pollution → RCE
   - Used by: Vite (worker pool)
   - Action: Upgrade Vite to 5.0.0+
   - Status: CRITICAL if Vite processes untrusted input

#### OpenTelemetry Stack
- Multiple moderate vulnerabilities across instrumentation plugins
- Affects: portal/Backend, platform/orchestrator
- Action: Upgrade @opentelemetry/* to latest when new vulns discovered
- Status: Coordinate with observability team on upgrade cycles

### License Compliance
- **Decision: MIT/Apache 2.0 approved**
  - All direct dependencies use permissive licenses
  - No GPL/AGPL viral risk detected
  - GPL/AGPL packages will be flagged on PR review

### Audit Tools & Environment
- **npm audit** works on all workspaces
- **npm outdated** requires per-package execution (npm v8 limitation)
- Workspace root has 1,801+ transitive dependencies (expected for monorepo)
- No Go, Python, or Rust dependencies detected

### Windows CI Compatibility Risk
- **High:** Cross-spawn CVEs affect Jest/Vite on Windows runners
- **Action:** Test Source/Backend and Source/Frontend on Windows CI
- **Status:** Create issue for CI team to verify Windows agent configs

### Next Steps
1. Run Phase 1 fixes (critical packages) → verify tests pass
2. Weekly npm audit checks on main packages
3. Set up Dependabot or npm-audit-ci job for automated alerts
4. Review protobufjs usage with backend team (security-critical decision)

## Learnings from Previous Audits
_(none — first audit run)_
