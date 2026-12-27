# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

## Learnings

### 2026-12-27 — First audit run

**Grading mechanics:**
- With 7 P1 findings (threshold C=max 2, D=anything worse), grade lands at D even though several P1s are dev/build-time only. The grading config does not distinguish prod vs dev P1s — apply the thresholds as written.
- Dependency auditor's self-grade (B-) differs from the cross-specialist composite grade (D) because the composite accounts for QO-001 (spec 0% coverage fails the 40% minimum for C).

**Services offline pattern:**
- When both backend and frontend are offline, performance-profiler and chaos-monkey cannot run. Document this clearly in Section 4 (Scope). The HTML report should still include their sections with "services offline" notes and config-defined static concerns, so operators know what to expect when services are restored.

**Traceability blind spot:**
- The enforcer config (`inspector.config.yml` `specs.patterns.traceability`) is set to `FR-\d+` — this is the same regex as the enforcer itself. QO-003 found this blindspot. The team leader should flag when config and enforcer regex agree but would miss non-numeric FR IDs in the codebase.

**Escalation routing:**
- 4 of 7 P1 findings triggered the `injection` security escalation trigger from `config.escalation.security_triggers`. Always check each P1 finding description for the trigger keywords before routing — don't assume DEP findings are automatically TheFixer only.

**Cross-reference grouping:**
- DEP-007 (vitest) appeared in two cross-ref groups simultaneously (injection-class CVEs AND outdated build toolchain). This is correct — a single vitest upgrade resolves both the injection CVE and the tinypool prototype pollution finding. Record it in both groups but note the deduplication.

**Specialist self-grades vs composite grade:**
- quality-oracle reported C, dependency-auditor reported B-. The composite grade (D) is lower because: (a) P1 count across both specialists combined (7) exceeds C threshold (max 2), and (b) primary spec coverage (0%) is below all grade thresholds. Always compute composite from totals, not from averaging specialist self-grades.

**Report file naming:**
- Config pattern is `audit-{date}-{grade}.html`. Use lowercase date format `YYYY-MM-DD`. Findings dir: `Teams/TheInspector/findings/`.

**First-audit baseline note:**
- When no prior audit exists, all findings are NEW. Section 7 (Re-verification) and Section 14 (Fixed) will be empty. Section 5 (Trend) should say "First audit — no baseline." Always note in the report that the grade establishes the baseline for future comparison.
