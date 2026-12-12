# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Learnings

### CVE Watch List (High Recurrence)
- **proxy-addr (GHSA-jqcg-44mw-7w3h)**: Impacts Express stacks. Currently 2.0.7 in Backend and Orchestrator → upgrade to 2.0.8
- **vitest UI RCE (GHSA-5xrq-8626-4rwp)**: Critical in dev environments. Only impacts when UI server runs.
- **ws WebSocket DoS (GHSA-96hv-2xvq-fx4p, GHSA-37g9-w4hg-h9qr)**: 3 separate DoS vectors in ws@8.x. Widespread in frontend toolchain.
- **js-yaml quadratic DoS**: 4 related CVEs for merge key processing. Present in test/build configs.

### Critical Infrastructure (platform/)
- **@grpc/grpc-js** crashes on malformed input → orchestrator halts. Prioritize upgrades.
- **OpenTelemetry ecosystem**: Coordinated upgrade needed (0.78.0 → 0.84.1) due to multiple moderate issues
- **OpenTelemetry instrumentation-tedious**: Logs database credentials in spans — needs span sanitization review

### Development-Only Risks (Lower Priority)
- Vitest UI should never be exposed publicly (use firewall rules or disable in exposed envs)
- Jest transitive chain (babel, istanbul) doesn't impact production — test-only
- cross-spawn Windows injection only affects Windows CI runners

### License Compliance Status
- Not yet scanned. Recommend `npm-license-checker` or `license-report` for GPL/AGPL detection
- Backend has 310+ dev dependencies — likely to find GPL/MIT mix

### Abandoned/Deprecated Packages
- Jest ecosystem (28.x) is maintained but showing age — consider migration to Vitest once it stabilizes
- Babel 7.x is stable and not deprecated

### Major Version Upgrades Needed
- **React**: 18 → 19 available (major breaking changes, deferred)
- **Express**: 4 → 5 available (improved async/await, deferred)
- **Pino**: 8 → 10 (2 major versions behind, performance improvements)

### Dependency Size Notes
- Backend: 411 total (102 prod, 310 dev) — high dev footprint for testing
- Frontend: 230 total (9 prod, 222 dev) — build tools are heavy
- Orchestrator: 155 (153 prod, 0 dev) — minimal dev; production-critical
- E2E: 4 total — cleanest, no vulnerabilities

### Next Audit Focus Areas
- Run `npm license-check` on each workspace for GPL/AGPL compliance
- Verify post-install scripts in package.json (supply chain risk)
- Check for packages with <100 weekly downloads (niche/abandoned)
- Confirm deprecation status of @babel/* and jest-related packages
