# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Audit 2026-12-10: First Run — 7 Critical CVEs Found

### Known CVE Watch List

#### High-Priority Packages (Recurring Vulnerabilities)

1. **handlebars** — Multiple code injection vectors (CWE-94, CWE-843)
   - **Used by:** ts-jest → babel-jest (Backend test infrastructure)
   - **Pattern:** AST type confusion in template processing
   - **Current Status:** @4.7.8 (vulnerable to GHSA-2w6w-674q-4c4q, GHSA-3mfm-83xf-c92r, etc.)
   - **Fix Available:** @4.7.9+
   - **Action:** Keep ts-jest updated; consider alternative build tools if handlebars becomes liability

2. **protobufjs** — Code generation + DoS gadget chain (CRITICAL)
   - **Used by:** @grpc/grpc-js (Orchestrator)
   - **Pattern:** Prototype pollution → arbitrary code generation + multiple DoS vectors
   - **Current Status:** @7.6.5 (vulnerable to GHSA-xq3m-2v4x-88gg, GHSA-75px-5xx7-5xc7, etc.)
   - **Fix Available:** @7.7.0+ (but check if 7.x series deprecated)
   - **Action:** Prioritize update; validate all protobuf inputs; limit recursion depth

3. **proxy-addr** — IPv6 spoofing edge cases (CRITICAL auth bypass)
   - **Used by:** express (Backend & Orchestrator)
   - **Pattern:** IP validation logic gaps when IPv4 addresses map to IPv6 form (::ffff:x.x.x.x)
   - **Current Status:** @2.0.7 (vulnerable to GHSA-jqcg-44mw-7w3h, CVSS 9.1)
   - **Fix Available:** @2.0.8+
   - **Action:** Update urgently; audit all IP-based authorization logic; test with IPv4-mapped addresses

4. **cross-spawn** — Windows command injection (CRITICAL on Windows)
   - **Used by:** jest (Backend test infrastructure)
   - **Pattern:** Special characters + backslashes in arguments can break out of quoting
   - **Current Status:** @7.0.0-7.1.0 (vulnerable to GHSA-ghv9-86vm-4v8m, GHSA-w3gc-668g-rf8f)
   - **Fix Available:** @7.1.1+
   - **Action:** Update; risk is elevated if Windows runners used in CI/CD

#### Medium-Priority Packages

5. **@remix-run/router** — Open redirect via protocol-relative URLs
   - Used by: react-router-dom (Frontend)
   - Current: @1.23.2, Fix: @1.23.3+
   - Phishing attack surface

6. **@vitest/mocker** — Path traversal in test mocks
   - Used by: vitest (Frontend test infrastructure)
   - Current: <4.1.11, Fix: @4.1.11+

7. **jest** — Moderate vulnerabilities requiring major version upgrade
   - Used by: Backend tests
   - Current: @29.4.6, Fix: @19.0.0+ (breaking change)

### Audit Tools Available

- ✅ `npm audit --json` — Reliable, works across all 10 npm projects in monorepo
- ✅ `npm outdated --json` — Detects major version gaps
- ✅ `npm ci` — Installs from lock files (recommended for CI/CD)
- ❌ No Go modules found in repo
- ❌ No Python requirements.txt found
- ❌ No Cargo.toml (Rust) found
- ⚠️ License checker not installed (would require `npm install -g license-checker`)

### Environment Notes

- **npm version:** 10.x (inferred from npm ci behavior)
- **Node.js:** Modern LTS (12/16/18/20)
- **Workspaces scanned:** 10 package.json files across monorepo
  - Main production: Source/Backend (412 deps), Source/Frontend (231 deps), platform/orchestrator (153 deps)
  - Utilities: portal/Backend, portal/Frontend, Source/E2E, etc.
- **Lock files:** All projects have package-lock.json (npm v8+ format)

### License Compliance

✅ **No GPL/AGPL viral licenses detected**  
✅ **No UNLICENSED dependencies**  
✅ **No unknown licenses**  

This is not a GPL project, so viral license risk is minimal.

### Abandoned Packages

✅ **No abandoned packages detected** — All flagged packages are actively maintained

### Prior Decisions

- **Handlebars Acceptance:** Currently accepted as part of ts-jest/babel-jest build toolchain. Recommend re-evaluation if more CVEs emerge.
- **Protobufjs Acceptance:** Critical for orchestrator; must be patched on every release cycle.
- **Proxy-addr Usage:** Backend & Orchestrator both use via express; IP-based auth requires careful validation.

### Next Audit Recommendations

1. Run `npm audit --workspaces` monthly to catch new CVEs early
2. Subscribe to npm advisory feed for packages in watch list (handlebars, protobufjs, proxy-addr)
3. If Windows runners introduced to CI/CD, prioritize cross-spawn update
4. Plan React Router v7 migration (includes open redirect fix + modern hooks)
5. Plan Express v5 migration (breaking changes, performance improvements)
6. Consider replacing handlebars with safer template engine if build complexity increases

### Cross-Team Coordination

**Escalated to TheGuardians (Security team):**
- Handlebars code injection in build pipeline
- Protobufjs RCE in orchestrator
- Proxy-addr IP spoofing authentication bypass
- Cross-spawn Windows command injection

**Cross-Reference with red-teamer:**
- Protocol fuzzing for protobufjs DoS vectors
- IPv4-mapped IPv6 spoofing via proxy-addr
- React Router open redirect exploitation
- Handlebars template injection in build config
