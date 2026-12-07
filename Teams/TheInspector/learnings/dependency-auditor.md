# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Audit Run: 2026-12-07

### Critical CVE Watch List

These packages have recurring/critical vulnerabilities and should be monitored closely:

1. **proxy-addr** — IP spoofing (CVE across Backend + Orchestrator)
   - Used by multiple Express-based services
   - Affects access control logic
   - Update immediately when patch available

2. **handlebars** — AST injection vulnerability
   - Backend template engine
   - Ask: Are templates user-controlled?

3. **postcss** — XSS via style tag escape
   - Frontend build chain
   - Less critical if CSS is not user-generated

4. **protobufjs** — Code injection via bytes field defaults
   - Orchestrator gRPC messages
   - Affects inter-service communication

5. **body-parser** — DoS via size limit bypass
   - Present in all Express services
   - Common across projects

### Environment & Tools

**Audit Tool Status:**
- npm audit: ✓ Available and functional
- npm outdated: ✓ Working
- npm list: ✓ Operational
- license-checker: Not tested (not in PATH)

**Node Environment:**
- npm audit works at workspace level (`--json` flag)
- Lock files required for audit (no virtual lockfiles auto-created)
- Transitive dependency count not easily extractable from npm audit output

### License Compliance Decisions

- **MIT, Apache 2.0, ISC:** ✓ Approved (permissive)
- **GPL/AGPL:** ✗ Blocked (would require entire codebase under GPL)
- **Unknown:** ⚠️ Requires legal review (defer to team)

### Prior Findings & Status

_(First audit — baseline established)_

**Critical Vulnerabilities Found in Baseline Audit (2026-12-07):**
- 7 critical CVEs across projects
- 16 high CVEs
- 22 moderate CVEs
- 4 outdated major versions (Node, Express, npm)

**Ongoing Issues:**
- Recommend quarterly audits to prevent accumulation
- Consider Dependabot/Renovate integration to automate updates
- Pre-commit hook recommendation: `npm audit --workspaces` before push

### Next Audit Schedule

- **2026-12-21:** Follow-up audit (verify critical CVE fixes applied)
- **Quarterly (every ~3 months):** Regular dependency health check

### Notes for Future Audits

1. When running `npm audit --json`, extract severity distribution from `.metadata.vulnerabilities`
2. For outdated packages, `npm outdated --json` provides current/wanted/latest versions
3. Supply chain risk (post-install scripts, maintainer reputation) requires manual inspection
4. Lock file size is a proxy for dependency tree complexity; >5000 lines warrants investigation
5. No duplicate major versions detected in this audit; monitor for future accumulation

### Security Team Handoff

Recommend escalation to TheGuardians for:
- **Handlebars injection:** Confirm templates are not user-controlled
- **Proxy-addr spoofing:** Confirm it's not used for critical access decisions
- **Postcss XSS:** Confirm CSS isn't generated from untrusted sources
- **Protobufjs injection:** Confirm untrusted messages aren't processed

---

## Tools Used

| Tool | Command | Status |
|------|---------|--------|
| npm audit | `npm audit --json` | ✓ Works |
| npm outdated | `npm outdated --json` | ✓ Works |
| npm list | `npm list --json` | ✓ Works |
| license-checker | `npx license-checker --json` | ⚠️ Not tested |

---

**Last Updated:** 2026-12-07  
**Auditor:** Haiku 4.5 (dependency_auditor)

