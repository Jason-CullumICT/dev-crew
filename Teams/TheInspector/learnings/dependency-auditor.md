# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Learnings

### Audit Run: 2026-12-13

**CVE Landscape Summary:**
- **Total CVEs:** 138 across 6 workspaces (grade: D)
- **Critical CVEs:** 15 (command injection, IP spoofing, code injection, prototype pollution)
- **High CVEs:** 36 (DoS vectors, open redirects, path traversal)
- **Source/E2E is clean** (0 CVEs) — minimal dependencies (6 total)

### Recurring Vulnerabilities to Monitor

1. **proxy-addr (GHSA-jqcg-44mw-7w3h):** IPv4-mapped IPv6 spoofing — appears in all Express-using backends
2. **cross-spawn (GHSA-ghv9-86vm-4v8m):** Windows command injection — in build toolchain across 4 workspaces
3. **protobufjs (GHSA-66ff-xgx4-vchm):** Bytes field injection → RCE via toObject() — affects gRPC users (orchestrator, portal)
4. **vitest (UI server):** File read/execution when listening — dev-time risk in shared environments
5. **Jest ecosystem:** 22 moderate CVEs in @jest/core, @jest/reporters — requires major version tracking

### Supply Chain Risk Findings

- **Portal/Backend (579 transitive deps):** Exceeds 500-threshold; needs quarterly audit of top 50 direct deps
- **Other workspaces:** Reasonable (157–426 range)
- **Source/E2E:** Excellent model (6 deps) — suggest for reference

### Team Coordination Required

1. **TheGuardians escalation:** DEP-002 (proxy-addr), DEP-003 (protobufjs), DEP-001 (cross-spawn in CI/CD), DEP-005 (vitest file access)
2. **TheFixer coordination:** Coordinated npm update across all 6 workspaces; suggests dependency upgrade strategy
3. **Dev environment security:** Vitest UI server should be disabled in shared/CI environments

### Packages Requiring Version Tracking

| Package | Current | Issue | Watch For |
|---------|---------|-------|-----------|
| proxy-addr | transitive | IPv6 spoofing | Updates to Express/body-parser chain |
| protobufjs | transitive | RCE via bytes | Major version changes |
| cross-spawn | transitive | Windows RCE | Used in build scripts? |
| vitest | ^1.2.2–^2.0.5 | File access | UI server exposure in CI |
| jest | ^29.7.0 | Moderate CVEs | 30.x release path |
| @grpc/grpc-js | ^1.14.0 | Crashes/cert bypass | Used in orchestrator |

### Audit Process Notes

- `npm audit --json` output requires jq parsing (many nested vulnerabilities)
- Some transitive CVEs affect via multiple paths (e.g., @grpc/grpc-js via both @opentelemetry and direct protobuf deps)
- Portal/Backend's large dep tree (579) makes direct `npm audit fix --force` risky; recommend staged updates

### License Compliance

- None of the vulnerable packages have GPL/AGPL licenses
- No unknown license findings in this audit
- Recommend quarterly license sweep

---

## Next Actions

1. **Weekly audits** until P1/P2 count drops below 10
2. **Coordinate with TheFixer** on staged npm update strategy
3. **Enable automated alerts** via npm audit in CI/CD
4. **Review vitest CI configuration** to disable UI server
5. **Schedule quarterly audit of portal/Backend's 579 deps**
