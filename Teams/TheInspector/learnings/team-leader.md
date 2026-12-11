# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

## Learnings

### 2026-12-11 — First full audit run (INSPECTOR-2026-12-11)

**Services were not running.** performance-profiler and chaos-monkey were skipped. Always check service health first; note in the report which specialists ran in static vs dynamic vs skipped mode. The spec coverage and dependency audits run cleanly static.

**Two independent requirement systems coexist in this codebase.** `Specifications/dev-workflow-platform.md` defines FR-000–069 (the product spec), and `Plans/dev-workflow-platform/requirements.md` defines FR-WF-001–013 (the work-item workflow). The traceability enforcer only checks Plans/. The resulting false-green gate is the most architecturally dangerous finding from the quality-oracle — flag it as P1 in every future audit until fixed.

**quality-oracle grades independently (D) while dependency-auditor grades F.** The combined grade takes the worst specialist grade. When a dependency audit returns F due to auth bypass CVEs, the overall grade is F regardless of quality-oracle results.

**Escalation path without a PR:** When `gh pr view` returns empty (no open PR on the branch), use the terminal escalation format, not the GitHub comment format. Print clearly to stdout so the operator sees it.

**Generating all three output files is mandatory:**
1. HTML report at `Teams/TheInspector/findings/audit-{date}-{grade}.html` (all 16 sections)
2. JSON backlog at `Teams/TheInspector/findings/bug-backlog-{date}.json`
3. `inspector-report.md` in the repo root (markdown synthesis for GitHub viewing)

**Cross-reference map (Section 8) is the most useful section for remediation.** Group findings by root cause, not by specialist. In this audit: "run npm audit --fix" closes 50+ of 57 findings; "extend traceability-enforcer.py" closes 4 spec-drift findings. These cross-refs are worth more than the individual finding descriptions.

**portal/Backend is a separate risk surface.** It has 62 vulnerabilities (5 critical) versus Source/Backend's 31 (3 critical). It was not in-scope for quality-oracle analysis. Flag it for a dedicated audit each time.

**Grade thresholds from inspector.config.yml:**
- F = exploitable auth bypass OR critical domain failure (both present here)
- D = any P1 findings
- C = ≤2 P1, ≤15 P2, ≥40% spec coverage
- B = 0 P1, ≤8 P2, ≥60% spec coverage
- A = 0 P1, ≤3 P2, ≥80% spec coverage

**Re-verification tracking starts with the second audit.** On the first audit, all findings are NEW. From the second audit onward, check the prior bug-backlog JSON and classify each finding as FIXED / STILL OPEN / REGRESSED / NEW.
