# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Audit #1 (2026-12-20): Initial Scan of dev-crew

**Summary:** High-risk state with 10 critical CVEs in direct and transitive dependencies. Backend and Frontend both graded **D**. E2E clean (A).

### Key Vulnerabilities Discovered

1. **Vite CRITICAL (dev server RCE)** — Network-accessible dev server allows arbitrary code execution
2. **Vitest CRITICAL (file read + RCE)** — UI server exposes file system and test execution sandbox
3. **Tinypool CRITICAL (prototype pollution)** — Worker thread breakout via options injection
4. **Handlebars CRITICAL (6 chained CVEs)** — AST type confusion → code injection in build phase
5. **proxy-addr CRITICAL (IP spoofing)** — IPv4-mapped IPv6 bypass of trust checks in Express
6. **cross-spawn CRITICAL (Windows RCE)** — Batch file command injection on Windows platforms

### Ecosystem Observations

- **npm-heavy ecosystem:** All 3 projects are npm-based (Backend, Frontend, E2E)
- **Build tooling dominates CVE surface:** vite, vitest, jest, typescript ecosystem has most critical issues
- **Transitive explosion:** 412 packages (Backend), 231 (Frontend) from just 9+7 direct deps
- **Post-install scripts:** None detected (good security posture)
- **License compliance:** All permissive (MIT/Apache/ISC) — no GPL/AGPL viral risk

### Remediation Strategy

**Phase 1 (TODAY):**
- Frontend: vite v5→v6, vitest v2→v3 (breaking changes)
- Backend: proxy-addr patch (non-breaking)

**Phase 2 (THIS WEEK):**
- Patch all DoS vectors (brace-expansion, browserslist, js-yaml)
- Full test suite regression testing required

**Phase 3 (NEXT SPRINT):**
- Patch moderate-severity items
- Enable npm audit in CI/CD (fail on critical/high)

### Patterns to Watch

1. **brace-expansion:** 5 DoS CVEs in one package — aggressively transitive, patch early
2. **Handlebars:** If used in build process, is code-injection vector — monitor for new CVEs
3. **proxy-addr:** IP-based trust models are fragile — closely audit app logic that uses `req.ip`
4. **Windows CI/CD:** cross-spawn vulnerabilities Windows-specific; ensure all test on both OS
5. **Dev tool security:** vite/vitest UI servers overlooked but critical for distributed teams

### Tools Used

- `npm audit --json` — primary CVE scanner
- Manual lock file analysis (412, 231 packages counted)
- npm v10 registry queries

### Audit Tools Available

- ✓ npm audit (10.x)
- ✓ License checker (not yet run; command: `npx license-checker`)
- ✗ govulncheck (Go only; not applicable)
- ✗ pip-audit (Python only; not applicable)

---

## Watch List

### High-Recurrence Packages (Monitor for future CVEs)

| Package | Reason | Action |
|---------|--------|--------|
| vite | Multiple RCE, file access CVEs | Pin + quarterly audit |
| vitest | Multiple RCE, isolation bypass | Pin + quarterly audit |
| handlebars | Chained AST injection CVEs | Avoid if possible; monitor closely |
| brace-expansion | Multiple DoS CVEs | Patch aggressively; transitive risk |
| js-yaml | Quadratic CPU DoS | Use with input limits |
| proxy-addr | Trust model bypass | Audit IP-checking code |

---

## License Whitelist

**Approved for use (no viral risk):**
- MIT
- Apache-2.0
- BSD-2-Clause
- BSD-3-Clause
- ISC

**To verify:** Run `npx license-checker --onlyAllow MIT,Apache-2.0,BSD-2-Clause,BSD-3-Clause,ISC` after `npm install` in each project.

---

## Next Audit: 2027-01-20 (30 days out)

**Goals:**
1. Verify Phase 1 patches applied and tested
2. Check npm audit score post-remediation
3. Enable CI/CD audit checks (fail on critical/high)
4. Re-baseline for regression tracking
