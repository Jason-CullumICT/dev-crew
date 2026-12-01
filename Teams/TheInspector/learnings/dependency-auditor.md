# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## 2026-12-01 Audit Results

### Critical RCE Vulnerabilities Found
- **handlebars** (Backend): 11+ JavaScript injection CVEs, all enabling RCE via AST tampering
  - Watch list: This dependency appears in many build tools; prioritize updates
  - Action: Requires immediate escalation to TheGuardians
- **cross-spawn** (Backend): Windows command injection (7.0.0 to 7.0.x)
  - Narrow impact (Windows only, build/runtime), but critical
- **proxy-addr** (Backend): IPv4-mapped IPv6 spoofing — impacts IP-based access control
- **tinypool** (Frontend): RCE via prototype pollution in vitest worker pool

### High-Priority DoS Issues
- **brace-expansion**: 7+ overlapping DoS CVEs, all with high exploitability
  - Affects build processes across Backend and Frontend
  - Fix: Update to >=1.1.21
- **js-yaml**: 4 Quadratic-complexity DoS CVEs via YAML parsing
  - Fix: Update to >=3.15.2
- **browserslist**: Unbounded memory + crash via stats file
  - Fix: Update to >4.28.6

### Outdated Major Versions (Technical Debt)
| Package | Majors Behind | Last Update Required |
|---------|---|---|
| uuid (Backend) | 5 majors | Critical - buffer bounds issue |
| pino (Backend) | 2 majors | 1 quarter |
| express (Backend) | 1 major | 2 quarters |
| react-router-dom (Frontend) | 1 major | 2 quarters |

### Project Statistics
- **Total npm projects audited:** 11 (dev-crew core + demos + portal)
- **Total CVEs found:** 189
- **Main source (Backend + Frontend):** 29 vulnerabilities
- **Highest risk project:** portal/Backend with 62 CVEs (but lower priority)

### No GPL/AGPL Detected
✅ Licensing is clean for Source/Backend and Source/Frontend
⚠️ Portal and demo projects not yet audited for license compliance

### Recommended Audit Frequency
- **Source/* directories:** Weekly (security-critical)
- **platform/orchestrator:** Biweekly (infrastructure)
- **portal/:** Monthly (debug tool, lower priority)
- **demo projects:** Quarterly (examples, lowest priority)

### Available Tools
- npm audit: ✅ Available
- govulncheck: ❌ Not installed (no Go projects detected)
- pip-audit: ❌ Not checked (no Python projects detected)

### Next Steps for Team
1. **Immediate:** Escalate DEP-001, 002, 003, 004 to TheGuardians
2. **This week:** Backend team runs `npm audit fix` in Source/Backend
3. **This week:** Frontend team runs `npm audit fix` in Source/Frontend
4. **Next sprint:** Plan major version upgrades (express 5, react 19)
5. **Ongoing:** Add dependency scanning to CI/CD pipeline
