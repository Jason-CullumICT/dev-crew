# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Audit Run: 2026-12-18

### Critical Vulnerabilities Found (P1)
- **cross-spawn** (command injection) — transitive via Jest/TypeScript builds
- **handlebars** (code injection via AST) — transitive via build tools
- **proxy-addr** (IPv6 trust bypass) — direct dependency in Express middleware chain
- **protobufjs** (prototype pollution gadget) — transitive via OpenTelemetry

### High-Risk Packages (P2)
- **@grpc/grpc-js** — crash via malformed requests (OpenTelemetry dependency)
- **body-parser** — unbounded size DoS
- **form-data**, **nanoid**, **postcss** — various DoS/injection vectors

### Severely Outdated Packages
- **OpenTelemetry suite** (Portal/Backend) — 45–256 versions behind
- **React-Router** (Frontend) — 3+ major versions behind
- **UUID** (Source/Backend) — 5 major versions behind
- **Express** (multiple) — 1–2 major versions behind

### Supply Chain Insights
- **High dependency bloat:** Portal/Backend has 578 transitive deps (>500 = risk threshold)
- **No post-install hooks detected** ✓ — Good signal (no build-time injection risk)
- **Duplicate major versions risk:** Watch for Express v4 vs v5 coexistence during upgrades

### Remediation Priority
1. **This week (Critical):** cross-spawn, handlebars, proxy-addr, protobufjs updates
2. **Next 2 weeks (High):** @grpc/grpc-js, body-parser, form-data, brace-expansion, browserslist
3. **Next quarter (Planned):** React→19, React-Router→7, OpenTelemetry→latest, Express→5

### Tools & Automation
- **npm audit** — Works well; available in all directories
- **Consider:** Dependabot for automated minor/patch PRs
- **Consider:** Pre-commit hook to block `npm install` if audit finds critical CVEs

### Module Risk Ranking (by CVE count)
1. **portal/Backend** — 63 CVEs (6 critical) — Highest risk
2. **Source/Backend** — 32 CVEs (3 critical)
3. **Source/Frontend** — 18 CVEs (3 critical)
4. **portal/Frontend** — 20 CVEs (4 critical)
5. **platform/orchestrator** — 9 CVEs (2 critical)
6. **Source/E2E** — 0 CVEs ✓ — Greenfield (only Playwright)

### Next Audit Checklist
- [ ] Verify Phase 1 fixes applied and tested
- [ ] Re-scan all modules post-update
- [ ] Check for regression in dependency tree size
- [ ] Review OpenTelemetry upgrade impact on tracing
