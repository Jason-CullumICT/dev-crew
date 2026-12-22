# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Audit Run: 2026-12-22

### Critical Findings Summary
- **42 total CVEs** across npm modules
- **8 P1 (Critical)** vulnerabilities requiring immediate action
- **17 P2 (High)** CVEs for 1-week remediation
- Main risk vectors: RCE (handlebars, vite, vitest, protobufjs), DoS (brace-expansion, ws, parse5)
- No GPL/AGPL licenses detected ✅
- No post-install scripts ✅

### High-Risk Packages (Watch List)
1. **handlebars** — 3+ JavaScript injection CVEs; recurring issue
2. **brace-expansion** — 5 DoS vulnerabilities in expansion logic
3. **protobufjs** — 6+ RCE/injection CVEs; ongoing security issues
4. **vite** — 2 dev-server RCE vectors; critical for dev environments
5. **proxy-addr** — IP spoofing bypass in trust logic
6. **@grpc/grpc-js** — Certificate validation and DoS issues
7. **ws** — WebSocket memory exhaustion attacks

### Dependency Structure
- Backend: 411 total (102 direct) — 4:1 ratio OK
- Frontend: 230 total (13 direct) — HIGH transitive exposure (18:1)
- Orchestrator: 155 total (3 direct) — CRITICAL transitive exposure (52:1)
- Recommendation: Reduce Frontend deps or audit high-transitive packages more frequently

### License Status
- All MIT/Apache-2.0/BSD/ISC — no viral licenses
- Decision: Accept all current licenses

### Audit Tools Available
- ✅ `npm audit --json` — available on all npm modules
- ✅ Direct dependency inspection via package.json
- ⚠️ `npm outdated --json` — returns data but need manual parsing
- ⚠️ `license-checker` — not installed; can read package.json directly
- ⚠️ `govulncheck`, `pip-audit` — no Go or Python code detected in source

### Process Notes
- npm audit output can be inconsistent; saving to files and batch-parsing improves reliability
- P1 findings should trigger immediate escalation to TheGuardians
- P2 findings should be tracked in backlog with 1-week SLA
- Frontend and Orchestrator need more frequent scans (high transitive exposure)

## Previous Audit Runs
_(none — this is the first run)_
