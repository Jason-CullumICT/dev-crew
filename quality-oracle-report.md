---

## Quality Oracle — Full Audit Complete

**Overall Grade: D** (2 P1 findings; 27.8% spec coverage vs. 80% threshold for grade A)

---

### Spec Coverage: 27.8%
| Spec source | FRs defined | FRs traced in source | Coverage |
|---|---|---|---|
| `Specifications/dev-workflow-platform.md` | 69 (FR-001–FR-069) | 0 | **0%** |
| `Plans/self-judging-workflow/requirements.md` | 13 (FR-WF-001–013) | 13 | 100% ✅ |
| `Plans/dependency-linking/requirements.md` | 15 (FR-dependency-*) | 14 | 93% |
| **Total** | **97** | **27** | **27.8%** |

---

### Findings

#### 🔴 P1 — QO-001: 69 Main-Spec FRs Have No Source Implementation
`Specifications/dev-workflow-platform.md` defines the entire FR-001–FR-069 requirement set for a SQLite-backed platform (feature-requests, bug-reports, dev cycles, pipelines). The codebase implements a completely different domain — an in-memory workflow engine — and **zero** source files contain any `// Verifies: FR-001`…`FR-069` comment. The spec and the codebase describe fundamentally different systems.

**Action**: Decide whether the main spec is superseded (archive it, write a replacement spec for the actual system) or genuinely unimplemented backlog (put it on the roadmap). Either way resolves the drift.

#### 🔴 P1 — QO-002: Traceability Enforcer Blindspot — Never Scans `Specifications/`
`tools/traceability-enforcer.py` only checks the most recently modified `Plans/*/requirements.md`. It prints "TRACEABILITY PASSED" while ignoring the 69 FRs in the canonical spec directory that CLAUDE.md calls "the most critical documents." The verification gate is giving false confidence.

**Action**: Extend the enforcer to scan `Specifications/` for `FR-\d+` IDs and cross-check them against source, using the `specs.dir` key already present in `inspector.config.yml`.

#### 🟠 P2 — QO-003: FR-dependency-dispatch-gating Behavioral Deviation
The spec says blocked items should transition to `pending_dependencies` status. The implementation returns a `400` error and leaves the item in `approved`. The `pending_dependencies` value is not in the `WorkItemStatus` enum. The `// Verifies:` comment is attached to code that doesn't match the acceptance criteria.

#### 🟠 P2 — QO-004: FR-dependency-seed Unimplemented and Untraced
No `seed.ts` exists in `Source/`. Zero `// Verifies: FR-dependency-seed` references. The traceability enforcer doesn't catch this because it's checking the wrong plan file.

#### 🟠 P2 — QO-005: OpenTelemetry Tracing Absent (Architecture Rule Violation)
CLAUDE.md mandates OTel tracing as an **architecture rule**. `FR-WF-013` requires trace/span IDs in logs and W3C `traceparent` propagation. No `@opentelemetry/*` packages exist in any `package.json`. Metrics ✅ and structured logging ✅ are present, but the tracing half is entirely missing.

#### 🟡 P3 — QO-006: Dependency Plan Paths Reference `portal/` — Actual Code in `Source/`
`Plans/dependency-linking/requirements.md` acceptance criteria target `portal/Backend/src/services/dependencyService.ts` etc. The real files are in `Source/Backend/src/services/dependency.ts`. Structural acceptance criteria can't be verified against the wrong paths.

#### 🟡 P3 — QO-007: Layout, StatusBadge, PriorityBadge, TypeBadge Have No Tests
Four production components (all modified in the last 14 days) have zero test files. They cover FR-WF-009, FR-WF-010, FR-WF-011. FR-032 requires frontend test coverage with traceability.

#### 🟡 P3 — QO-008: Two `eslint-disable react-hooks/exhaustive-deps` in Production Hooks
`useWorkItems.ts:63` and `DependencyPicker.tsx:82` suppress the deps lint rule without documentation. Risk of stale-closure bugs during future refactors.

#### 🟡 P3 — QO-009: `api-contracts.md` Cites Non-Existent FR-070–FR-085 IDs
The contracts doc references `FR-070 through FR-085` which exist in no spec or plan. The dependency feature uses `FR-dependency-*` naming. Stale doc.

---

Learnings written to `Teams/TheInspector/learnings/quality-oracle.md`.
