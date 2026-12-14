# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

## Learnings

### 2026-12-14 — First Audit Run

**Specialist availability pattern:**
- quality-oracle and dependency-auditor are always static — they ran cleanly with no service dependency.
- performance-profiler and chaos-monkey require live services. Backend was offline on this run. Plan for a follow-up dynamic run once services are started.

**Grade threshold mapping (from inspector.config.yml):**
- A: 0 P1s, ≤3 P2s, ≥80% spec coverage
- B: 0 P1s, ≤8 P2s, ≥60% spec coverage
- C: ≤2 P1s, ≤15 P2s, ≥40% spec coverage
- D: >2 P1s (regardless of P2 count)
- 6 critical CVEs → Grade D. Dependency vulnerabilities dominate the grade.

**Dependency auditor output format:**
- The dependency-auditor-report.md starts with a preamble line ("Perfect! Now let me create...") that is not part of the structured report — skip it in synthesis.
- DEP-00x IDs must be assigned by the team leader during synthesis; the dependency auditor uses descriptive names, not numbered IDs in its report.

**Escalation routing:**
- `injection` trigger fires on: "AST injection", "code injection", "command injection", "prototype pollution" language in dependency vuln descriptions.
- Three packages triggered in this run: handlebars, protobufjs, cross-spawn.
- No PR was open on this branch — used terminal escalation output path (not gh pr comment).

**Spec coverage nuance:**
- The traceability enforcer shows 100% but only covers FR-WF-001–013 (13 FRs).
- Broad spec inventory includes dev-workflow-platform.md which defines 87 FRs for a different product — these inflate the apparent gap to 75%.
- Always report both numbers: enforcer-scope coverage AND broad coverage, with explanation.
- The ghost spec (dev-workflow-platform.md) is the main source of broad-coverage distortion.

**Cross-reference map construction:**
- Group by root cause, not by finding ID. The dependency cluster (DEP-001–DEP-008) all share "stale lock files / unpinned dependencies" as root cause.
- Traceability enforcer scope (QO-002 + QO-008) share "enforcer too narrow" as root cause.
- Ghost spec (QO-001 + QO-007) share "stale specification file" as root cause.

**Report file naming:**
- HTML: `Teams/TheInspector/findings/audit-{date}-{grade}.html`
- JSON: `Teams/TheInspector/findings/bug-backlog-{date}.json`
- Summary: `inspector-report.md` at repo root
