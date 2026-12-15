# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## 2026-12-15 Audit Findings

### Critical Security Issues (Watch List)

1. **proxy-addr (npm)** — IP spoofing via IPv4-mapped IPv6 addresses (CVSS 9.1)
   - Affects: Backend (transitive via express < 4.22.3)
   - Fix: `npm update express@4.22.3`
   - Status: Requires immediate patching

2. **Handlebars (npm)** — JavaScript injection via AST type confusion (CVSS 9.8)
   - Affects: Backend (transitive via jest dependencies)
   - Versions: ≤4.7.9 vulnerable
   - Fix: Upgrade to ≥4.7.10
   - Status: Multiple CVEs, all versions up to 4.7.9 affected

3. **Vitest (npm)** — Arbitrary file read/execution when UI server listening (CVSS 9.8)
   - Affects: Frontend (direct dependency)
   - Current: 2.0.5 vulnerable
   - Fix: `npm update vitest@5.1.2` (major version bump required)
   - Status: **DIRECT DEPENDENCY** — high risk if UI server exposed

4. **cross-spawn (npm)** — Windows command injection (CVSS varies)
   - Affects: Backend (transitive via jest)
   - Versions: 7.0.0–7.1.0
   - Fix: Upgrade to ≥7.1.1
   - Status: CI/CD risk on Windows agents

5. **ws WebSocket (npm)** — Memory exhaustion DoS (CVSS 7.5)
   - Affects: Frontend (transitive via vite/vitest)
   - Versions: 8.0.0–8.22.2
   - Fix: Upgrade to ≥8.23.0
   - Status: Dev server risk (HMR)

### Outdated Packages (>1 Major Version Behind)

**Backend:**
- pino: 8.17.0 → 10.4.0 (2+ major versions) — Plan migration, breaking API changes
- express: 4.18.2 → 5.3.0 (1 major) — Available: 4.22.3 patch version
- uuid: 9.0.0 → 14.0.3 (5 major) — Safe to update

**Frontend:**
- react: 18.3.1 → 19.3.1 (1 major) — Plan migration, JSX transform changes
- react-router-dom: 6.26.0 → 7.18.7 (1 major) — Available: 6.30.6 patch version (CVE fix)

### Dependency Tree Characteristics

- **Backend:** 411 total deps (102 prod, 310 dev) — Deep chain via jest → babel
- **Frontend:** 230 total deps (9 prod, 222 dev) — Deep chain via vitest → vite → esbuild
- **Supply chain risk:** High (>200 deps per project, monthly CVE scans recommended)

### Audit Process Notes

- npm audit runs: Both backend and frontend produce full JSON output
- npm outdated: Identified 5 packages >1 major version behind
- License checker: Not installed; manual inspection shows MIT/ISC licenses (safe)
- Node package managers: Only npm detected (no Go, Python, Rust, Java projects)

### Recommended Monitoring

1. Set up `npm audit` in CI/CD pipeline (fail on critical CVEs)
2. Monthly manual audit runs (this process)
3. Quarterly review of major version upgrades
4. Document license compliance annually

### Known Limitations

- Cannot scan monorepo at root level; must scan `Source/Backend/` and `Source/Frontend/` independently
- Some transitive dependencies appear in multiple project hierarchies (e.g., Handlebars, browserslist)
- License verification requires running `npx license-checker` on each project

### Next Audit

Schedule for 2027-01-15 (monthly cadence) to verify:
- All P1 CVE fixes merged to main
- No new P1/P2 CVEs introduced
- Outdated package migration progress (pino, React 19)
- License compliance status
