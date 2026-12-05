# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

## Learnings

### 2026-12-05 — First Audit Run

**Services are typically offline in audit/CI branches.**
Both backend (3001) and frontend (5173) were offline during this audit. This is normal when running in a branch-based audit context. Plan for static-only mode as the default; dynamic mode is a bonus. Document this clearly in the report (§4 Scope).

**Specialist report format.**
Specialists write their reports to root-level `{role}-report.md` files. The team-leader reads these after specialist completion to synthesize. The dependency-auditor also writes a detailed findings file to `Teams/TheInspector/findings/dependency-audit-{date}.md`.

**Grading with partial specialist coverage.**
When performance-profiler and chaos-monkey don't run, the grade is based solely on quality-oracle + dependency-auditor findings. This creates a natural ceiling — the grade can only be as good as "no P1s, good spec coverage" but can't earn credit for passing dynamic tests. Note this in §4 and §6.

**Cross-reference map is high value.**
The cross-ref map (§8) turned 23 findings into 5 actionable fix groups. Always build it — it's the most useful output for TheFixer. Groups: express chain, vitest chain, FR-dependency-* feature set, vite chain, jest chain.

**Escalation threshold for DEP-001.**
proxy-addr IP spoofing (CVSS 9.1) was escalated to TheGuardians even though the app has no explicit authentication layer. Rationale: `req.ip` trust decisions may be implicit (rate limiting, logging, future auth). Better to escalate and have TheGuardians confirm scope than to miss it. The config's escalation trigger "auth bypass" is interpreted broadly.

**F-grade threshold.**
The config's F grade is "exploitable auth bypass + critical domain failure." Despite having 5 P1s and 48 CVEs, the grade was D (not F) because: (a) the app has no authentication layer so proxy-addr bypass isn't a confirmed auth bypass, and (b) the domain is functional (work items work) even if the dependency feature is broken. The dependency-auditor's self-grade of F was for its own domain (CVE severity), not the overall system grade.

**Spec coverage calculation.**
Enforcer tracks 13 FRs from one file; two entire spec documents are untracked (77+ FRs). Actual coverage ~30%, not 100%. Always cross-check the enforcer's scope against `Specifications/` directory listing. The mismatch (enforcer says PASSED, actual coverage is 30%) is a recurring risk — flag it every audit until QO-004 is fixed.

**Bug backlog JSON structure.**
Separate `escalations` array from `findings` array in the JSON backlog. Escalations go to TheGuardians; findings go to TheFixer. This distinction matters for downstream routing.
