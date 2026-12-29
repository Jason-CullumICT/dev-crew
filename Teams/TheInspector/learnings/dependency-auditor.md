# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Audit Run: 2026-12-29

### Critical Findings
- **18 Critical CVEs** found across 6 projects (127 total)
- Project has **no authentication layer** — relies on client IP for access control
  - proxy-addr IPv6 spoofing (DEP-006) is therefore **authentication bypass** in this context
  - Escalated to TheGuardians as P1 security issue
- Frontend (vite, vitest) and orchestrator (protobufjs) have direct code execution vulnerabilities

### Key Packages to Watch
1. **vite** - Multiple known exploits in <5.5.0
2. **vitest** - Prototype pollution in <2.1.2
3. **protobufjs** - 14+ CVEs in <=7.6.5 (via @grpc/grpc-js)
4. **handlebars** - 11 JavaScript injection CVEs in <=4.7.9
5. **proxy-addr** - IP spoofing in <2.0.8 (affects both Backend and Orchestrator)
6. **cross-spawn** - Windows command injection in 7.0.0-7.1.0
7. **body-parser** - DoS via trailing bytes in <1.20.9
8. **js-yaml** - Quadratic DoS in merge key handling

### Environment Notes
- Project uses npm (Node.js)
- Multiple workspaces: Source/Backend, Source/Frontend, Source/E2E, platform/orchestrator, portal/*, abac-* demos
- Source/E2E has 0 CVEs (clean)
- Portal projects have significantly worse vulnerability profiles (63 and 22 CVEs respectively)
- npm audit available and working in all directories

### Audit Tool Availability
- `npm audit --json` ✅ Available and functional
- `npm outdated --json` ✅ Available and functional
- `npx license-checker` - Not tested yet (needed for full license compliance)
- `npm ls | grep postinstall` - Can check for supply chain risks

### Findings Pattern
- Many vulnerabilities are **transitive** (not direct dependencies)
- Backend has more vulnerabilities than Frontend (13 vs 20 total, but 20 includes dev-only)
- Orchestrator has smallest surface but includes critical protobufjs vulnerability
- Outdated major versions: React (18→19), React Router (6→7), Pino (8→10)

### Remediation Strategy
1. Focus on **direct dependencies** first (vite, vitest, jsdom, react-router-dom, uuid)
2. Then update transitive via parent packages (Express, @grpc/grpc-js)
3. Test after each major update to ensure no breaking changes
4. React/Router upgrades should be deferred to next quarter (require refactoring)

### Cross-Team Coordination
- **TheGuardians:** Escalate proxy-addr (auth bypass) + vite/vitest/protobufjs (RCE)
- **red-teamer:** Ask to test handlebars, cross-spawn, path-to-regexp for real exploitability in codebase
- **TheFixer:** Will likely need to patch versions after audit completion

### Next Run Recommendations
1. Run full `license-checker` scan (GPL/AGPL check)
2. Audit portal/* projects separately (different threat model?)
3. Post-remediation: Verify no new vulnerabilities introduced by updates
4. Consider: Lock dependencies more strictly vs. auto-update strategy
