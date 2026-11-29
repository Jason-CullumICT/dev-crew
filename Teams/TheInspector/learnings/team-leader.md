# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

## Learnings

### Audit: 2026-11-29 (Run ID: run-20261129-101347)

**Grade: D** — 6 P1 findings (5 CVE + 1 spec-drift)

#### Cross-Specialist Patterns
- **Dependency audit always dominates P1 count** when no prior `npm audit` CI gate exists. Enable Dependabot + `npm audit` in CI immediately after first audit so it never happens again.
- **Performance and chaos specialists default to static mode** when services are offline. Always check service health before audit. Consider scheduling audits when services are known to be running (e.g., after a `docker compose up`).
- **Spec blindspot was the only non-CVE P1** — the traceability enforcer only checks `Plans/*/requirements.md`, not `Specifications/`. This created 79 "phantom" uncovered requirements that are actually in-scope for a different domain (platform/ not Source/). Future audits: check whether spec scope annotations have been added before flagging coverage gaps.

#### Cross-Reference Map Findings
- Express version gap (4.22.1 → 4.22.3) is the **single highest-leverage fix**: resolves DEP-004 (auth bypass) and DEP-006 (body-parser DoS) across all 3 workspaces with one command.
- vitest + tinypool are always co-located — updating vitest resolves both DEP-001 and DEP-002 atomically.
- Route bypass (QO-003) + missing validation (Perf-02) + concurrent state race (Chaos-01) share the same root cause: no service layer. One refactor closes 3 findings.

#### Grading Notes
- Config thresholds: A(0P1,3P2) · B(0P1,8P2) · C(2P1,15P2) · D(any worse). With 6 P1 findings grade is D.
- Quality oracle grade (C) was overridden by dependency auditor's 5 P1 CVEs → final grade D.
- Quality oracle's standalone P1 (traceability blindspot) is a process issue, not a vulnerability — weight it differently in future grade discussions.

#### Positive baseline for future comparisons
- Plan-level spec coverage: 100% (FR-WF-001..013, FR-dependency-*)
- Zero hardcoded secrets
- Zero console.log in production
- All catch blocks log with context
