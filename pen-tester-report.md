## Attack Surface Map Complete

The white-box static analysis is done. Here's the summary of what was found:

---

### 📊 Findings: 12 total (1 Critical, 4 High, 5 Medium, 2 Low)

**Artifact written to:** `Teams/TheGuardians/artifacts/attack-surface-map.md`

---

### Critical
| ID | Title |
|----|-------|
| **PEN-001** | Complete Absence of Authentication & Authorization — zero auth middleware on all routes |

### High
| ID | Title |
|----|-------|
| **PEN-002** | No max pagination limit — `?limit=9999999` dumps entire dataset |
| **PEN-003** | Unauthenticated `overrideRoute: "fast-track"` — bypasses full assessment pod |
| **PEN-004** | Intake webhooks accept unvalidated enum values — invalid `type`/`priority` stored |
| **PEN-005** | No HMAC/secret validation on intake endpoints — anonymous work item injection |

### Medium
| ID | Title |
|----|-------|
| **PEN-006** | Soft-deleted blocker causes permanent dispatch deadlock on dependents |
| **PEN-007** | NaN injection via `?limit=abc` — silently returns `data: []` and `totalPages: NaN` |
| **PEN-008** | No CORS policy — cross-origin API reads/mutations possible |
| **PEN-009** | Race window during routing transient state allows concurrent `/approve` bypass |
| **PEN-010** | Prometheus `/metrics` endpoint publicly exposed with operational labels |

### Low
| ID | Title |
|----|-------|
| **PEN-011** | PATCH allows adding `blockedBy` to completed/failed items (no status guard) |
| **PEN-012** | `NeedsClarification` silently collapses to `Rejected` — combined with PEN-003 enables full bypass chain |

---

### 🔗 Highest-Impact Exploit Chain (all 4 red-team objectives)
`POST /api/intake/zendesk` (no auth, no enum validation) → `POST /:id/route?overrideRoute=fast-track` (assessment bypass) → `POST /:id/dispatch` (immediate dispatch) → `GET /api/work-items?limit=9999999` (full enumeration). **Zero credentials required.**
