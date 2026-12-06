# Dependency Auditor Findings

## Executive Summary

The dev-crew project has **significant security vulnerabilities** in both Backend and Frontend npm dependencies, with **5 CRITICAL CVEs** that require immediate attention.

### Package Managers Detected
- npm (3 workspaces: Backend, Frontend, E2E)
- No Python, Go, Rust, or Java projects detected

### Dependency Summary
- **Backend**: 13 direct, 412 total dependencies
- **Frontend**: 13 direct, 231 total dependencies
- **E2E**: Minimal dependencies, no vulnerabilities
- **Total transitive dependencies**: 643 (supply chain risk surface)

### CVE Summary
- **Backend**: 3 Critical, 5 High, 22 Moderate, 1 Low = **31 total**
- **Frontend**: 2 Critical, 8 High, 6 Moderate, 1 Low = **17 total**
- **Total CVEs**: 48 (3 Critical backend + 2 Critical frontend)

---

## Critical Findings (P1)

### DEP-001: cross-spawn - Command Injection on Windows
- **Severity**: P1 (CRITICAL)
- **Category**: cve
- **Package**: cross-spawn
- **File**: Source/Backend/package-lock.json
- **Detail**: 
  - Cross-spawn has three command injection vulnerabilities on Windows:
    1. Command injection when spawning batch files
    2. Argument injection via backslashes before double quote
    3. Command injection when command is not plain program name or path
  - Affects any Backend subprocess spawning on Windows environments
- **Fix**: `npm update cross-spawn` to latest patched version
- **Cross-ref**: [ESCALATE → TheGuardians] - Direct command injection risk

### DEP-002: Handlebars.js - Multiple JavaScript Injection Vulnerabilities
- **Severity**: P1 (CRITICAL)
- **Category**: cve
- **Package**: handlebars
- **File**: Source/Backend/package-lock.json
- **Detail**: 
  - 11 JavaScript injection CVEs via AST type confusion and prototype pollution:
    1. JavaScript Injection via AST Type Confusion by tampering @partial-block
    2. Prototype Pollution Leading to XSS through Partial Template Injection
    3. Property Access Validation Bypass in container.lookup
    4. Denial of Service via Malformed Decorator Syntax
    5. JavaScript Injection in CLI Precompiler via Unescaped Names
    6. Unsafe Inline Embedding of Precompiled Templates
    7-11. Additional AST type confusion and bypass CVEs
  - If Handlebars templates process untrusted input, arbitrary code execution is possible
  - High likelihood of exploitation if used in templating
- **Fix**: `npm update handlebars` to version with security patches
- **Cross-ref**: [ESCALATE → TheGuardians] - RCE via template injection

### DEP-003: proxy-addr - IP Spoofing via IPv4-mapped IPv6
- **Severity**: P1 (CRITICAL)
- **Category**: cve
- **Package**: proxy-addr
- **File**: Source/Backend/package-lock.json
- **Detail**: 
  - proxy-addr vulnerable to IP spoofing via IPv4-mapped IPv6 trust subnet bypass
  - Allows attacker to bypass trust subnet checks and spoof their IP address
  - Affects Express middleware that trusts proxy headers
  - Critical for systems relying on IP-based access control
- **Fix**: `npm update proxy-addr` to patched version
- **Cross-ref**: [ESCALATE → TheGuardians] - Access control bypass via IP spoofing

### DEP-004: Tinypool - Prototype Pollution to RCE
- **Severity**: P1 (CRITICAL)
- **Category**: cve
- **Package**: tinypool (via vitest)
- **File**: Source/Frontend/package-lock.json
- **Detail**: 
  - Tinypool has two prototype pollution gadgets in worker options leading to RCE
  - Prototype pollution in run() options can lead to remote code execution
  - Vitest uses tinypool for concurrent test execution
  - Attacker could inject malicious worker options to execute arbitrary code
- **Fix**: `npm update vitest` to version with patched tinypool
- **Cross-ref**: [ESCALATE → TheGuardians] - RCE via prototype pollution

### DEP-005: Vitest UI - Arbitrary File Read and Execution
- **Severity**: P1 (CRITICAL)
- **Category**: cve
- **Package**: vitest (UI server)
- **File**: Source/Frontend/package-lock.json
- **Detail**: 
  - When Vitest UI server is listening (default on localhost:51204), arbitrary files can be read and executed
  - Affects local development environment if not properly isolated
  - Potential for sensitive data disclosure from development machines
- **Fix**: `npm update vitest` to patched version; disable UI server in production
- **Cross-ref**: [ESCALATE → TheGuardians] - Arbitrary file read in dev environment

---

## High-Severity Findings (P2)

### DEP-006: body-parser - DOS via Trailing Bytes
- **Severity**: P2 (HIGH)
- **Category**: cve
- **Package**: body-parser
- **File**: Source/Backend/package-lock.json
- **Detail**: 
  - Two DoS vulnerabilities:
    1. Invalid limit value silently disables size enforcement (DoS via large payloads)
    2. Trailing bytes after compressed request body causes DoS
  - Can be exploited by sending malformed requests
- **Fix**: `npm update body-parser`
- **Cross-ref**: None required

### DEP-007: brace-expansion - Multiple DOS Vulnerabilities
- **Severity**: P2 (HIGH)
- **Category**: cve
- **Package**: brace-expansion
- **File**: Source/Backend/package-lock.json
- **Detail**: 
  - 7 DoS CVEs via exponential expansion and resource exhaustion:
    1. Zero-step sequence causes process hang
    2. Exponential-time expansion of consecutive non-expanding {} groups
    3. Unbounded expansion length causing OOM
    4. Unbounded intermediate arrays bypassing prior mitigations
    5. Quadratic-time expansion causing CPU DoS
    6-7. Uncontrolled recursion on nested brace groups and parseCommaParts
  - Used in glob patterns; malicious input can crash processes
- **Fix**: `npm update brace-expansion`
- **Cross-ref**: None required

### DEP-008: browserslist - Memory Exhaustion DoS
- **Severity**: P2 (HIGH)
- **Category**: cve
- **Package**: browserslist
- **File**: Source/Backend/package-lock.json, Source/Frontend/package-lock.json
- **Detail**: 
  - Two HIGH severity DoS CVEs:
    1. Unbounded memory growth via distinct query results (OOM)
    2. Uncaught crash via prototype write in untrusted browserslist-stats.json
  - Affects build tools and browser compatibility queries
- **Fix**: `npm update browserslist`
- **Cross-ref**: None required

### DEP-009: form-data - CRLF Injection
- **Severity**: P2 (HIGH)
- **Category**: cve
- **Package**: form-data
- **File**: Source/Backend/package-lock.json, Source/Frontend/package-lock.json
- **Detail**: 
  - CRLF injection in multipart form data via unescaped field names and filenames
  - Can allow injection of arbitrary headers or body content
  - Affects any form submission with user-controlled field names
- **Fix**: `npm update form-data`
- **Cross-ref**: None required

### DEP-010: js-yaml - Quadratic CPU DoS via Merge Keys
- **Severity**: P2 (HIGH)
- **Category**: cve
- **Package**: js-yaml
- **File**: Source/Backend/package-lock.json
- **Detail**: 
  - 4 CVEs causing quadratic CPU consumption:
    1. Quadratic-complexity DoS in merge key handling
    2. Merge-key chains forcing quadratic CPU consumption
    3. Quadratic CPU consumption in !!omap resolution (CVE-2026-59870)
    4. maxTotalMergeKeys parameter doesn't actually limit CPU use
  - Parsing untrusted YAML can cause service DoS
- **Fix**: `npm update js-yaml`
- **Cross-ref**: None required

### DEP-011: nanoid - Non-secure Generators Vulnerability
- **Severity**: P2 (HIGH)
- **Category**: cve
- **Package**: nanoid
- **File**: Source/Frontend/package-lock.json
- **Detail**: 
  - 3 CVEs affecting ID generation:
    1. Non-secure generators can loop indefinitely with negative size
    2. Custom generators can loop indefinitely when size is zero
    3. Integer overflow or wraparound
  - Affects randomness/uniqueness of generated IDs
- **Fix**: `npm update nanoid`
- **Cross-ref**: None required

### DEP-012: PostCSS - Multiple XSS and File Disclosure Issues
- **Severity**: P2 (HIGH)
- **Category**: cve
- **Package**: postcss
- **File**: Source/Frontend/package-lock.json
- **Detail**: 
  - 4 HIGH severity CVEs:
    1. XSS via unescaped </style> in CSS stringify output
    2. Arbitrary file read via attacker-controlled sourceMappingURL
    3. Incomplete fix of prior CVE - attacker-controlled sourceMappingURL reads .map files
    4. Path traversal in source map auto-loading
  - Affects CSS processing pipeline
- **Fix**: `npm update postcss`
- **Cross-ref**: [CROSS-REF: red-teamer] - XSS risk if PostCSS output is not sanitized

### DEP-013: React Router - Multiple Open Redirect Issues
- **Severity**: P2 (HIGH)
- **Category**: cve
- **Package**: react-router / @remix-run/router
- **File**: Source/Frontend/package-lock.json
- **Detail**: 
  - 5 HIGH severity open redirect CVEs:
    1. Open redirect via backslash in <Link> and useNavigate
    2. Arbitrary constructor injection via deserializeErrors() in SSR hydration
    3. Same-origin redirect with path starting // (protocol-relative URL)
    4. Open redirect via tab character in redirect() paths
    5. Polynomial-time ReDoS in matchPath and matchRoutes trailing-slash handling
  - Frontend is vulnerable to open redirect attacks
- **Fix**: `npm update react-router react-router-dom`
- **Cross-ref**: [ESCALATE → TheGuardians] - Open redirect / phishing risk

### DEP-014: source-map-js - Event-loop DoS
- **Severity**: P2 (HIGH)
- **Category**: cve
- **Package**: source-map-js
- **File**: Source/Frontend/package-lock.json
- **Detail**: 
  - Event-loop denial of service through indexed source-map section offsets
  - Parsing malicious source maps can block event loop
- **Fix**: `npm update source-map-js`
- **Cross-ref**: None required

### DEP-015: Vite - Multiple Path Traversal and Security Issues
- **Severity**: P2 (HIGH)
- **Category**: cve
- **Package**: vite
- **File**: Source/Frontend/package-lock.json
- **Detail**: 
  - 7 HIGH severity CVEs:
    1. Path traversal in optimized deps .map handling
    2. NTLMv2 hash disclosure via UNC path handling on Windows (via launch-editor)
    3. escapeCmdArgs() omits % escaping on Windows
    4. Editor CLI flag misinterpretation causing arbitrary command execution
    5. fs.existsSync() existence check bypass on Windows
    6. Cross-origin script execution through Vite custom middleware
    7. Files outside server.fs.allow could be served on non-Windows
    8. server.fs.deny bypass on Windows alternate paths
  - Vite dev server has multiple security weaknesses
- **Fix**: `npm update vite`
- **Cross-ref**: [ESCALATE → TheGuardians] - Path traversal and RCE risk

### DEP-016: WebSocket (ws) - Multiple DoS Issues
- **Severity**: P2 (HIGH)
- **Category**: cve
- **Package**: ws
- **File**: Source/Frontend/package-lock.json
- **Detail**: 
  - 3 HIGH severity CVEs:
    1. Uninitialized memory disclosure via WebSocket frames
    2. Memory exhaustion DoS from tiny fragments and data chunks
    3. Memory exhaustion DoS via unbounded automatic pong responses
  - WebSocket implementation vulnerable to DoS and information disclosure
- **Fix**: `npm update ws`
- **Cross-ref**: None required

---

## Moderate-Severity Findings (P3)

### DEP-017: @babel/core - Arbitrary File Read
- **Severity**: P3 (LOW/MODERATE)
- **Category**: cve
- **Package**: @babel/core
- **File**: Source/Backend/package-lock.json, Source/Frontend/package-lock.json
- **Detail**: 
  - Arbitrary file read via sourceMappingURL comment (CWE-22, CWE-200)
  - CVSS score 3.2 (low severity)
  - Requires local access; build-time only
- **Fix**: `npm update @babel/core`
- **Cross-ref**: None required

### DEP-018: @vitest/mocker - Path Traversal and Code Injection
- **Severity**: P3 (MODERATE)
- **Category**: cve
- **Package**: @vitest/mocker
- **File**: Source/Frontend/package-lock.json
- **Detail**: 
  - 2 MODERATE CVEs:
    1. Path traversal via redirect mock (CVSS 5.9 - arbitrary file read)
    2. Code injection via unauthenticated manual mock registration
  - Affects testing setup; potential for test-time code execution
- **Fix**: `npm update vitest`
- **Cross-ref**: None required

### DEP-019: baseline-browser-mapping - DoS
- **Severity**: P3 (MODERATE)
- **Category**: cve
- **Package**: baseline-browser-mapping
- **File**: Source/Frontend/package-lock.json
- **Detail**: 
  - Process termination on invalid input causes denial of service
  - Used in browser compatibility checking
- **Fix**: `npm update baseline-browser-mapping`
- **Cross-ref**: None required

---

## Supply Chain & Dependency Health Assessment (P3)

### DEP-020: Large Transitive Dependency Tree
- **Severity**: P3 (MODERATE)
- **Category**: supply-chain
- **Package**: npm packages
- **File**: package-lock.json
- **Detail**: 
  - Backend: 412 total dependencies (13 direct) → 399 transitive
  - Frontend: 231 total dependencies (13 direct) → 218 transitive
  - Total: 643 dependencies representing significant supply chain attack surface
  - Many dependencies are dev-only but increase vulnerability surface
- **Fix**: Consider:
  - Reducing unnecessary dev dependencies
  - Using `npm prune --production` in deployment
  - Regular dependency audits (monthly)
  - Lock file management and reviewing new transitive deps
- **Cross-ref**: None required

---

## Recommendations

### Immediate (Critical Priority)
1. **Update cross-spawn** - Command injection risk
2. **Update handlebars** - Template injection RCE risk
3. **Update proxy-addr** - IP spoofing access control bypass
4. **Update vitest + tinypool** - Prototype pollution RCE
5. Run `npm audit --fix` in both Backend and Frontend (carefully review changes)

### Short-term (High Priority)
1. Update remaining HIGH severity packages (body-parser, brace-expansion, js-yaml, etc.)
2. Test thoroughly after updates (CVE-2026-* versions suggest recent fixes may need verification)
3. Set up automated dependency scanning (npm audit in CI/CD)

### Medium-term (Maintenance)
1. Reduce transitive dependencies (consider removing unused dev packages)
2. Set up Dependabot or Renovate for automatic updates
3. Establish security update SLA (critical: 24-48 hours, high: 1 week)

### Dashboard Reporting
- **Grade**: F (5 Critical + 11 High CVEs per grading rubric)
- **Blocking status**: Yes - cannot ship with critical CVEs
- **Escalation**: All critical findings require TheGuardians security review

---

## Cross-References & Escalations

**[ESCALATE → TheGuardians]:**
- DEP-001: cross-spawn (command injection)
- DEP-002: handlebars (RCE via template injection)
- DEP-003: proxy-addr (IP spoofing/access control)
- DEP-004: tinypool (prototype pollution to RCE)
- DEP-005: vitest (arbitrary file read)
- DEP-013: react-router (open redirect)
- DEP-015: vite (path traversal and RCE)

**[CROSS-REF: red-teamer]:**
- DEP-012: PostCSS (XSS if output not sanitized)
- DEP-013: React Router (open redirect/phishing)

---

