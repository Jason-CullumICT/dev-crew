# Dependency Auditor Learnings

_Persistent learnings for the dependency auditor agent. Updated after each audit run._

## Learnings

### First Audit Run (2026-12-06)

#### Critical Issues Found
- **5 CRITICAL CVEs** across npm workspaces requiring immediate remediation:
  1. **cross-spawn**: Command injection on Windows (Backend)
  2. **handlebars**: 11 RCE vulnerabilities via template injection (Backend)
  3. **proxy-addr**: IP spoofing via IPv4-mapped IPv6 (Backend)
  4. **tinypool**: Prototype pollution to RCE (Frontend, via vitest)
  5. **vitest UI**: Arbitrary file read when listening (Frontend)

#### Packages with Recurring CVE Patterns
- **handlebars** (11 CVEs): Template injection framework - consider alternative if possible
- **browserslist** (2 CVEs): DoS via memory exhaustion - commonly used in build chain
- **js-yaml** (4 CVEs): Merge key DoS - affected by multiple CVE-2026-* issues
- **postcss** (4 CVEs): XSS and file disclosure - CSS processing pipeline risk
- **react-router** (5 CVEs): Redirect handling has endemic issues - follow updates carefully

#### Dependency Landscape
- **npm** is the only package manager detected
- **Backend**: 13 direct / 412 total (399 transitive) - moderate supply chain surface
- **Frontend**: 13 direct / 231 total (218 transitive) - moderate supply chain surface
- **E2E**: Clean - no critical dependencies
- Total CVEs: 48 (31 Backend, 17 Frontend)

#### Audit Tool Availability
- `npm audit --json` ✓ Available on all Backend/Frontend/E2E workspaces
- `npm outdated --json` ✓ Available
- `npm update` ✓ Works but requires testing after major version bumps
- `license-checker` - Not pre-installed; fallback to package.json reading

#### Watch List (High-Risk Packages)
- **handlebars** - Template injection risk; multiple AST bypass CVEs
- **vite** - Dev server path traversal and RCE; 7 HIGH CVEs
- **react-router** - Open redirect patterns; multiple bypass attempts
- **js-yaml** - Quadratic CPU consumption; regression prone

#### License Compliance (Preliminary)
- No GPL/AGPL detected in Frontend/Backend (need full scan with license-checker)
- Mostly MIT/Apache 2.0 ecosystem
- No obvious licensing conflicts yet

#### Recommendations for Next Audit
1. Install and use `npx license-checker --json` for full license audit
2. Create GitHub Actions workflow with `npm audit` in CI/CD
3. Set up Dependabot alerts for critical/high severity only
4. Establish 48-hour SLA for critical CVE patches
5. Post-update verification: run full test suite and manual smoke tests
6. Consider ast-grep rules for handlebars template patterns if used with untrusted input
