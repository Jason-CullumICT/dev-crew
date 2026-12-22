# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

---

## Audit: 2026-12-22 (Grade D)

### Project Structure Discoveries

- **Source/ vs Specifications/ scope mismatch** — `Specifications/dev-workflow-platform.md` and `tiered-merge-pipeline.md` describe `portal/` and `platform/`, not `Source/`. Source/'s own spec coverage is 89%; the aggregate 22% is a measurement artifact. Always note this caveat in the report.
- **Traceability enforcer is broken** — `python3 tools/traceability-enforcer.py` auto-detects the wrong file when no `--plan` flag is given. The correct gate is `python3 tools/traceability-enforcer.py --plan self-judging-workflow`. This was a P1 finding — always specify the plan flag.
- **Services offline in CI** — backend (localhost:3001) and frontend (localhost:5173) are not reachable in this CI environment. performance-profiler and chaos-monkey are always skipped here; note this in §4 Scope and in the specialist cards.
- **Orchestrator has 52:1 transitive dependency ratio** — only 3 direct deps; 155 total. Highest supply-chain risk. Watch closely in future audits.

### Synthesis Lessons

- **Grade is D when P1 count > 2** (C threshold per config). With 9 P1 this audit, grade is unambiguously D.
- **CVE deduplication**: dependency-auditor reports per module (Backend, Frontend, Orchestrator) so the same CVE can appear in multiple modules. Count _packages_ for P1 (6 packages = 6 DEP findings), not module-CVE pairs (8), for the backlog.
- **Cross-reference map reduces remediation effort significantly**: the 3 root causes in this audit cover 26 of the 29 backlog items. Present these prominently.
- **Escalation trigger check**: look for "injection", "RCE", "access control bypass", "IP spoofing", "prototype pollution", "deserialization" keywords in dependency findings — all require TheGuardians routing.

### Process Improvements for Next Run

- After TheGuardians and TheFixer process this audit's findings, re-run TheInspector against the live environment to populate §12 latency baselines and §6 chaos-monkey/performance-profiler sections.
- Request that the traceability enforcer fix (QO-001) is merged before the next audit so coverage numbers are accurate.
- Add a "first audit / no baseline" check to the synthesis phase — when no prior `audit-*.html` exists in findings/, all findings are NEW and §14 Fixed Findings and §5 Trend both say "first audit".
