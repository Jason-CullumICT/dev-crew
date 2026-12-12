# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

---

## 2026-12-12 — First Audit Run

### Grading Edge Cases

- **F grade requires BOTH conditions simultaneously**: an exploitable auth bypass AND a critical domain failure. In this audit, DEP-001 (proxy-addr IP spoofing, CVSS 9.1) + QO-001 (search route not wired → 404) satisfied both. Neither alone would have triggered F.
- **Dependency P1s inflate the count significantly.** 3 of 4 P1 findings came from dependency-auditor (CVEs). Quality-oracle contributed 1 P1 (spec/code gap). This means the grade can be dominated by CVE age rather than code quality — weight accordingly when communicating results.

### Specialist Coordination

- **performance-profiler and chaos-monkey always require healthy services.** Both were skipped in this audit (backend unreachable). The scoping phase should explicitly check health endpoints *before* dispatching those specialists, and report clearly that dynamic results are absent rather than implying completeness.
- **quality-oracle and dependency-auditor are always static and can run in parallel immediately.** No health check needed.

### Cross-Reference Map

- Tracking root causes that map to multiple findings dramatically simplifies the fix plan. In this audit, 5 root causes covered 14 of 29 findings. Build the cross-ref map *after* all specialist reports are in, not during dispatch.
- Findings that share a fix command should be grouped — e.g., `npm audit fix` in a single workspace resolves multiple CVEs at once.

### Escalation

- Three findings triggered TheGuardians escalation: DEP-001 (auth bypass), DEP-002 (RCE), DEP-011 (sensitive data in logs). The escalation pattern from team-leader.md worked correctly: no PR was open, so the console escalation path printed.
- DEP-012 (Vitest path traversal) was P3 but is covered by the same fix as the P1 DEP-002 (upgrade vitest). Calling this out explicitly in the cross-ref map avoids duplicate fix work.

### Report Generation

- The 16-section HTML report is heavyweight but provides complete traceability from grade → finding → fix. All sections must be present even when empty (Sections 12 and 14 were empty this run — latency baselines not available, no fixed findings).
- The `bug-backlog-2026-12-12.json` JSON format with separate `escalations` array worked well for downstream routing to TheGuardians vs TheFixer.

### Traceability Enforcer Blind Spot

- The enforcer picks the **most recently modified** plan by default. `dependency-linking/requirements.md` was not checked automatically, allowing FR-dependency-search to pass the traceability gate silently despite the route not being wired. Future scoping must note this and either run with `--plan dependency-linking` explicitly or recommend the CI fix (QO-003).

### Repo Structure Notes

- Two separate apps in this repo: `Source/` (workflow engine) and `portal/` (dev workflow platform). Spec coverage numbers look alarming (0% for FR-001–069) until you understand the portal/ scoping. Always document this context clearly in Section 4 (Scope & Environment).
- `platform/orchestrator` is infrastructure — PIPELINE AGENTS MUST NOT TOUCH IT. It has its own CVE exposure (gRPC, body-parser, proxy-addr) but fixes must go through solo session or TheFixer with explicit scope.
