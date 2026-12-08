# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

## Learnings

### 2026-12-08 — First Full Audit Run

**Synthesis process:**
- Collected reports from quality-oracle (8 findings: 0 P1, 5 P2, 3 P3) and dependency-auditor (13 findings: 3 P1, 6 P2, 4 P3)
- performance-profiler and chaos-monkey were skipped (services offline) — always check service availability in scoping phase and note the gap prominently in the report
- First audit: no prior baseline, so all findings are NEW; Trend section says "First audit — no baseline"

**Grade calculation:**
- Use grading config in inspector.config.yml strictly
- C requires max_p1 ≤ 2 and min_spec_coverage ≥ 40%
- With 3 P1 CVEs and 12% enforced coverage → Grade D (not C)
- Quality oracle gave itself C because it only saw its own findings; team leader must recalculate with ALL specialists' P1/P2 counts combined

**Escalation logic:**
- Trigger escalation for: access control bypass, open redirect, arbitrary code execution, file read vulnerabilities
- Dev-only CVEs (vitest) still escalate — they affect CI/CD pipelines and developer workstations
- Use printf escalation path when no PR/REPO available; always include the branch and audit ID

**Cross-reference map (Section 8) is high value:**
- Multiple findings often share a root cause → one fix closes several
- Key cross-refs this run: vitest upgrade (closes DEP-002 + DEP-003), react-router upgrade (closes DEP-010 + DEP-013), enforcer fix (closes QO-001 + QO-008), portal delta fix (closes QO-003 + QO-004 + QO-005)
- Always build this map before writing recommendations — it simplifies the action list significantly

**Spec coverage trap:**
- The traceability enforcer's single-plan limitation means the reported coverage (12%) is itself unreliable
- Do not use the enforcer's output as the authoritative coverage number until QO-001 is fixed
- Note this caveat prominently in Section 11 and Section 4

**Output files:**
- HTML report: `Teams/TheInspector/findings/audit-{date}-{grade}.html` (all 16 sections)
- Bug backlog JSON: `Teams/TheInspector/findings/bug-backlog-{date}.json`
- Summary: `inspector-report.md` in repo root (quick reference for other agents)

**Pipeline dashboard:**
- Call `tools/pipeline-update.sh --action init` before synthesis starts to get a RUN_ID
- Call `--action complete` after all files are written

**When services are offline:**
- Mark performance-profiler and chaos-monkey as "Skipped" in Section 6 with opacity reduction
- Leave Section 12 (Latency Baselines) with a "not available" card rather than omitting it
- Recommend re-running with services live in the recommendations section
