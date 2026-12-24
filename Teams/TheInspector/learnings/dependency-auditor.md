# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Learnings

### Audit Run: 2026-12-24

**Key Findings:**
- Repository contains 127 total npm vulnerabilities (18 critical, 37 high, 69 moderate, 3 low)
- 6 projects scanned; no Go, Python, Rust, or Java dependencies detected
- Highest concentration of critical CVEs in portal projects (6 in backend, 4 in frontend)

**Critical Package Watch List:**
1. `cross-spawn` - Windows command injection (GHSA-ghv9-86vm-4v8m) - appears in multiple projects
2. `handlebars` - JavaScript injection via AST confusion (GHSA-3mfm-83xf-c92r)
3. `proxy-addr` - IPv4-mapped IPv6 spoofing (GHSA-jqcg-44mw-7w3h)
4. `tinypool` - Prototype pollution → RCE (GHSA-5gmw-xhrv-c9v3)
5. `vite` - Path traversal in optimized deps (GHSA-4w7w-66w2-5vf9)
6. `protobufjs` - Code injection in generated code (portal/Backend only)
7. `vitest` - Arbitrary file read when UI server listening

**Common Patterns:**
- Many CVEs are in dev/test dependencies (vitest, vite, tinypool, esbuild) → dev pipeline risk
- Build-time DoS vulnerabilities (browserslist, brace-expansion, js-yaml) common
- Express/compression-related vulnerabilities (body-parser, proxy-addr) in backend
- React Router open redirect in frontend

**Supply Chain Size:**
- Source/Backend: ~100+ transitive deps (4 direct, 9 dev)
- Source/Frontend: ~200+ transitive deps (3 direct, 8 dev)
- Portal projects have significantly more dependencies

**Available Tools in Env:**
- npm audit ✓ (available, working)
- npm outdated (returns nulls with caret versions - dependency installation issue)
- license-checker - NOT installed
- govulncheck, pip-audit - NOT found

**Recommended Actions:**
1. Run npm audit as part of pre-commit hook
2. Fail CI on critical vulnerabilities
3. Set up Dependabot or Renovate
4. Install license-checker for compliance scanning
5. Coordinate with TheGuardians on 7 security escalations identified

**License Analysis Status:**
- Deferred - requires license-checker tool installation
- Next audit should include license compliance scan

**Abandonments:**
- None detected - all vulnerable packages have active maintenance tracks
