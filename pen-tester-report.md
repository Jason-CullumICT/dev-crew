## Attack Surface Map Complete

The white-box static analysis is done. Here's the summary of what was found and written to `Teams/TheGuardians/artifacts/attack-surface-map.md`:

---

### Findings Summary (15 total)

| Severity | Count | Key Findings |
|----------|-------|--------------|
| **Critical** | 2 | No auth on any endpoint; Intake webhooks have zero HMAC verification |
| **High** | 4 | Fast-track override bypasses assessment pod; unbounded pagination dump; intake enum injection; soft-deleted blocker DoS |
| **Medium** | 6 | Sequential predictable DocId; negative page parameter data leak; no input size limits; unauthenticated `/metrics`; unbounded assessment records; post-approval type manipulation |
| **Low** | 3 | NeedsClarification → Rejected logic flaw; cascade dispatch bypass; error message state machine disclosure |

---

### Top Attack Chains (for red-teamer)

**Chain A — Full Takeover:** No auth → `GET /api/work-items?limit=999999` → entire dataset in one request.

**Chain B — Instant Approval Bypass:** `POST /api/work-items/{id}/route` with `{"overrideRoute":"fast-track"}` skips the entire assessment pod and places any item directly into `Approved` state.

**Chain C — Fake Webhook Injection:** `POST /api/intake/zendesk` with arbitrary `type`/`priority` strings — no HMAC check, no enum validation.

**Chain D — Dispatch Gate DoS:** Add dependency → soft-delete the blocker → target item is permanently blocked from dispatch with no recovery path.

**Chain E — Cascade Dispatch Manipulation:** Fast-track fake blocker → add as dependency → PATCH target type → reject blocker → cascade auto-dispatches target to manipulated team.

The attack surface map is structured for direct red-team consumption — each finding includes concrete `curl` commands and expected outcomes.
