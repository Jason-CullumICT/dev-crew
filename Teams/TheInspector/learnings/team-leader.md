# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

## Learnings

### 2026-12-09 — First audit run

1. **Specifications/ vs Plans/ namespace split** — This repo has *two* traceability namespaces: `Specifications/` (formal domain truth, 69+ FRs) and `Plans/` (feature plans, FR-WF-XXX and FR-dependency-XXX). The source code traces only to Plans/. Quality Oracle surfaces this as a P1 finding every audit until reconciled. Flag it prominently in the Executive Summary.

2. **Services were offline** — Backend (`:3001`) and Frontend (`:5173`) were offline during this audit. As a result, performance-profiler and chaos-monkey were not run. Static-only findings for both specialists — remind operators that these two specialists need live services.

3. **Dependency bloat in Portal** — Portal/Backend has 578 deps and 62 CVEs. This is an outlier — the Source packages are much leaner. Mention it separately in §4 Scope to avoid inflating the apparent CVE count for the main app.

4. **Handlebars injection deserves immediate escalation** — CVSS 9.8 injection in a transitive Express dependency is a block-deployment-level finding. Always check for handlebars in Express transitive deps.

5. **proxy-addr IP spoof requires TheGuardians** — The trigger is "missing access control" (from inspector.config.yml escalation thresholds). Even if the app has no explicit IP-based auth, proxy-addr affects `req.ip` which Express middleware may rely on for trust.

6. **react-router open redirect = OWASP A01** — Even though this is a frontend library CVE, it triggers the "auth bypass" escalation threshold because OWASP A01 (Broken Access Control) covers open redirects. Classify as P1 escalation, not just P2.

7. **Cross-reference map is high-value** — Operators respond best to "one fix resolves N findings" framing. Shared transitive deps (brace-expansion, browserslist, form-data) appearing in both backend and frontend should always be cross-referenced.

8. **First-audit baseline** — When no prior audit exists, all findings are NEW. The §7 Re-Verification Summary and §14 Fixed Findings sections should both say "First audit" rather than showing empty tables without explanation.

9. **npm audit JSON output** — npm audit outputs JSON cleanly via `npm audit --json`. The dependency auditor found 138 CVEs across 1,643+ transitive deps. Future audits should compare this number to track progress.

10. **Grade thresholds from inspector.config.yml** — Always read `grading:` section before assigning grade. This project has: A(max_p1:0, max_p2:3, min_cov:80), B(max_p1:0, max_p2:8, min_cov:60), C(max_p1:2, max_p2:15, min_cov:40), D(anything worse). F is reserved for exploitable auth bypass + critical domain failure.
