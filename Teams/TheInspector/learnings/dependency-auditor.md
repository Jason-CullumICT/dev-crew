# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Audit Results (2026-11-30)

**Total CVEs Found:** 117 across 6 npm projects  
**Critical Issues:** 13 | **High:** 34 | **Moderate:** 67 | **Low:** 3

### Critical Watch List

These packages have recurrent/severe CVEs and should be prioritized for patching:

1. **protobufjs** — 12+ CVEs including code injection, prototype pollution, unbounded recursion
   - Affects: `portal/Backend`, `platform/orchestrator`
   - Fix: Update to latest version; consider alternatives if extensive use in gRPC

2. **tinypool** — Prototype pollution → RCE in worker options
   - Affects: `Source/Frontend` (via vitest), `portal/Frontend` (via vitest), `portal/Backend`
   - Fix: Update vitest to >=5.1.2 to get tinypool patched

3. **handlebars** — JavaScript injection via AST type confusion (CVSS 9.8)
   - Affects: `Source/Backend`
   - Fix: Update to >=4.7.9 immediately

4. **proxy-addr** — IP spoofing via IPv4-mapped IPv6 trust subnet
   - Affects: `portal/Backend`, `platform/orchestrator` (transitive via express)
   - Fix: Update to >=2.1.1

### Project Risk Tiers

- **Tier 1 (Highest):** portal/Backend (61 vulns, 4 critical) — requires urgent remediation
- **Tier 2 (High):** Source/Frontend (17 vulns, 2 critical), portal/Frontend (18 vulns, 2 critical)
- **Tier 2 (High):** Source/Backend (10 vulns, 1 critical)
- **Tier 3 (Moderate):** platform/orchestrator (9 vulns, 2 critical — but orchestrator-only)
- **Tier 4 (Clean):** Source/E2E (0 vulns — excellent!)

### Audit Tools Available

- ✓ npm audit (all projects have package-lock.json)
- ✓ npm outdated (checked manually)
- ✗ license-checker not installed; used manual package.json inspection instead
- ✗ govulncheck, pip-audit: no Go or Python projects detected

### License Compliance Decision

All projects use standard FOSS licenses (MIT, Apache-2.0, ISC, BSD).  
**Decision:** No GPL/AGPL concerns; proceed with current dependencies.

### Dependency Tree Characteristics

- **Backend:** Minimal (13 direct, ~30 transitive) — well-scoped
- **Frontend:** Moderate (20+ direct, 150+ transitive) — large build toolchain, typical for React+Vite
- **Portal/Backend:** High volatility (61 vulns) suggests potential for consolidation or legacy cleanup

### Automation Recommendations

1. Add `npm audit` to CI/CD gating (fail on critical/high)
2. Set up Dependabot or npm advisory checks for auto-PRs
3. Establish SLA: patch critical CVEs within 7 days
4. Add "dependency health" dashboard metric (% vulns, avg age of deps)

### Next Audit Focus

- **Priority 1:** Verify all 4 P1 patches apply cleanly and tests pass
- **Priority 2:** Investigate backend/frontend build toolchain consolidation
- **Priority 3:** Profile portal/Backend to understand why 61 vulns (may be inherited from deprecated lib)
- **Priority 4:** Set up automated alerts for new CVEs in watched packages

---

## Prior Runs

_(none yet)_
