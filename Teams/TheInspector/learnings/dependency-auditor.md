# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Audit Run: 2026-12-27

### CVE Summary
- **Total vulnerabilities**: 42 across 3 Node.js projects (Backend, Frontend, Orchestrator)
- **Critical**: 8 | **High**: 17 | **Moderate**: 15 | **Low**: 2
- **Largest project**: Backend (312 packages, 13 CVEs)
- **Most vulnerable**: Frontend (20 CVEs including 3 critical)
- **Cleanest**: E2E test suite (0 CVEs)

### Critical Packages (Immediate Action Required)
1. **protobufjs@7.5.4** — Code injection via generated protobuf defaults (Orchestrator)
2. **vite@5.x** / **vitest@3.x** — Path traversal in optimized deps + code injection (Frontend)
3. **cross-spawn** — Windows command injection via batch file spawning (Backend)
4. **handlebars** — JavaScript injection via AST type confusion (Backend)
5. **proxy-addr** — IPv4-mapped IPv6 trust subnet spoofing (Backend & Orchestrator)
6. **tinypool** — Prototype pollution in worker options (Frontend, dev-only)

### Outdated Major Versions Requiring Upgrade Planning
- **Backend**: express 4→5, pino 8→10, uuid 9→14
- **Frontend**: react 18→19, react-router-dom 6→7  
- **Orchestrator**: express 4→5, dockerode 4→5, multer 1→2

### License Compliance
- **Dominant licenses**: MIT, ISC, BSD-3-Clause (all permissive)
- **No GPL/AGPL detected** — no viral license risk
- **No UNLICENSED packages** in sampled deps
- **Status**: ✅ No compliance issues identified

### Supply Chain Risks Observed
1. **Post-install scripts detected** in Frontend build:
   - esbuild@0.21.5 (postinstall hook)
   - Requires explicit allowScripts approval
2. **Orchestrator post-install scripts**:
   - cpu-features, protobufjs, ssh2 — all require node-gyp rebuild
   - Elevated risk surface for binary injection attacks
3. **High transitive depth**: Frontend has 135 packages for a React SPA (expected but wide)

### Tools Available in This Environment
- ✅ **npm audit** — Full JSON output parser working
- ✅ **npm outdated** — Successfully detecting major version gaps
- ❌ **license-checker** — Not installed (manual sampling used)
- ✅ **npm ci** — Clean installs work for all projects
- ✅ **grep/find** — Manual license field inspection viable

### Recommendations for Next Audit
1. **Immediate**: Run `npm audit fix` on all projects to patch transitive deps (Backend & Frontend)
2. **High Priority**: Plan major version upgrades (express, react ecosystem)
3. **Medium Priority**: Review post-install scripts in Orchestrator — consider vendoring binaries
4. **Automation**: Add pre-commit hook to flag new critical CVEs via `npm audit --audit-level=moderate`
5. **Policy**: Set policy to block releases if >3 critical CVEs in direct dependencies

## Prior Learnings
_(none yet — first audit run complete)_
