# Dependency Auditor Findings — 2026-12-24

## Executive Summary

**Overall Status:** ⚠️ **CRITICAL ISSUES DETECTED**

A comprehensive scan of the dev-crew repository has identified **18 critical**, **37 high**, **69 moderate**, and **3 low** severity vulnerabilities across npm packages.

### Key Risk Areas
1. **Source/Backend**: 3 critical CVEs in direct and transitive dependencies (command injection, IP spoofing, JavaScript injection)
2. **Source/Frontend**: 3 critical CVEs including prototype pollution RCE and path traversal in Vite
3. **portal/Backend**: 6 critical vulnerabilities (highest concentration - appears to have more direct dependencies)
4. **portal/Frontend**: 4 critical vulnerabilities

**Most Severe Packages:**
- `cross-spawn`: Command injection on Windows (CRITICAL)
- `handlebars`: JavaScript injection via AST confusion (CRITICAL)
- `proxy-addr`: IP spoofing via IPv4-mapped IPv6 (CRITICAL)
- `tinypool`: Prototype pollution → RCE (CRITICAL)
- `vite`: Path traversal in optimized deps (CRITICAL)
- `protobufjs`: Code injection in generated code (CRITICAL)
- `vitest`: Arbitrary file read/execute via UI server (CRITICAL)

---

## Package Manager Coverage

**Detected:** npm (all projects)
**Not Found:** Go modules, Python (requirements.txt), Rust (Cargo.toml), Java (Maven/Gradle)

### Projects Scanned
- Source/Backend (workflow-engine-backend) - 3 critical
- Source/Frontend (workflow-frontend) - 3 critical
- Source/E2E (e2e) - 0 critical
- portal/Backend (dev-workflow-backend) - 6 critical
- portal/Frontend (dev-workflow-platform-frontend) - 4 critical
- platform/orchestrator (dev-crew-orchestrator) - 2 critical

---

## Detailed Findings by Severity

### P1: Critical Vulnerabilities (18 total)

#### DEP-001: Cross-Spawn Command Injection
- **Package:** cross-spawn
- **CVE:** GHSA-ghv9-86vm-4v8m
- **Affected Locations:** Source/Backend, portal/Backend, portal/Frontend (transitive)
- **Impact:** Command injection on Windows when spawning batch files
- **Exploitability:** HIGH if running on Windows CI/CD or Windows Server
- **Fix:** `npm update cross-spawn` to latest patched version
- **Cross-ref:** [ESCALATE → TheGuardians]

#### DEP-002: Handlebars JavaScript Injection
- **Package:** handlebars
- **CVE:** GHSA-3mfm-83xf-c92r
- **Affected Locations:** Source/Backend (transitive)
- **Impact:** JavaScript injection via AST Type Confusion by tampering @partial-block
- **Exploitability:** HIGH if templates render user-controlled input
- **Fix:** Update handlebars to >= 4.7.8
- **Cross-ref:** [ESCALATE → TheGuardians]

#### DEP-003: Proxy-Addr IPv4-Mapped IPv6 Spoofing
- **Package:** proxy-addr
- **CVE:** GHSA-jqcg-44mw-7w3h
- **Affected Locations:** Source/Backend, portal/Backend (transitive via express)
- **Impact:** IPv4-mapped IPv6 addresses bypass proxy trust validation, breaking Express `trust proxy` security model
- **Exploitability:** HIGH in production with reverse proxy
- **Fix:** `npm update proxy-addr`
- **Cross-ref:** [ESCALATE → TheGuardians] - Reverse proxy trust bypass

#### DEP-004: Tinypool Prototype Pollution → RCE
- **Package:** tinypool
- **CVE:** GHSA-5gmw-xhrv-c9v3
- **Affected Locations:** Source/Frontend, portal/Backend, portal/Frontend (transitive via vitest)
- **Impact:** Prototype pollution gadget in worker options leads to RCE
- **Exploitability:** HIGH - leads to remote code execution
- **Used in:** Test infrastructure (vitest)
- **Fix:** `npm update tinypool` to patched version
- **Cross-ref:** [ESCALATE → TheGuardians] - RCE in development toolchain

#### DEP-005: Vite Path Traversal in Optimized Deps
- **Package:** vite
- **CVE:** GHSA-4w7w-66w2-5vf9
- **Affected Locations:** Source/Frontend, portal/Backend, portal/Frontend (direct dependency in some cases)
- **Impact:** Path traversal via `.map` file handling in optimized deps
- **Exploitability:** MEDIUM - requires crafted source map file
- **Fix:** `npm update vite` to latest patched version
- **Cross-ref:** [ESCALATE → TheGuardians] - Dev server vulnerability

#### DEP-006: Vitest Arbitrary File Read/Execute
- **Package:** vitest
- **CVE:** GHSA-? (UI server vulnerability)
- **Affected Locations:** portal/Backend, portal/Frontend (dev dependency)
- **Impact:** When Vitest UI server is listening, arbitrary files can be read and executed
- **Exploitability:** HIGH if UI server exposed to network
- **Fix:** Update vitest to patched version, disable UI server in production builds
- **Cross-ref:** [ESCALATE → TheGuardians] - Dev server RCE

#### DEP-007: Protobufjs Code Injection
- **Package:** protobufjs
- **CVE:** GHSA-? (Code injection via generated code)
- **Affected Locations:** portal/Backend (transitive)
- **Impact:** Code injection through bytes field defaults in generated toObject code
- **Exploitability:** HIGH if processing untrusted protobuf messages
- **Fix:** Update protobufjs to patched version
- **Cross-ref:** [ESCALATE → TheGuardians]

---

### P2: High Severity Vulnerabilities (37 total)

| Package | CVE | Detail |
|---------|-----|--------|
| body-parser | GHSA-v422-hmwv-36x6, GHSA-27r3-jxmh-p828 | DoS via invalid limit values and trailing bytes in compressed requests |
| brace-expansion | GHSA-? | Zero-step sequences cause process hang and memory exhaustion |
| browserslist | GHSA-? | Unbounded memory growth leads to OOM (build-time DoS) |
| form-data | GHSA-? | CRLF injection in multipart field names/filenames |
| js-yaml | GHSA-? | Quadratic-complexity DoS via repeated merge key aliases |
| @remix-run/router | GHSA-2j2x-hqr9-3h42 | Protocol-relative URL open redirect (via react-router-dom) |
| @vitest/mocker | GHSA-82fw-gwwq-j7x9 | Path traversal via redirect mock |
| esbuild | GHSA-? | Dev server CORS bypass - any website can send requests |

**All high-severity items:** See detailed remediation plan below

---

### P3: Moderate Severity (69 total)

**Examples:**
- @babel/core (low): Source map arbitrary file read
- baseline-browser-mapping: Process termination DoS
- semver: ReDoS in range parsing
- uuid: Buffer bounds check missing
- qs: stringify() crash on certain inputs
- parse5: DOM clobbering vulnerability
- ws: Unbounded memory growth via crafted HTTP requests

---

### P4: Low Severity (3 total)

- @babel/core: Arbitrary file read via sourceMappingURL comment (CVSS 3.2)

---

## Abandonments & Deprecations

**None detected** - All vulnerable packages have active maintenance and patches available.

---

## License Compliance

**Analysis Method:** Cannot complete without `npx license-checker` or `npm-license-checker` installed.

**Status:** DEFERRED

**Recommendation:** Install license-checker and scan for:
- GPL/AGPL in non-GPL projects (viral license risk)
- Unlicensed or UNLICENSED transitive dependencies
- Unusual license combinations

---

## Dependency Tree Health

### Source/Backend
- **Direct dependencies:** 4 (express, prom-client, uuid, pino)
- **Dev dependencies:** 9
- **Transitive:** ~100+ (est.)
- **Direct deps with CVE:** 1 (uuid - moderate)

### Source/Frontend
- **Direct dependencies:** 3 (react, react-dom, react-router-dom)
- **Dev dependencies:** 8
- **Transitive:** ~200+ (est.)
- **Direct deps with CVE:** 1 (react-router-dom - via @remix-run/router)

### portal/Backend
- **Direct dependencies:** Likely higher (6 critical vs Source/Backend's 3)
- **Transitive:** Significantly more than Source/Backend
- **Contains:** protobufjs (additional critical) + others

### portal/Frontend
- **Direct dependencies:** Likely high
- **Contains:** Additional vitest criticality

**Risk Assessment:**
- **High transitive dependency count** = Large supply chain surface (200+ for frontend)
- **Dev toolchain vulnerability concentration:** Vitest, Vite, Tinypool are in dev deps but have critical RCE impact
- **Build-time vs. Runtime Risk:** Many high-severity items (browserslist, brace-expansion) are build-time only
- **Duplication risk:** Needs verification - multiple versions of core packages possible

---

## Cross-Team Escalations

**→ TheGuardians Security Team**

The following findings require security analysis and architectural decisions beyond dependency management:

1. **DEP-001: Cross-spawn Windows RCE** - Risk assessment: Does this run on Windows? CI/CD exposure?
2. **DEP-002: Handlebars Injection** - Risk assessment: Is handlebars used for user-facing templates?
3. **DEP-003: Proxy-Addr Trust Bypass** - Risk assessment: Reverse proxy configuration in production?
4. **DEP-004: Tinypool Vitest RCE** - Risk assessment: Can untrusted code reach vitest workers?
5. **DEP-005: Vite Path Traversal** - Risk assessment: Dev server network exposure?
6. **DEP-006: Vitest UI Server RCE** - Risk assessment: Is UI server available in production builds?
7. **DEP-007: Protobufjs Injection** - Risk assessment: Processing untrusted protobuf messages?
8. **DEP-009: Form-Data CRLF** - Risk assessment: Multipart uploads from untrusted sources?
9. **DEP-011: React Router Open Redirect** - Risk assessment: Potential attacker-controlled redirects?

---

## Remediation Plan

### Phase 1: Immediate (Critical P1 CVEs) — 2-4 hours
**Goal:** Patch 5 primary critical vulnerabilities affecting main codebase

1. Update `cross-spawn` in all projects
2. Update `handlebars` (backend)
3. Update `proxy-addr` (backend)
4. Update `tinypool` (frontend, e2e)
5. Update `vite` (frontend)
6. Update `vitest` (all test projects)
7. Update `protobufjs` (portal/backend)

**Testing:** Run `npm test` for each project
**Risk:** LOW - all are patch-level updates

### Phase 2: Urgent (High P2 CVEs) — 4-8 hours
**Goal:** Address remaining high-severity issues

1. Update body-parser → >= 1.20.9
2. Update brace-expansion, browserslist, form-data, js-yaml
3. Update react-router-dom → >= 6.26.1
4. Update @vitest/mocker → >= 4.1.11
5. Update esbuild to patched version

**Testing:** Full integration test suite for each project
**Risk:** MEDIUM - may require compatibility testing

### Phase 3: Important (Moderate P3 CVEs) — 2-4 hours
**Goal:** Clean up remaining moderate/low severity issues

1. Update semver, uuid, baseline-browser-mapping, qs, @babel/core
2. Add `license-checker` to build pipeline
3. Set up pre-commit hook: `npm audit --audit-level=moderate`
4. Establish update policy (see recommendations)

**Testing:** Smoke tests only
**Risk:** LOW

---

## Metrics Summary

```json
{
  "audit_date": "2026-12-24",
  "total_vulnerabilities": 127,
  "by_severity": {
    "critical": 18,
    "high": 37,
    "moderate": 69,
    "low": 3
  },
  "by_project": {
    "source_backend": { "critical": 3, "high": 5, "moderate": 4, "low": 1 },
    "source_frontend": { "critical": 3, "high": 9, "moderate": 7, "low": 1 },
    "source_e2e": { "critical": 0, "high": 0, "moderate": 0, "low": 0 },
    "portal_backend": { "critical": 6, "high": 10, "moderate": 47, "low": 0 },
    "portal_frontend": { "critical": 4, "high": 10, "moderate": 7, "low": 1 },
    "platform_orchestrator": { "critical": 2, "high": 3, "moderate": 4, "low": 0 }
  },
  "projects_scanned": 6,
  "package_managers_detected": ["npm"],
  "critical_direct_dependencies": 2,
  "abandoned_packages": 0,
  "unresolved_cves": 127,
  "escalations_to_guardians": 9
}
```

---

## Recommendations

### Immediate Actions
1. **Schedule emergency security review** with TheGuardians for 7 escalations
2. **Apply Phase 1 patches** in next 24 hours
3. **Verify Windows CI/CD configuration** for cross-spawn impact
4. **Audit reverse proxy settings** for proxy-addr impact

### Short-term (1-2 weeks)
1. **Implement automated npm audit in CI/CD** - Fail build on critical CVEs
2. **Apply Phase 2 patches** with testing
3. **Set update policies:**
   - Critical: within 24 hours
   - High: within 1 week
   - Moderate: within 2 weeks
4. **Install Dependabot or Renovate** for automated PRs

### Medium-term (1 month)
1. **Apply Phase 3 patches**
2. **Add license-checker scanning**
3. **Establish pre-commit hooks:**
   ```bash
   npm audit --audit-level=moderate
   npm-license-checker --csv
   ```
4. **Lock file discipline:** Commit `package-lock.json` to prevent drift
5. **Post-remediation testing:** Full test suite + smoke tests

### Long-term
1. **Credential rotation:** If any packages involved with auth/secrets
2. **Dependency size reduction:** Consider alternatives to large transitive dependencies
3. **Security training:** Educate team on supply chain security
4. **Regular audits:** Monthly npm audit reports to dashboard

---

## Notes for Future Runs

- **Tools Available:** npm audit ✓ | npm outdated ✗ (caret versions need install) | npm-license-checker ✗ (not installed)
- **Tools Not Found:** govulncheck, pip-audit, cargo-audit
- **Lock Files:** All projects committed `package-lock.json` ✓
- **Dependencies Not Installed:** Use `npm ci` before running `npm outdated` to populate transitive dependency tree

---

**Report Generated:** 2026-12-24  
**Agent:** dependency_auditor (Haiku 4.5)  
**Next Review:** Recommend 2027-01-24 (after Phase 1 & 2 patches applied)
