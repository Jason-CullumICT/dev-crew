# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Audit Run: 2026-12-16

### Critical Findings Summary
- **142 total CVEs** across 1,797 transitive dependencies
- **13 CRITICAL** vulnerabilities with known exploits
- **Portal/Backend** is highest-risk project (63 CVEs, 5 critical)
- **Platform/Orchestrator** has highest prod/total ratio (153/155 prod deps)

### High-Impact Packages (Watch List)
1. **proxy-addr** - IP spoofing via IPv4-IPv6 (CVSS 9.1) - appears in 3 projects
2. **protobufjs** - Code injection RCE - appears in 2 projects (Portal-Backend, Orchestrator)
3. **cross-spawn** - Windows command injection - appears in 2 projects
4. **handlebars** - AST injection - appears in 2 projects
5. **tinypool** - Prototype pollution RCE - appears in 2 projects (Frontend, Portal-Frontend)
6. **vitest** - Path traversal RCE - appears in 2 projects

### License Compliance
✅ **No GPL/AGPL viral licenses** in direct dependencies  
✅ All identified licenses are permissive (MIT, Apache 2.0, BSD)

### Abandoned Packages
✅ No obviously abandoned packages detected

### Audit Tool Availability
- `npm audit --json` - **Available** on all projects
- `npm outdated --json` - **Available**
- Major version outdating: Not applicable (direct deps mostly current)

### Recommended Actions
1. **IMMEDIATE:** Update proxy-addr (affects 3 projects), protobufjs (affects 2)
2. **HIGH:** Update vitest/tinypool (RCE in test infrastructure)
3. **Enable Dependabot** to prevent regression
4. Consider pinning major versions for critical packages

### Cross-Project Pattern
- Backend and Portal/Backend share many vulnerabilities (similar Express/Jest stacks)
- Frontend and Portal/Frontend share vitest/tinypool issues (testing dependencies)
- Orchestrator heavily depends on protobufjs and grpc libraries

## Learnings

1. **This is a monorepo with 10+ package.json files** - npm audit must run in each directory separately
2. **Wide dependency range** - Frontend has more dev deps (222), Backend has more prod deps (102)
3. **Transitive dependency explosion** - 1,797 total deps from ~300 direct
4. **No Python/Go/Rust packages** - only npm-based projects detected
5. **Portal directory is most vulnerable** - has 2x the CVE count of main Source directory
