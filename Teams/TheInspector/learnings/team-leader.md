# Team Leader Learnings

_Persistent learnings for the team leader agent. Updated after each audit run._

## Learnings

## 2026-12-17 — First audit run

- **Dependency auditor drives overall grade** — with 1,801 transitive deps across 6 packages, the dependency scan alone can produce 4 P1s even when application code quality is high (97% spec coverage, 0 domain P1s). Always evaluate grade holistically.
- **Dev deps still count as P1** — cross-spawn and handlebars are dev-only, but their CVSS scores (8.1) and CWEs (CWE-78) classify them P1 under the grading config. Annotate reports with production-vs-dev risk context.
- **Services were offline** — performance-profiler and chaos-monkey did not run. The synthesis phase must note deferred specialists and their resume conditions explicitly in the report.
- **First audit = no trend data** — Sections 5, 7, 14 all produced "first audit" placeholders. Expect content there from the second run.
- **Cross-reference map reduces remediation effort** — grouping DEP-002, DEP-004, DEP-011, DEP-012, DEP-014 under "portal/Backend staleness" shows a single `npm update` resolves 5 finding groups. Always build the cross-ref map before writing recommendations.
- **Escalation path worked** — No PR was open, so the printf escalation path fired correctly. Confirm PR exists before next synthesis to use the GH comment path instead.
- **Config regex needs fixing** — inspector.config.yml traceability regex `FR-\d+` does not match the actual codebase patterns `FR-WF-\d+` / `FR-dependency-\w+`. Fix before next audit or static coverage scans will show false zeros.
