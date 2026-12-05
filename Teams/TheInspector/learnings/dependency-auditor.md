# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Audit Run: 2026-12-05

### Critical Findings Requiring Immediate Attention

1. **proxy-addr IP Spoofing (P1)**
   - Affects: Backend (express dependency)
   - Issue: IPv4-mapped IPv6 addresses can spoof trusted proxy IPs
   - Impact: Any IP-based access control is bypassed
   - Fix: Update express >= 4.23.0, proxy-addr >= 2.0.8
   - Status: Requires coordination with security team

2. **Vitest UI Arbitrary File Read/Execution (P1)**
   - Affects: Frontend (direct dependency vitest@2.0.5)
   - Issue: Vitest UI server allows arbitrary file read and RCE when listening
   - Impact: Dev environment RCE if UI port exposed to network
   - Fix: Update vitest to >= 3.2.6 or 5.1.2 (major bump required)
   - Status: Requires major version upgrade and testing

3. **Tinypool Prototype Pollution RCE (P1)**
   - Affects: Frontend (indirect via vitest)
   - Issue: Worker pool options can be exploited for RCE via prototype pollution
   - Fix: Same as vitest fix (tinypool updated with vitest >= 5.1.2)

### High-Risk Packages Requiring Updates

**Backend:**
- jest (29.7.0) + ecosystem: Multiple CVEs, transitive dependency
- body-parser: DoS vulnerability in POST handling
- brace-expansion: 5 separate DoS CVEs
- handlebars: JavaScript injection vulnerabilities
- form-data: CRLF injection

**Frontend:**
- react-router-dom: Open redirect vulnerability (may already be patched in 6.30.6+)
- postcss: XSS via unescaped </style> in output
- browserslist: Unbounded memory growth (OOM)
- nanoid: Infinite loop DoS

### Key Metrics

- **Backend:** 31 CVEs (3 critical, 5 high, 22 moderate, 1 low)
- **Frontend:** 17 CVEs (2 critical, 8 high, 6 moderate, 1 low)
- **E2E:** 0 CVEs ✅
- **Total dependencies:** 645 (Backend: 411, Frontend: 230, E2E: 4)

### Lessons Learned

1. **Jest is a liability:** 29.7.0 has widespread CVE burden. Consider migration timeline.
2. **Dev dependencies are security-critical:** Vitest and other dev tools can compromise CI/CD pipelines.
3. **Large dependency trees increase risk:** 645 total dependencies = 645 supply chain vectors.
4. **Transitive vulnerabilities dominate:** Most CVEs are not in direct dependencies.
5. **Major version bumps required:** Express, vitest, jest all need major upgrades.

### Audit Tools Available

- ✅ npm audit --json (fully functional)
- ✅ npm outdated --json (fully functional)
- ✅ npm list (for counting dependencies)
- ⚠️ npm-check-licenses (not tested; requires installation)
- ⚠️ govulncheck (not available; Go tools not in this codebase)

### Next Audit Recommendations

1. Add this finding to the team's "watch list"
2. Prioritize proxy-addr and vitest fixes before next release
3. Schedule major dependency upgrade sprint
4. Consider adding npm audit to CI/CD pipeline with fail-on-critical
5. Evaluate dependency reduction: Can we eliminate jest, reduce vite plugins?

## Findings Archive

| Run Date | Grade | Critical | High | Medium | Actions |
|----------|-------|----------|------|--------|---------|
| 2026-12-05 | F | 5 | 13 | 28 | P1: proxy-addr, vitest, tinypool |
