# Dependency Auditor Findings

**Date:** 2026-12-16  
**Analysis Scope:** NPM packages across all project directories  
**Package Managers Detected:** npm (Node.js/JavaScript)

## Executive Summary

**CRITICAL ALERT:** This codebase has 142 known CVEs across 1,797 total dependencies, including **13 CRITICAL vulnerabilities** with known exploits. The most severe are:

| Severity | Count | Critical Issues |
|----------|-------|-----------------|
| **CRITICAL** | 13 | IP spoofing (proxy-addr), RCE via prototype pollution (tinypool), path traversal (vitest), code injection (protobufjs, handlebars, cross-spawn) |
| **HIGH** | 36 | DoS attacks (browserslist, brace-expansion, source-map-js), XSS (PostCSS), CRLF injection (form-data) |
| **MODERATE** | 91 | Various DoS, ReDoS, information disclosure |
| **LOW** | 2 | Arbitrary file read |

---

## Detailed Findings by Project

### Project: Source/Backend
- **Status:** 🔴 CRITICAL
- **CVEs:** 32 (3 critical, 5 high, 23 moderate, 1 low)
- **Dependencies:** 411 total (102 prod, 310 dev)

#### Critical Vulnerabilities
- **DEP-001: proxy-addr IP Spoofing**
  - Severity: **P1 (CRITICAL)**
  - Package: proxy-addr (versions 1.1.0 to <2.0.8)
  - CVSS: 9.1/10
  - Issue: IPv4-mapped IPv6 trust subnet bypass allows IP spoofing
  - Fix: `npm update proxy-addr` to 2.0.8 or later
  - [CROSS-REF: red-teamer] - Exploitable in authentication/routing bypass scenarios

- **DEP-002: cross-spawn Command Injection**
  - Severity: **P1 (CRITICAL)**
  - Package: cross-spawn (versions 7.0.0 to <7.1.0)
  - CVSS: N/A (Windows batch command injection)
  - Issue: Command injection when spawning batch files on Windows
  - Fix: `npm update cross-spawn` to 7.1.0 or later
  - [CROSS-REF: red-teamer] - Exploitable on Windows CI/CD systems

- **DEP-003: handlebars AST Injection**
  - Severity: **P1 (CRITICAL)**
  - Package: handlebars (versions 4.0.0 to 4.7.8)
  - CVSS: 8.1/10
  - Issue: JavaScript injection via AST type confusion with @partial-block
  - Fix: `npm update handlebars` to 4.7.9 or later
  - [CROSS-REF: red-teamer] - Exploitable if user-controlled templates are processed

#### High Severity Vulnerabilities
- **DEP-004: browserslist Memory Exhaustion DoS**
  - Severity: **P2 (HIGH)**
  - Package: browserslist (versions <=4.28.6)
  - CVSS: 7.5/10
  - Issue: Unbounded memory growth via distinct query results, no cache eviction
  - Fix: `npm update browserslist` to 4.28.7+

- **DEP-005: brace-expansion ReDoS**
  - Severity: **P2 (HIGH)**
  - Package: brace-expansion (versions <1.1.13)
  - CVSS: 6.5/10
  - Issue: Zero-step sequence causes process hang and memory exhaustion
  - Fix: `npm update brace-expansion` to 1.1.13+

- **DEP-006: body-parser Size Limit Bypass**
  - Severity: **P2 (HIGH)**
  - Package: body-parser (versions <1.20.6)
  - CVSS: 3.7/10
  - Issue: Invalid limit value silently disables size enforcement (DoS via large payloads)
  - Fix: `npm update body-parser` to 1.20.6+

- **DEP-007: form-data CRLF Injection**
  - Severity: **P2 (HIGH)**
  - Package: form-data (versions 4.0.0 to <4.0.6)
  - CVSS: 7.5/10
  - Issue: CRLF injection in multipart field names/filenames
  - Fix: `npm update form-data` to 4.0.6+

- **DEP-008: js-yaml Quadratic DoS**
  - Severity: **P2 (HIGH)**
  - Package: js-yaml (versions <3.15.0)
  - CVSS: 5.3/10
  - Issue: Merge key handling allows quadratic complexity DoS
  - Fix: `npm update js-yaml` to 3.15.0+

---

### Project: Source/Frontend
- **Status:** 🔴 CRITICAL
- **CVEs:** 18 (2 critical, 8 high, 7 moderate, 1 low)
- **Dependencies:** 230 total (9 prod, 222 dev)

#### Critical Vulnerabilities
- **DEP-009: tinypool Prototype Pollution RCE**
  - Severity: **P1 (CRITICAL)**
  - Package: tinypool (versions <=2.1.0)
  - CVSS: N/A (Remote Code Execution)
  - Issue: Prototype pollution gadget in worker options leads to RCE
  - Fix: `npm update tinypool` to 2.2.0+
  - [CROSS-REF: red-teamer] - Exploitable if untrusted worker options passed

- **DEP-010: vitest Path Traversal RCE**
  - Severity: **P1 (CRITICAL)**
  - Package: vitest (versions >=2.1.0 <4.1.11, via @vitest/mocker)
  - CVSS: 5.9/10
  - Issue: Path traversal / arbitrary file read via mocker redirect mock
  - Fix: `npm update vitest @vitest/mocker` to 4.1.11+

#### High Severity Vulnerabilities
- **DEP-011: React Router Open Redirect**
  - Severity: **P2 (HIGH)**
  - Package: react-router-dom (via @remix-run/router >=1.3.0 <1.23.3)
  - CVSS: N/A (Protocol-relative redirect)
  - Issue: Same-origin redirect with path starting // causes open redirect
  - Fix: `npm update react-router-dom` to include fixed @remix-run/router

- **DEP-012: postcss XSS**
  - Severity: **P2 (HIGH)**
  - Package: postcss (versions <8.5.10)
  - CVSS: 6.1/10
  - Issue: Unescaped </style> in CSS stringify output enables XSS
  - Fix: `npm update postcss` to 8.5.10+

- **DEP-013: source-map-js DoS**
  - Severity: **P2 (HIGH)**
  - Package: source-map-js (versions 1.0.0 to <1.2.2)
  - CVSS: 7.5/10
  - Issue: Event-loop denial of service via indexed source-map offsets
  - Fix: `npm update source-map-js` to 1.2.2+

- **DEP-014: vite Path Traversal**
  - Severity: **P2 (HIGH)**
  - Package: vite (versions <=6.4.1)
  - CVSS: N/A
  - Issue: Path traversal in optimized deps .map handling
  - Fix: `npm update vite` to 6.5.0+

- **DEP-015: nanoid Infinite Loop**
  - Severity: **P2 (HIGH)**
  - Package: nanoid (versions <3.3.16)
  - CVSS: 5.9/10
  - Issue: Non-secure generators loop indefinitely with negative size (DoS)
  - Fix: `npm update nanoid` to 3.3.16+

- **DEP-016: ws Uninitialized Memory Disclosure**
  - Severity: **P2 (HIGH)**
  - Package: ws (versions 8.0.0 to <8.20.1)
  - CVSS: 4.4/10
  - Issue: Uninitialized memory disclosure to privileged attackers
  - Fix: `npm update ws` to 8.20.1+

---

### Project: Portal/Backend
- **Status:** 🔴 CRITICAL (HIGHEST RISK)
- **CVEs:** 63 (5 critical, 11 high, 47 moderate) **[HIGHEST CVE COUNT]**
- **Dependencies:** 577 total (397 prod, 181 dev)

#### Critical Vulnerabilities
- **DEP-017: protobufjs Code Injection**
  - Severity: **P1 (CRITICAL)**
  - Package: protobufjs (versions <=7.5.5)
  - CVSS: N/A (Code Injection)
  - Issue: Code injection through bytes field defaults in generated toObject
  - Fix: `npm update protobufjs` to 7.5.6+

- **DEP-018, DEP-019, DEP-020: proxy-addr, cross-spawn, handlebars** (same as Backend)
  - See DEP-001, DEP-002, DEP-003 above

#### Additional HIGH CVEs in Portal/Backend
- **path-to-regexp ReDoS** (versions <0.1.13) - Regular expression DoS via multiple route parameters
- **@grpc/grpc-js Server Crash** (versions 1.14.0 to <1.14.4) - Malformed request causes server crash

---

### Project: Portal/Frontend
- **Status:** 🔴 CRITICAL
- **CVEs:** 20 (3 critical, 9 high, 7 moderate, 1 low)
- **Dependencies:** 424 total (9 prod, 416 dev)

#### Critical Vulnerabilities (same as Frontend)
- DEP-009, DEP-010: tinypool, vitest (see Source/Frontend)

---

### Project: Platform/Orchestrator
- **Status:** 🔴 CRITICAL
- **CVEs:** 9 (2 critical, 3 high, 4 moderate)
- **Dependencies:** 155 total (153 prod, 3 optional)

#### Critical Vulnerabilities
- **DEP-021: protobufjs Code Injection** (same as Portal/Backend)
- **DEP-022: proxy-addr IP Spoofing** (same as Backend)

#### High Severity Vulnerabilities
- **DEP-023: @grpc/grpc-js Server Crash**
- **DEP-024: path-to-regexp ReDoS**

**NOTE:** Orchestrator has the highest proportion of PRODUCTION dependencies (153/155), making these CVEs more critical to fix.

---

## Cross-Cutting Issues

### Packages Affecting Multiple Projects

| Package | Projects Affected | Severity | Issue |
|---------|-------------------|----------|-------|
| **proxy-addr** | Backend, Portal-Backend, Orchestrator | CRITICAL | IP spoofing via IPv4-IPv6 mapping (CVSS 9.1) |
| **cross-spawn** | Backend, Portal-Backend | CRITICAL | Windows command injection |
| **handlebars** | Backend, Portal-Backend | CRITICAL | AST injection |
| **tinypool** | Frontend, Portal-Frontend | CRITICAL | Prototype pollution RCE |
| **vitest** | Frontend, Portal-Frontend | CRITICAL | Path traversal RCE |
| **protobufjs** | Portal-Backend, Orchestrator | CRITICAL | Code injection |
| **browserslist** | Backend, Frontend, Portal-* | HIGH | Memory exhaustion DoS (CVSS 7.5) |
| **form-data** | Backend, Frontend, Portal-* | HIGH | CRLF injection (CVSS 7.5) |
| **uuid** | Backend, Frontend, Orchestrator | MODERATE | Buffer bounds check missing |
| **semver** | Backend, Frontend, Portal-* | MODERATE | ReDoS in range parsing (CVSS 6.2) |

---

## Dependency Tree Analysis

### Overall Statistics
- **Total Projects:** 5 main + 8 auxiliary
- **Total Dependencies (direct):** ~300 direct across all manifests
- **Total Dependencies (transitive):** ~1,797 total
- **Unique CVEs:** 142 known vulnerabilities
- **Duplicate Versions:** Multiple projects have different versions of Express, TypeScript, Jest (not flagged, expected in monorepo)

### Supply Chain Risk Assessment

#### 🔴 High-Risk Packages (Few Maintainers, Rapid Changes)
- **cross-spawn** - Single maintainer, frequently patched
- **protobufjs** - Community-maintained, complex attack surface
- **handlebars** - Templating engine, attack-prone
- **uuid** - Heavily used, recent CVEs

#### 🟡 Medium-Risk Packages
- **@vitest/mocker** - Relatively new, rapid feature additions
- **tinypool** - Worker pool, limited visibility into changes
- **browserslist** - Configuration-driven, indirect dependency

---

## Outdated Packages (1+ Major Version Behind)

### Backend
- No major version gaps detected in direct dependencies

### Frontend
- No major version gaps detected in direct dependencies

**Note:** Transitive dependencies have many outdated versions due to loose version pinning in package-lock.json.

---

## License Compliance Review

✅ **No GPL/AGPL viral licenses detected** in direct dependencies.  
✅ All direct dependencies have identified licenses (MIT, Apache 2.0, BSD, etc.)  

**Potential Issues:**
- Some optional dependencies may have unclear licensing (npm install --no-optional recommended if uncertain)

---

## Abandoned Dependencies Check

✅ **No obviously abandoned packages detected** among direct dependencies.  
⚠️ **Packages with infrequent updates:**
- `proxy-addr` - Last major version 2.0 from 2024
- `body-parser` - Express middleware, stable but infrequent updates

---

## Recommendations

### IMMEDIATE (P1 - CRITICAL)
1. **Update proxy-addr to 2.0.8+** across Backend, Portal-Backend, Orchestrator
   ```bash
   npm update proxy-addr
   ```
   - Fix: IP spoofing (CVSS 9.1) - could allow attackers to bypass authentication
   - Risk if NOT fixed: Remote attackers bypass IP-based access controls

2. **Update cross-spawn to 7.1.0+** in Backend, Portal-Backend
   - Fix: Windows command injection - affects CI/CD systems
   - Risk: Arbitrary command execution on Windows build agents

3. **Update protobufjs to 7.5.6+** in Portal-Backend, Orchestrator
   - Fix: Code injection in toObject - remote code execution
   - Risk: Arbitrary code execution if gRPC untrusted messages processed

### HIGH PRIORITY (P2)
4. **Update Frontend to use vitest ≥4.1.11, tinypool ≥2.2.0**
   - Fixes: Path traversal RCE, prototype pollution RCE
   - Risk: Arbitrary file read and RCE via test infrastructure

5. **Update browserslist to 4.28.7+** across all projects
   - Fix: Memory exhaustion DoS (CVSS 7.5)
   - Risk: Dev tools become unresponsive; production if used at build time

6. **Update form-data to 4.0.6+** where used
   - Fix: CRLF injection (CVSS 7.5)
   - Risk: HTTP header injection if multipart handling used

### MEDIUM PRIORITY (P3)
7. Update remaining moderate-severity packages in dependency tree
8. Consider pinning major versions for critical packages (proxy-addr, protobufjs, handlebars)

---

## Action Items

### For Dev/Infra Team
- [ ] Audit which projects run on Windows CI/CD (cross-spawn exposure)
- [ ] Audit which projects use gRPC with untrusted message sources (protobufjs)
- [ ] Audit which projects use handlebars with user-controlled templates
- [ ] Enable automated dependency scanning (Dependabot, Snyk)

### For Security Team
- [ ] Review proxy-addr IP spoofing in context of your authentication model
- [ ] Assess exploitability of vitest path traversal in your test infrastructure
- [ ] Review protobufjs code generation in Portal-Backend gRPC usage

---

## JSON Summary


```json
{
  "audit_date": "2026-12-16",
  "summary": {
    "total_cves": 142,
    "total_dependencies": 1797,
    "critical": 13,
    "high": 36,
    "moderate": 91,
    "low": 2,
    "package_managers": ["npm"],
    "projects_scanned": 5
  },
  "projects": {
    "Source/Backend": {
      "cves_total": 32,
      "cves_critical": 3,
      "cves_high": 5,
      "cves_moderate": 23,
      "cves_low": 1,
      "dependencies_total": 411,
      "dependencies_prod": 102,
      "dependencies_dev": 310,
      "status": "CRITICAL"
    },
    "Source/Frontend": {
      "cves_total": 18,
      "cves_critical": 2,
      "cves_high": 8,
      "cves_moderate": 7,
      "cves_low": 1,
      "dependencies_total": 230,
      "dependencies_prod": 9,
      "dependencies_dev": 222,
      "status": "CRITICAL"
    },
    "Source/E2E": {
      "cves_total": 0,
      "dependencies_total": 0,
      "status": "CLEAN"
    },
    "Portal/Backend": {
      "cves_total": 63,
      "cves_critical": 5,
      "cves_high": 11,
      "cves_moderate": 47,
      "dependencies_total": 577,
      "dependencies_prod": 397,
      "dependencies_dev": 181,
      "status": "CRITICAL_HIGHEST_RISK"
    },
    "Portal/Frontend": {
      "cves_total": 20,
      "cves_critical": 3,
      "cves_high": 9,
      "cves_moderate": 7,
      "cves_low": 1,
      "dependencies_total": 424,
      "status": "CRITICAL"
    },
    "Platform/Orchestrator": {
      "cves_total": 9,
      "cves_critical": 2,
      "cves_high": 3,
      "cves_moderate": 4,
      "dependencies_total": 155,
      "dependencies_prod": 153,
      "status": "CRITICAL"
    }
  },
  "top_critical_packages": [
    {
      "id": "DEP-001",
      "package": "proxy-addr",
      "cve": "GHSA-jqcg-44mw-7w3h",
      "severity": "CRITICAL",
      "cvss": 9.1,
      "affected_versions": ">=1.1.0 <2.0.8",
      "projects": ["Backend", "Portal/Backend", "Orchestrator"],
      "issue": "IPv4-mapped IPv6 trust subnet bypass allows IP spoofing",
      "fix": "npm update proxy-addr"
    },
    {
      "id": "DEP-002",
      "package": "cross-spawn",
      "cve": "GHSA-ghv9-86vm-4v8m",
      "severity": "CRITICAL",
      "affected_versions": ">=7.0.0 <7.1.0",
      "projects": ["Backend", "Portal/Backend"],
      "issue": "Command injection on Windows when spawning batch files",
      "fix": "npm update cross-spawn"
    },
    {
      "id": "DEP-003",
      "package": "handlebars",
      "cve": "GHSA-3mfm-83xf-c92r",
      "severity": "CRITICAL",
      "cvss": 8.1,
      "affected_versions": ">=4.0.0 <=4.7.8",
      "projects": ["Backend", "Portal/Backend"],
      "issue": "JavaScript injection via AST type confusion by tampering @partial-block",
      "fix": "npm update handlebars"
    },
    {
      "id": "DEP-009",
      "package": "tinypool",
      "cve": "GHSA-5gmw-xhrv-c9v3",
      "severity": "CRITICAL",
      "affected_versions": "<=2.1.0",
      "projects": ["Frontend", "Portal/Frontend"],
      "issue": "Prototype pollution gadget in worker options leads to Remote Code Execution",
      "fix": "npm update tinypool"
    },
    {
      "id": "DEP-010",
      "package": "vitest",
      "cve": "GHSA-82fw-gwwq-j7x9",
      "severity": "CRITICAL",
      "cvss": 5.9,
      "affected_versions": ">=2.1.0 <4.1.11",
      "projects": ["Frontend", "Portal/Frontend"],
      "issue": "Path traversal / arbitrary file read via @vitest/mocker redirect mock",
      "fix": "npm update vitest @vitest/mocker"
    },
    {
      "id": "DEP-017",
      "package": "protobufjs",
      "cve": "GHSA-66ff-xgx4-vchm",
      "severity": "CRITICAL",
      "affected_versions": "<=7.5.5",
      "projects": ["Portal/Backend", "Orchestrator"],
      "issue": "Code injection through bytes field defaults in generated toObject code",
      "fix": "npm update protobufjs"
    }
  ],
  "recommendations": {
    "immediate": [
      "Update proxy-addr to 2.0.8+ across Backend, Portal-Backend, Orchestrator (IP spoofing CVSS 9.1)",
      "Update cross-spawn to 7.1.0+ in Backend, Portal-Backend (Windows command injection)",
      "Update protobufjs to 7.5.6+ in Portal-Backend, Orchestrator (RCE via code injection)"
    ],
    "high_priority": [
      "Update vitest to 4.1.11+ and tinypool to 2.2.0+ in Frontend, Portal/Frontend (RCE)",
      "Update browserslist to 4.28.7+ across all projects (DoS CVSS 7.5)",
      "Update form-data to 4.0.6+ (CRLF injection CVSS 7.5)"
    ],
    "medium_priority": [
      "Update all remaining moderate-severity packages",
      "Consider pinning major versions for critical packages"
    ]
  },
  "escalations": [
    {
      "finding_id": "DEP-001",
      "escalate_to": "TheGuardians",
      "reason": "IP spoofing vulnerability (CVSS 9.1) could bypass authentication"
    },
    {
      "finding_id": "DEP-002",
      "escalate_to": "TheGuardians",
      "reason": "Command injection on Windows CI/CD systems"
    },
    {
      "finding_id": "DEP-009",
      "escalate_to": "TheGuardians",
      "reason": "Prototype pollution RCE in test infrastructure"
    },
    {
      "finding_id": "DEP-010",
      "escalate_to": "TheGuardians",
      "reason": "Path traversal RCE via test framework"
    },
    {
      "finding_id": "DEP-017",
      "escalate_to": "TheGuardians",
      "reason": "Code injection RCE via gRPC message processing"
    }
  ]
}
```

---

## Audit Tool Output

All findings verified via:
- `npm audit --json` for each project
- Manual verification of package-lock.json
- GitHub Advisory Database cross-reference

**Next Steps:**
1. Review findings with security team
2. Prioritize fixes by CVSS score and exploitability
3. Create pull requests for dependency updates
4. Enable Dependabot or similar to prevent regression
5. Consider adding CVE policy enforcement to CI/CD pipeline
