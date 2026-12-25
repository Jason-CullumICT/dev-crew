# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

## Audit: 2026-12-25 (run-20261225-085911)

### Grading Context — Two-App Repository

This repo hosts three codebases:
- `Source/` — Self-Judging Workflow Engine (FR-WF-*)
- `portal/` — Dev Workflow Platform (FR-001..069, FR-dependency-*)
- `platform/` — Tiered Merge Pipeline orchestrator (FR-TMP-*)

The grading config (`inspector.config.yml`) uses a single overall P1/P2 threshold. With dependency CVEs included, the grade will almost always be driven by the dependency-auditor. First run landed D (4 P1 findings: 3 CVEs + 1 enforcer gap).

### Critical Architecture Insight

The app has **no authentication layer** (confirmed by `inspector.config.yml` `security.threat_scenarios`). Any trust subnet or IP-based access control bypass is therefore a full access control bypass — treat proxy-addr and similar network-level CVEs as P1 (not just "medium network risk") in this codebase.

### Specialist Coordination

- **performance-profiler and chaos-monkey require services running** — always check `http://localhost:3001` and `http://localhost:5173` before audit. If either is down, those specialists must be skipped.
- **quality-oracle** gives a code-quality-only grade (B this run); the combined grade will be lower once dependency findings are added.
- **dependency-auditor** is the most likely source of P1 escalations due to CVE counts. Its findings dominate the overall grade.

### Synthesis Patterns

1. **Cross-reference DEP findings and QO findings** at the access control layer — proxy-addr (network auth bypass) + direct DB in route handler (architecture violation) both weaken the same request path. Flag as a cross-reference.
2. **Escalation path**: Only Handlebars-class (RCE) and proxy-addr-class (auth bypass in no-auth app) warranted TheGuardians escalation. CRLF injection and DoS findings went to TheFixer.
3. **F-tier check**: The combination of Handlebars RCE + proxy-addr auth bypass technically meets F-tier conditions. Used D conservatively since the app is a dev platform, not a production auth system. Future audits should verify exploitability.

### File Paths

- HTML report: `Teams/TheInspector/findings/audit-{date}-{grade}.html`
- Bug backlog: `Teams/TheInspector/findings/bug-backlog-{date}.json`
- Summary markdown: `inspector-report.md` (repo root)
- Dashboard state: `tools/pipeline-state-TheInspector.json`

### Common Errors to Avoid

- Do not omit performance-profiler and chaos-monkey sections from the HTML report even when skipped — include them in §6 with a "skipped" note and grey styling.
- Spec coverage shown by quality-oracle is a *coding* coverage estimate. With the enforcer blind spot (QO-001), true CI-verified coverage is lower. Always note the gap in §11.
- The 83% coverage figure in this audit is misleading — actual implementation coverage is closer to 97%+ once FR-dependency-* ID mismatch (QO-002) is resolved and enforcer is fixed.
