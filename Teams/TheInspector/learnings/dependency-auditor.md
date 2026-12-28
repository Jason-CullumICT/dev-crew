# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Audit Run: 2026-12-28

**Overall Status:** 🔴 P1 CRITICAL — 127 total CVEs across 6 npm workspaces
- **Portal/Backend** is highest risk: 63 CVEs (6 critical, 47 moderate)
- **Source/E2E** is cleanest: 0 CVEs (minimal dependencies = low surface)

## Watch List: Packages with Recurring Critical CVEs

1. **protobufjs@7.4.0** — 14 CVEs including critical RPC deserialization issues
   - Used in: portal/Backend (OpenTelemetry dependency)
   - Fix: Update to latest, test RPC serialization

2. **vite@5.4.10** — 10 CVEs, most are build-time RCE
   - Used in: Source/Frontend, portal/Frontend, portal/Backend, platform/orchestrator
   - Affects: Development and CI/CD pipelines
   - Fix: Update all workspaces together (coordinate)

3. **vitest@2.1.6** — 4 CVEs, test execution RCE
   - Depends on: vite (cascading risk)
   - Used in: Source/Frontend, portal/Backend, portal/Frontend
   - Fix: Update with vite

4. **cross-spawn@7.0.4** — 3 CVEs, Windows command injection
   - Affects: Windows builds and CI/CD
   - Used in: Multiple projects as transitive
   - Fix: Update all projects

5. **proxy-addr@2.0.7** — IP spoofing (CVSS 9.1)
   - Affects: Express middleware, affects all projects using Express
   - Fix: Update express to latest (5.x available but check breaking changes)

6. **handlebars@4.7.8** — Code injection via AST tampering
   - Used in: Source/Backend
   - Fix: Update handlebars

## Critical Infrastructure Issues Discovered

### OpenTelemetry Stack Severely Outdated
- Current: 0.40-0.47
- Latest: 0.303.0
- **Impact:** 100+ minor versions behind = missing security patches in monitoring
- **Action:** Coordinate upgrade as a group (peer dependencies are strict)
- **Risk Level:** P2 (affects observability, not core business logic)

### Dependency Tree Size
- **Largest:** portal/Backend (589 packages)
- **Largest:** portal/Frontend (425 packages)
- Both >500 transitive dependencies = large supply chain surface
- **Recommendation:** Audit and reduce bloat where possible

### No Postinstall Script Supply Chain Risks Detected ✅
- Good news: No dangerous npm script hooks in direct dependencies
- Recommendation: Continue monitoring for suspicious scripts in updates

## Tools & Techniques Learned

1. **npm audit --json** is reliable for CVE detection
   - Exit codes: Non-zero when vulnerabilities found (expected)
   - Output: Includes full CVE advisory, CVSS scores, affected ranges

2. **npm outdated --json** for version tracking
   - Shows wanted vs. latest
   - Useful for identifying major version gaps

3. **package-lock.json analysis** for dependency tree size
   - `.packages | length` gives total transitive count
   - Helps identify bloat and supply chain risk

4. **jq filtering** useful for vulnerability analysis
   - `vulnerabilities | to_entries | map(select(.value.severity == "critical"))`
   - Quickly find high-impact issues

## License Compliance Status

✅ **No GPL/AGPL violations detected** (all npm-managed packages appear to be permissive or MIT/Apache)
- Status: No special license review needed for current snapshot
- Recommendation: Continue monitoring as dependencies update

## Prior CVE Findings & Fix Status

_(none yet — first audit run)_

## Recommendations for Next Audit

1. **Follow-up audit in 1 week** after updates to portal/Backend
2. **Track fix success rate** — compare before/after audit counts
3. **Watch for breaking changes** when updating:
   - Express 4→5 (major version)
   - OpenTelemetry stack (100+ version bump)
   - Vite/Vitest coordination (coupled updates)

4. **Establish SLA**: Critical CVEs should be patched within 48 hours

## Notes for Future Auditors

- Portal/Backend is the "highest risk" project — prioritize its updates first
- When updating vite, also update vitest (they're coupled)
- When updating proxy-addr, consider Express major version upgrade (breaking changes possible)
- E2E tests are intentionally minimal — keep them that way for security
