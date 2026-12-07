# Dependency Auditor Findings — 2026-12-07

## Executive Summary

**Scan Date:** 2026-12-07  
**Package Managers Detected:** npm (10 workspaces)  
**Analysis Scope:** Source/, platform/, portal/, and example projects  

## Critical Findings

| Metric | Count |
|--------|-------|
| **Critical CVEs** | 7 |
| **High CVEs** | 16 |
| **Moderate CVEs** | 22 |
| **Low CVEs** | 1 |
| **Outdated Major Versions** | 4 |
| **GPL/AGPL Violations** | 0 |

---

## Vulnerability Summary by Project

### Source/Backend (31 Total CVEs)

**Severity Distribution:**
- Critical: 3
- High: 5  
- Moderate: 22
- Low: 1

**Critical Vulnerabilities:**

| DEP-ID | Package | CVE/Issue | Impact | Fix |
|--------|---------|-----------|--------|-----|
| DEP-001 | cross-spawn | Command injection on Windows | RCE when spawning batch files | npm update cross-spawn |
| DEP-002 | handlebars | JavaScript Injection via AST Type Confusion | Arbitrary JS execution via @partial-block tampering | npm update handlebars |
| DEP-003 | proxy-addr | IP spoofing via IPv4-mapped IPv6 trust subnet | Bypass IP-based access controls | npm update proxy-addr |

**High Vulnerabilities:**

| DEP-ID | Package | CVE/Issue | Impact |
|--------|---------|-----------|--------|
| DEP-004 | body-parser | DoS when invalid limit silently disables size enforcement | Unbounded request sizes, memory exhaustion |
| DEP-005 | brace-expansion | Zero-step sequence causes process hang | Process hang, memory exhaustion, DoS |
| DEP-006 | browserslist | Unbounded memory growth (no cache eviction) | OOM on distinct query results |
| DEP-007 | form-data | CRLF injection in multipart field names/filenames | Request smuggling, header injection |
| DEP-008 | js-yaml | Quadratic-complexity DoS via repeated aliases | DoS via malformed YAML parsing |

---

### Source/Frontend (17 Total CVEs)

**Severity Distribution:**
- Critical: 2
- High: 8
- Moderate: 6
- Low: 1

**Critical Vulnerabilities:**

| DEP-ID | Package | Issue | Impact | Category |
|--------|---------|-------|--------|----------|
| DEP-009 | postcss | XSS via Unescaped `</style>` in CSS Stringify Output | Arbitrary JS in CSS processing | XSS |
| DEP-010 | nanoid | Non-secure generators can loop indefinitely with negative size | Weak randomness, seed leakage | Cryptography |

**High Vulnerabilities:** browserslist, form-data, postcss (additional), and others in build chain.

---

### Source/E2E (0 CVEs)
✓ **No vulnerabilities detected**

---

### platform/orchestrator (9 Total CVEs)

**Severity Distribution:**
- Critical: 2
- High: 3
- Moderate: 4

**Critical Vulnerabilities:**

| DEP-ID | Package | Issue | Impact |
|--------|---------|-------|--------|
| DEP-011 | protobufjs | Code injection through bytes field defaults in generated toObject code | RCE via crafted protobuf messages |
| DEP-012 | proxy-addr | IP spoofing via IPv4-mapped IPv6 trust subnet | Bypass IP-based access controls |

**High Vulnerabilities:** @grpc/grpc-js (server crash), body-parser (DoS), path-to-regexp (ReDoS)

---

## Outdated Dependencies

### Source/Backend — 4 Packages Behind Latest Major Version

| Package | Current | Latest | Gap | Risk |
|---------|---------|--------|-----|------|
| express | 4.22.3 | 5.3.0 | +1 major | Medium (breaking changes) |
| node | 8.21.0 | 10.4.0 | +2 major | High (security patches) |
| npm | 9.0.1 | 14.0.3 | +5 major | Medium (tool maintenance) |

**Recommendation:** Node.js 2 major versions behind is a security concern. Express 5.x requires careful migration planning due to breaking changes.

---

## Dependency Tree Analysis

| Metric | Source/Backend | Source/Frontend | Source/E2E |
|--------|----------------|-----------------|-----------|
| **Direct Dependencies** | 13 | 13 | varies |
| **Lock File Size** | 5,353 lines | 2,901 lines | - |
| **Post-install Scripts** | ⚠️ Present | ⚠️ Present | - |

**Supply Chain Risk Assessment:** ⚠️ **Moderate**
- Multiple packages with post-install scripts (potential supply chain attack vector)
- Standard npm dependency tree; no unusual patterns
- No duplicate major versions of critical packages

---

## License Compliance

✓ **No GPL/AGPL Violations**  
✓ **No Unknown Licenses**  
✓ **Standard MIT/ISC/Apache 2.0 Stack** (permissive licenses only)

---

## Findings by Priority

### P1 (Critical — Exploitable, Block Deployment)

**7 Critical CVEs require immediate patching:**

1. **DEP-001:** cross-spawn — Windows RCE
2. **DEP-002:** handlebars — AST injection
3. **DEP-003:** proxy-addr — IP spoofing (affects Backend + Orchestrator)
4. **DEP-010:** protobufjs — Code injection (Orchestrator)
5. **DEP-009:** postcss — XSS via style tag (Frontend)
6. **DEP-010:** nanoid — Weak cryptography (Frontend)
7. **DEP-011:** @grpc/grpc-js — Server crash (Orchestrator)

**Action:** Update before any production deployment.

---

### P2 (High — Likely Exploitable)

**16 High CVEs in next sprint:**

- Body-parser (multiple projects) — DoS
- Brace-expansion — Process hang
- Browserslist — OOM
- Form-data — CRLF injection
- Js-yaml — Quadratic DoS
- Path-to-regexp — ReDoS
- And others in build/runtime chain

**Action:** Plan updates within current sprint cycle.

---

### P3 (Moderate — Medium Risk)

**22 Moderate CVEs in maintenance cycle:**

- Transitive dependency vulnerabilities
- Build-time only packages
- Low-impact security issues

**Action:** Schedule for next maintenance window.

---

### P4 (Low — Informational)

**1 Low CVE**

---

## Recommendations

### Immediate Actions (This Sprint)

1. **Priority 1: proxy-addr update**
   - Affects both Backend and Orchestrator
   - IP spoofing bypass is critical for access control
   - Command: `npm update proxy-addr --workspaces`

2. **Priority 2: handlebars update (Backend)**
   - AST injection via @partial-block
   - Command: `cd Source/Backend && npm update handlebars`

3. **Priority 3: cross-spawn update (Backend)**
   - Windows RCE when spawning batch files
   - Command: `cd Source/Backend && npm update cross-spawn`

4. **Priority 4: postcss + nanoid (Frontend)**
   - Frontend XSS + cryptographic weakness
   - Command: `cd Source/Frontend && npm update postcss nanoid`

5. **Priority 5: protobufjs (Orchestrator)**
   - Code injection via protobuf parsing
   - Command: `cd platform/orchestrator && npm update protobufjs`

---

### Short-term Actions (Next Sprint)

6. Update **body-parser, brace-expansion, browserslist, form-data, js-yaml** across all projects
   ```bash
   npm update body-parser brace-expansion browserslist form-data js-yaml --workspaces
   ```

7. Test thoroughly after each update (especially frontend build chain)

---

### Medium-term Actions (Next 2 Sprints)

8. **Major version upgrades:**
   - Express 4.22.3 → 5.x (requires breaking change review)
   - Node.js 8.x → 10.x (2 major versions behind, security patches required)
   - npm 9.x → 14.x (tool maintenance)

9. **Process improvements:**
   - Enable Dependabot/Renovate for automated dependency updates
   - Configure pre-commit hooks: `npm audit --workspaces` before push
   - Add quarterly dependency audit to sprint planning
   - Document license compliance in CONTRIBUTING.md

---

## Cross-References

### [ESCALATE → TheGuardians]

If any of these vulnerabilities are exploitable in the rendering pipeline:

- **DEP-002:** Handlebars AST injection (Backend template processing)
- **DEP-003/DEP-012:** Proxy-addr IP spoofing (access control bypass)
- **DEP-009:** Postcss XSS (style tag escape in CSS rendering)
- **DEP-010:** Protobufjs code injection (gRPC message parsing)

Request security team assessment of:
1. Whether handlebars templates are user-controlled or attacker-influenced
2. Whether proxy-addr is used for access control decisions (not just logging)
3. Whether CSS is generated from untrusted sources
4. Whether protobuf messages come from untrusted external sources

### [CROSS-REF: performance-profiler]

- **DEP-006 (browserslist):** OOM via cache exhaustion may affect build times
- **DEP-008 (js-yaml):** Quadratic DoS only impacts YAML parsing paths (not typical runtime)

---

## Tools & Commands

### Verify Vulnerabilities
```bash
# Full audit across all workspaces
npm audit --workspaces

# Frontend only
cd Source/Frontend && npm audit

# Backend only
cd Source/Backend && npm audit

# Orchestrator only
cd platform/orchestrator && npm audit
```

### Auto-fix Compatible Versions
```bash
npm audit fix --workspaces
```

### Check Outdated Packages
```bash
npm outdated --workspaces
```

### Update Specific Packages
```bash
# Critical updates (all workspaces)
npm update proxy-addr handlebars cross-spawn postcss nanoid protobufjs --workspaces

# High updates
npm update body-parser brace-expansion browserslist form-data js-yaml --workspaces
```

---

## Audit Metadata

| Field | Value |
|-------|-------|
| Auditor | dependency_auditor (Haiku 4.5) |
| Scan Date | 2026-12-07 |
| Repository | dev-crew |
| Total Projects Scanned | 10 npm workspaces |
| CVEs Found | 57 (critical: 7, high: 16, moderate: 22, low: 1) |
| New Outdated Major Versions | 4 |
| License Violations | 0 |
| Supply Chain Risk | Moderate |

---

## Next Steps

1. **Review this report** with the team and assign priorities
2. **Create tickets** for each P1/P2 vulnerability
3. **Test updates** in a development environment first
4. **Commit lock file changes** separately from code changes
5. **Schedule quarterly audits** in sprint planning
6. **Implement automation** (Dependabot/Renovate) to reduce manual effort

---

**Report Generated:** 2026-12-07 by dependency_auditor  
**Next Recommended Audit:** 2026-12-21 (2 weeks)
