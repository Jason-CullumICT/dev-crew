# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

## Learnings

### 2026-12-24 — First Audit Run

**Grading with dependency auditor:** When dependency-auditor runs and finds many critical CVEs, the overall grade is dominated by CVE count, not spec quality. Quality-oracle may grade B on its own while the combined grade is D. Always combine finding counts from all specialists before assigning the final grade.

**Dev-toolchain CVEs vs runtime CVEs:** Many critical CVEs (tinypool, vite, vitest) are in devDependencies — not production runtime risks. When presenting P1 findings, distinguish between runtime-exploitable (proxy-addr, handlebars, cross-spawn) and dev-toolchain-only (tinypool, vite, vitest). Both are P1 by CVE severity, but runtime ones block deployment; toolchain ones block CI merge.

**Static-only audit limitations:** With services offline, performance-profiler and chaos-monkey are skipped entirely. The HTML report must clearly communicate this gap in §4 (Scope) and §12 (Latency Baselines). Don't estimate latency numbers — leave them blank and flag them as untested.

**Escalation block — no PR path:** When no open PR exists (or repo is not on GitHub), the shell escalation block prints to stdout. This is normal for branch-based CI runs. The printed output is sufficient to notify the human operator.

**Cross-reference map value:** The cross-reference map (§8) proved high-value: "run npm update across all 6 projects" resolves 100+ findings in one operation. Always look for single-fix root causes that resolve multiple finding IDs.

**First audit baseline:** When no prior audit exists, all findings are "NEW" and there is no trend data. The trend section should project the expected grade trajectory after remediation phases, not just say "no data."

**inspector.config.yml grading thresholds:** The config grading table uses max_p1/max_p2/min_spec_coverage. Grade D applies when P1 count exceeds C's max_p1 of 2. Grade F requires "exploitable auth bypass + critical domain failure" — with no auth system in this app, F does not apply regardless of CVE count.

**Report filename convention:** The HTML report filename includes the grade: `audit-{date}-{grade}.html`. Bug backlog is `bug-backlog-{date}.json`. Both go in `Teams/TheInspector/findings/`.

**Specialist report format for synthesis:** The quality-oracle provides structured JSON at the end of its markdown report. The dependency-auditor provides a JSON metrics block. Extract these blocks first — they make finding counts reliable and prevent miscounting from free-text parsing.
