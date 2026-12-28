The backend service at `http://localhost:3001` is not reachable. Per my operating instructions, the red-teamer requires a **live running instance** and cannot proceed with static substitution.

---

## 🔴 Red Teamer: Cannot Proceed — Target Services Offline

**Status:** `ABORTED — target unreachable`

**Reason:**
```
curl -sf http://localhost:3001/ → connection refused
Backend not running — red-teamer cannot proceed
```

The red-teamer is a **dynamic-only** exploitation agent. It executes active exploit chains (SQL injection, state manipulation, IDOR, authentication bypass) against live HTTP endpoints. Without a running backend, there are no endpoints to probe and no responses to validate — static analysis is out of scope and would duplicate the pen-tester's work.

**Prerequisites to unblock this run:**

1. **Start the ephemeral test environment:**
   ```bash
   docker compose -f docker-compose.test.yml up -d
   ```
2. **Verify both targets are healthy:**
   ```bash
   curl -sf http://localhost:3001/   # Backend
   curl -sf http://localhost:5173/   # Frontend
   ```
3. **Confirm the attack surface map has PEN-ID findings:**
   ```bash
   grep -c "^### PEN-" Teams/TheGuardians/artifacts/attack-surface-map.md
   ```
4. **Re-dispatch the red-teamer** once all checks pass.

**Configured targets (from `security.config.yml`):**
| Target | URL | Status |
|--------|-----|--------|
| backend | `http://localhost:3001` | ❌ Offline |
| frontend | `http://localhost:5173` | (not checked) |

**Defined objectives** (will be attempted when services are live):
- Bypass work item state machine to reach an invalid status
- Access or modify a soft-deleted work item via direct ID reference
- Submit a malformed assessment verdict that bypasses routing logic
- Enumerate all work items without pagination limit enforcement

No dashboard metrics are reported and no artifacts are written, as no exploitation was attempted.
