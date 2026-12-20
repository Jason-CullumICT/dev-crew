# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

## Learnings

### 2026-12-20 — First audit run

1. **Services offline in CI** — Backend (localhost:3001) and frontend (localhost:5173) were offline during the audit run. performance-profiler and chaos-monkey were both skipped. Future runs in CI environments should check service health upfront and either (a) start services as a pre-step, or (b) accept static-only mode and note the limitation prominently in the report.

2. **Dependency auditor dominates the grade** — With 6 P1 CVE findings from dependency-auditor vs 2 P1 from quality-oracle, dependency vulnerabilities pulled the grade from C to D on their own. Always run dependency-auditor — it's high signal, fast, and static (no services needed).

3. **Traceability enforcer blindspot is a recurring risk** — The enforcer only checks the most recently modified `Plans/**/requirements.md`. If `Specifications/` grows and no one updates the enforcer, the compliance gate gives false green indefinitely. Flag this in every audit until QO-002 is fixed.

4. **Cross-reference map adds remediation value** — Grouping DEP-001/DEP-002/DEP-003 under "dev tooling upgrade" let the report show that a single `npm install` command resolves 3 P1 findings. Build the cross-ref map before writing recommendations so the recommendations can reference fix counts accurately.

5. **Grade D does not mean F** — Even with 8 P1 findings, none represented exploitable domain-level auth bypass with confirmed critical domain failure (which is the F threshold). The proxy-addr IP spoofing (DEP-005) is concerning but the app has no auth layer by design. Apply the grading config precisely; don't round up to F without both conditions.

6. **Spec coverage number is misleading without both scopes** — Reporting "100% spec coverage" (enforcer scope) is accurate but dangerously misleading. Always report both: enforcer scope AND broad scope. The 14% broad figure is the honest signal.

7. **Escalation routing** — 5 of 6 dependency P1 findings matched security triggers (RCE, injection, auth bypass). All 5 were correctly routed to TheGuardians. The 6th (DEP-003 tinypool) was not escalated separately because it auto-resolves with the DEP-002 fix and is not independently exploitable without DEP-002.

8. **First audit baseline** — This audit is the baseline. The next audit (target 2027-01-20) will be the first with FIXED/REGRESSED/STILL OPEN classifications. If the Phase 1 patches are applied, expect DEP-001, DEP-002, DEP-003, DEP-005 to show as FIXED, pulling the grade up to C or B.
