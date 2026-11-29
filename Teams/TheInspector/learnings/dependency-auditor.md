# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Audit Run: 2026-11-29

### Critical Findings Watch List
- **vitest + tinypool:** Prototype pollution → RCE in test runner (GHSA-5xrq-8626-4rwp)
- **proxy-addr:** IP spoofing bypass affecting all 3 packages via express
- **protobufjs:** 12+ CVEs in gRPC dependency chain (orchestrator specific)
- **handlebars:** 11 CVEs in test/build chain via babel/jest

### Recurring Vulnerability Patterns
1. **Build tool cascade:** handlebars, brace-expansion, browserslist issues concentrated in build chain
2. **Express transitive deps:** body-parser, proxy-addr, qs consistently vulnerable
3. **Vite ecosystem:** High velocity of changes, multiple high-severity issues (vite, ws, nanoid, postcss, source-map-js)

### Key Decisions Made
- **uuid:** Recommend major version upgrade (9→14) due to 5-version gap + buffer bounds CVE
- **express:** Pin to 4.22.3+ for proxy-addr + body-parser fixes; defer express@5 migration
- **pino:** Note major version upgrades (8→10) available but require testing
- **License check:** No GPL/AGPL in direct dependencies; MIT dominant

### Audit Environment
- **Tool:** npm audit --json (available in all 3 packages)
- **npm outdated:** Works via node -e access to package-lock.json
- **License checker:** Not pre-installed; recommend adding to CI

### Packages by Risk Tier
**Tier 1 (Most problematic)**
- Frontend (231 deps, 17 CVEs including 2 critical + 1P1)
- Backend (412 deps, 11 CVEs including 2 critical)

**Tier 2 (Moderate)**
- Orchestrator (156 deps, 9 CVEs including 2 critical but isolated)

### Next Audit Recommendations
1. Run `npm audit` monthly
2. Enable Dependabot on GitHub
3. Add `npm audit` to pre-push/CI-CD gates
4. Create GitHub security policy for 48-72hr response SLA on P1 findings
5. Consider npm npm@latest lock file strategy (dedupe shared deps)

## Findings Summary (2026-11-29)

**Total Actionable:** 26 findings
- **P1 (Critical):** 5 findings (vitest, tinypool, protobufjs, proxy-addr, handlebars)
- **P2 (High):** 10 findings (body-parser, brace-expansion, browserslist, form-data, js-yaml, vite, nanoid, postcss, source-map-js, ws)
- **P3 (Moderate/Outdated):** 10 findings (@vitest/mocker, @remix-run/router, uuid, esbuild, @protobufjs/utf8, vite-node, qs, baseline-browser-mapping, react-router, dockerode)
- **P4 (Low/Informational):** 1 finding (@babel/core, supply chain surface)

**Escalations to TheGuardians:** 6 findings (all P1 + form-data CRLF)
