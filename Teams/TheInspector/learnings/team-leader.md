# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

## Learnings

## 2026-12-31 — First audit run

### Synthesis workflow
- Read quality-oracle-report.md and dependency-auditor-report.md from the repo root; learnings/ and findings/ from Teams/TheInspector/
- Performance-profiler and chaos-monkey produce no reports when services are offline — just note them as skipped
- Escalate any "auth bypass" or "injection" finding to TheGuardians before assigning the TheFixer update task as a separate backlog item

### Grading nuance
- Grading thresholds in inspector.config.yml are applied to the full finding set (all specialists, all scopes)
- When P1 count exceeds the C threshold (>2), formal grade is D — but document if P1s are supply-chain in infrastructure vs. Source/ application code
- Two out-of-scope infrastructure P1s + one application P1 = grade C (applied) with clear rationale
- Always call out the path to the next grade tier in the report

### Dependency auditor output
- The dependency-auditor writes its summary to Teams/TheInspector/findings/AUDIT_SUMMARY.md (not a *-report.md at root)
- The root dependency-auditor-report.md is the agent's terminal summary (brief); the full detail is AUDIT_SUMMARY.md
- Both files should be read for complete context

### Escalation (no PR path)
- No open PR → use printf escalation path
- Escalate both auth bypass AND injection-class findings (qs prototype pollution qualifies as "injection" per config.escalation.security_triggers)
- For the TheFixer backlog, track the qs update separately as DA-004-UPDATE so the update task survives independent of TheGuardians timeline

### Output files
- Root inspector-report.md: markdown synthesis with embedded JSON bug backlog (the primary human-readable deliverable)
- Teams/TheInspector/findings/audit-{date}-{grade}.html: full 16-section HTML report
- Teams/TheInspector/findings/bug-backlog-{date}.json: machine-readable backlog for TheFixer

### Cross-reference map (Section 8)
- Group findings by shared root cause, not by specialist
- Three natural groups emerged: (A) dependency management, (B) service layer discipline, (C) spec document hygiene
- The cross-ref map is the most actionable section for teams — always build it
