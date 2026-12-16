# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

## Learnings

## 2026-12-16 — First Audit Run

### Scoping
- Both services (backend:3001, frontend:5173) were offline. Always probe health endpoints before dispatching — performance-profiler and chaos-monkey cannot run in static-only mode. Set explicit expectation with the user when dynamic specialists are skipped.
- inspector.config.yml was present and complete. The `specs.dir` and `grading` keys were both used for synthesis; always read the config file first.

### Synthesis Patterns
- When quality-oracle returns a P1 for spec drift AND the traceability enforcer is flawed (QO-001 + QO-002), these are cross-referenced: fixing the enforcer without resolving the spec ambiguity will cause the CI gate to fail indefinitely. Document the dependency order explicitly.
- Dependency-auditor P1 CVEs with injection/RCE patterns (proxy-addr, protobufjs, handlebars, cross-spawn, tinypool, vitest) all qualify for `[ESCALATE → TheGuardians]` per config.escalation.security_triggers. Run the escalation block in the same synthesis step.
- Cross-reference map (§8) is highest-value for remediation planning: group CVEs by root package and show that a single `npm update` command fixes multiple finding IDs. Saves TheFixer from treating each CVE as an independent ticket.

### Grading
- Grade D was assigned at 8 P1 / 16 P2 / 27.8% spec coverage. Config thresholds clearly exceeded on all three dimensions simultaneously. No ambiguity.
- The F threshold ("exploitable auth bypass + critical domain failure") was considered but not applied — CVE-based supply chain vulnerabilities do not constitute application-layer auth bypass even at CVSS 9.1. Reserve F for coded auth bypasses in the application itself.

### Escalation
- No GitHub PR was open on this branch, so the escalation used the local printf fallback rather than `gh pr comment`. This is correct behavior per the spec. No action needed.

### Report Structure
- All 16 mandatory sections were included. §12 (Latency Baselines) and skipped specialist cards (§6) used explicit "not tested / services offline" language rather than omitting the section.
- The HTML report and JSON backlog were written to `Teams/TheInspector/findings/` per `config.report`. The summary `inspector-report.md` was written to the project root as requested by the parent session.
- JSON backlog separates `escalations` array from `p1_findings` — this matches the spec and allows automated routing tools to consume them independently.
