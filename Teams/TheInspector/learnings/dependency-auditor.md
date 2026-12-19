# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Baseline Audit (2026-12-19)

**Key Findings:**
- **Total CVEs Found:** 32 across all packages
- **Critical (P1):** 7 CVEs requiring immediate patching
  - Vite network-exposed dev server RCE
  - Vitest arbitrary file read via UI
  - Tinypool prototype pollution RCE
  - Protobufjs arbitrary code execution (3 vectors)
  - Proxy-addr IP spoofing in orchestrator
- **High-Severity (P2):** 13 CVEs
- **Environment:** Node.js / npm, 538 total transitive dependencies

**Critical Packages:**
- `vite@<=6.4.5` — Do not expose dev server to untrusted networks
- `vitest@<=4.1.10` — Disable `--ui` flag in CI/team environments
- `protobufjs@<=7.6.5` — Only use in trusted gRPC scenarios (orchestrator risk)
- `react-router-dom@6.26.0` — Multiple open redirect + ReDoS vectors
- `proxy-addr@<2.0.8` — Can be bypassed with IPv6-mapped addresses

**Audit Tool Availability:**
- ✅ `npm audit` — Installed, produces JSON output
- ✅ `npm outdated` — Installed, tracks major version lag
- ⚠️ `npm license-checker` — Not installed; manual check deferred

**Outdated Majors (Watch List):**
- `vite@5.4.0` → `8.4.4` (3 majors behind, multiple RCE)
- `vitest@2.0.5` → `5.1.2` (3 majors behind, critical CVEs)
- `uuid@9.0.0` → `14.0.3` (5 majors behind, multiple CVEs)
- `pino@8.17.0` → `10.4.0` (2 majors behind, missing patches)
- `react-router-dom@6.26.0` → `7.18.8` (1 major, ReDoS patch)

**Packages Requiring Quarterly Review:**
- protobufjs (multiple prototype pollution/RCE vectors, grpc-js upstream)
- vite (frequently updated, many build tools depend on it)
- react-router (multiple redirect/ReDoS CVEs, React ecosystem)
- browserslist (unbounded memory growth, integrated into build tools)
- postcss (path traversal, file read vulnerabilities)

**Supply Chain Risk Assessment:**
- Backend: Moderate (230 deps, mostly prod dependencies)
- Frontend: Moderate-High (230 deps, dev tooling with network exposure)
- Orchestrator: HIGH (155 deps, runs privileged Docker operations, gRPC exposed)

## Recommendations

1. **Implement CI/CD npm audit policy:**
   - Reject builds with critical/high CVEs
   - Run monthly baseline audit
   - Add `npm audit` to pre-merge checks

2. **Network isolation:**
   - Vite dev server: localhost only (127.0.0.1)
   - Vitest UI: disabled in CI/team environments
   - Orchestrator: firewall rules for gRPC port

3. **Upgrade scheduling:**
   - P1: Within 24 hours
   - P2: Within 1 week
   - P3: Within 1 month (prioritize major version gaps)

4. **Post-upgrade testing:**
   - Full test suite
   - Manual smoke tests (navigation, Docker operations)
   - Security scan (port sweep, auth tests)

## Learnings

_(none yet — add discoveries here after your first run)_
