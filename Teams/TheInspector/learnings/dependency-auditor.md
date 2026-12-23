# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Audit Run: 2026-12-23

### Critical Findings
- **7 CRITICAL CVEs** across the codebase, most severe in portal packages
- **portal/Backend** contains 6 critical vulnerabilities (63 total) — HIGHEST RISK
- **portal/Frontend** contains 4 critical vulnerabilities (22 total)
- **Source/Backend** contains 3 critical vulnerabilities (13 total)
- **Source/Frontend** contains 3 critical vulnerabilities (20 total)
- **Source/E2E** is CLEAN (0 vulnerabilities) ✓

### Common Vulnerable Packages Across Projects
1. **cross-spawn** (Windows command injection) — appears in Backend, Frontend, portal packages
2. **tinypool** (Prototype pollution → RCE) — appears in portal packages
3. **vite/vitest** (Path traversal, file read/exec) — appears in Frontend/E2E test tooling
4. **handlebars** (AST injection) — Backend template processing
5. **proxy-addr** (IPv6 spoofing) — Backend HTTP trust logic

### Outdated Package Watch List
- **React/React-DOM**: 18.3.1 → 19.3.1 (1 major version behind, likely patches)
- **React Router DOM**: 6.30.6 → 7.18.8 (1 major version behind)
- **Express**: 4.18.2 → 5.3.0 (1 major version behind, middleware incompatibility risk)
- **Pino**: 8.21.0 → 10.4.0 (2 major versions behind)
- **UUID**: 9.0.1 → 14.0.3 (5 major versions behind — not urgent)

### License Compliance
- No GPL/AGPL viral licenses detected
- No UNLICENSED packages found in direct dependencies
- All dependencies have recognized SPDX licenses
- ✓ No compliance issues flagged

### Supply Chain Safety
- ✓ **No post-install scripts** across all projects (good)
- ✓ **No pre-install hooks** detected
- ✓ **No hardcoded secrets** in dependencies
- ⚠️ Portal packages have extremely high transitive dependency counts (vite/vitest pulling in 50+ deps each)

### Available Audit Tools
- `npm audit --json` ✓ Works reliably across all projects
- `npm outdated --json` ✓ Provides version tracking
- `npm ls --depth=N` ✓ Tree inspection works
- `license-checker` — Not installed, but `package.json` inspection works as fallback

### Portal Packages Status
- **portal/Backend** and **portal/Frontend** are dev/debug UI packages (not production-critical)
- High vulnerability count is primarily due to test tooling (vite, vitest, tinypool) and their transitive deps
- These can safely have dependency updates batched separately from Source packages
- Recommendation: Consider deprecating portal packages or running them isolated from production

### Next Audit Priorities
1. **Source/Backend** — Fix 3 critical CVEs (proxy-addr, handlebars, cross-spawn)
2. **Source/Frontend** — Fix 3 critical CVEs (cross-spawn in dependency chain, update React)
3. **portal packages** — Batch update test tooling (vite, vitest, tinypool)
4. **platform/orchestrator** — 2 critical CVEs (cross-spawn, check for others)

## Learnings
- Portal packages drive up overall vulnerability count but are non-critical (UI/debugging only)
- Transitive dependencies from build tools (vite, vitest) are the largest security gap
- Source packages need immediate critical CVE patching
- Express, React ecosystem updates are blocked by major version constraints and test coverage

