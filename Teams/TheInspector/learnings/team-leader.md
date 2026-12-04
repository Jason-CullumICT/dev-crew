# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

## Learnings

### 2026-12-04 — First Full Synthesis Run

1. **Ghost coverage inflates spec coverage metrics** — quality-oracle found FR-dependency-search shows as "covered" in the traceability enforcer because a test file contains a `// Verifies:` comment, but the route is never registered. Always cross-check coverage % against whether the implementation actually exists, not just that tests exist.

2. **Dependency auditor dramatically changes the grade** — quality-oracle alone gave C (1 P1). Adding the dependency-auditor revealed 6 more P1 CVEs, pushing the overall grade to D. Always run both specialists before grading.

3. **portal/ has the heaviest vulnerability footprint** — 62 CVEs (5 critical) in portal/Backend vs 12 in Source/Backend. Portal infrastructure is not synced with the main app's dep tree and should be treated as a separate audit target.

4. **Vitest CVE is a direct dependency risk** — DEP-006 affects a direct devDependency in Source/Frontend. Unlike transitive CVEs, this is fully controllable by the team. Direct deps with P1 CVEs must be treated as block-deployment issues even if they are devDependencies, because they affect CI/CD pipeline integrity.

5. **Services offline → static-only audit** — Without live services, performance-profiler and chaos-monkey cannot run. The report should explicitly flag "dynamic tests not run" in §4 Scope and in the grade rationale so readers understand the grade may improve or worsen once services are live.

6. **Cross-reference map is the most useful synthesis output** — grouping findings by root cause (e.g., "stale Express middleware stack" covering 3 findings) gives the fixing team actionable single-command remediation paths rather than 15 independent tickets.

7. **Escalation block should fire for any finding tagged `[ESCALATE → TheGuardians]`** — even if the app has no authentication layer today, trust-boundary CVEs like proxy-addr must be escalated because they silently inherit into any auth layer added later.

8. **Grade threshold from config should be respected strictly** — the config defines F as "exploitable auth bypass + critical domain failure." Even with 7 P1s, D is correct here because the proxy-addr bypass requires the app to actually use IP-based auth (which it doesn't yet), and QO-001 is a missing feature not a catastrophic failure. Apply the config's own definition, not intuition.
