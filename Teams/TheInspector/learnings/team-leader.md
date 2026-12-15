# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

## Learnings

### 2026-12-15 — First Audit Run

1. **Services offline → 2 of 4 specialists skipped.** Chaos-monkey and performance-profiler both require live services. When both backend (`localhost:3001`) and frontend (`localhost:5173`) are down, only quality-oracle and dependency-auditor produce data. Document this explicitly in the scope section so stakeholders know latency and chaos data are absent.

2. **Dependency auditor surfaces the most P1 findings.** 5 of 8 P1 findings came from CVEs. Always run dependency-auditor first (it is always static-mode capable) so CVE escalation routing can happen in parallel with other specialist work.

3. **Spec coverage is dominated by a superseded spec.** The 69-FR `Specifications/dev-workflow-platform.md` dragged effective coverage from ~88% (active specs) to ~26%. When calculating grade and coverage, check for superseded/archived specs before reporting the effective number. Flag any spec with 0% coverage and no implementation evidence as potentially superseded.

4. **Traceability gate is not a reliable proxy for quality.** The enforcer reporting PASSED while actual coverage is 26% is a critical trust failure. In future runs, cross-check the enforcer verdict against direct FR counts in Specifications/ — do not trust gate output alone.

5. **Security escalation block is prose-only when no PR/repo context.** The bash escalation block (`gh pr comment`) returns nothing if not in a PR context. In that case, emit the printf fallback and prominently label findings `[ESCALATE → TheGuardians]` in both the HTML report and inspector-report.md.

6. **Cross-reference map is highest value in multi-specialist audits.** Two root causes (spec governance, CVE scanning gap) each span 3+ findings. Surfacing these in Section 8 gives TheFixer and the solo-session a 3-for-1 fix opportunity. Always build the cross-ref map before writing recommendations.

7. **Grade thresholds from config:** A=0P1/3P2/80%cov, B=0P1/8P2/60%cov, C=2P1/15P2/40%cov, D=anything worse. 8 P1s and 26% coverage → D without ambiguity.

8. **Report output convention:** HTML to `Teams/TheInspector/findings/audit-{date}-{grade}.html`, JSON backlog to `Teams/TheInspector/findings/bug-backlog-{date}.json`, summary to `inspector-report.md` in repo root.
