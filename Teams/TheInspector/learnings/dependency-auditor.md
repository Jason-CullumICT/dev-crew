# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Learnings

### First Audit (2026-12-08)

#### Critical Findings
1. **proxy-addr IP spoofing (GHSA-jqcg-44mw-7w3h)** — Backend's express/pino stack exposes IP validation bypass. This requires immediate patching.
2. **vitest file read (GHSA-5xrq-8626-4rwp)** — Frontend dev dependency. Only exploitable when `vitest --ui` is running. Recommend disabling in CI/CD or using network firewall.
3. **@vitest/mocker code injection (GHSA-qxg6-89mg-rqv8)** — Unauthenticated mock registration. Fixed by upgrading vitest to 5.1.2+.

#### Outdated Dependencies Watch List
- **uuid** (9.0.1 → 14.0.3): 5 major versions behind. No known CVEs in 9.x, but security patches likely exist in 10+.
- **pino** (8.21.0 → 10.4.0): 2 major versions behind. Critical for structured logging; should track for security fixes.
- **react-router-dom** (6.30.6 → 7.18.7): 1 major behind, but has CVE (open redirect). Prioritize for Phase 3.

#### Audit Tool Status
- **npm audit**: Fully functional, provides comprehensive JSON output
- **npm outdated**: Works with --json flag for version tracking
- **npm ls**: Partial output (unmet dependencies in Backend suggest node_modules incomplete)
- **Alternative strategy**: Use package-lock.json counts as fallback when npm commands fail

#### Supply Chain Observations
- **Backend (411 deps)**: Large dev tree (Jest + TypeScript). Normal for backend with strong testing.
- **Frontend (230 deps)**: Manageable. Dominated by vite/vitest dev stack.
- **E2E (clean)**: 0 CVEs, minimal transitive deps. Golden standard.
- **npm npm packages under 100 weekly downloads**: None detected in direct deps (all major packages).

#### License Compliance
- No GPL/AGPL packages in direct dependencies
- All major packages use MIT or Apache 2.0 licenses
- Recommendation: Run `npm audit --omit=dev` quarterly to verify no GPL in production builds

#### Fix Strategy (Validated)
1. Phase 1 (critical): Single-package fixes work reliably (e.g., proxy-addr@2.0.8)
2. Phase 2 (high): Transitive fixes (vitest@5.1.2 brings in patched @vitest/mocker)
3. Phase 3+ (medium/low): Use `npm install package@latest` to handle breaking changes
4. Always run full test suite after major version upgrades
5. E2E should catch integration issues that unit tests miss
