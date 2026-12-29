# Dependency Audit Remediation Plan

**Audit Date:** 2026-12-29  
**Status:** 🔴 CRITICAL - 18 CVEs require immediate action  
**Recommendation:** DO NOT DEPLOY TO PRODUCTION until P1 fixes applied

---

## Priority 1: CRITICAL (This Sprint - 5 hours)

### Must fix before any production deployment

#### 1. Frontend: vite & vitest
- **Files:** `Source/Frontend/package.json`
- **Current:** vite@^5.4.0, vitest@^2.0.5
- **Target:** vite@5.5.0+, vitest@2.1.2+
- **Effort:** 2-4 hours
- **Command:**
  ```bash
  cd Source/Frontend
  npm update vite vitest --save-dev
  npm test
  ```
- **Risk:** Code execution in dev environment and CI/CD
- **Testing:** Run full test suite with `npm test`

#### 2. Backend: proxy-addr (via Express/middleware)
- **Files:** `Source/Backend/package.json`
- **Current:** proxy-addr via Express transitive
- **Target:** proxy-addr@2.0.8+
- **Effort:** 1 hour
- **Command:**
  ```bash
  cd Source/Backend
  npm update proxy-addr
  ```
- **Risk:** IP spoofing authentication bypass (CRITICAL in this project)
- **Testing:** Run API tests that check request IP handling

#### 3. Backend: handlebars
- **Files:** `Source/Backend/package.json`
- **Current:** handlebars@<=4.7.9
- **Target:** handlebars@4.8.0+
- **Effort:** 1 hour
- **Command:**
  ```bash
  cd Source/Backend
  npm update handlebars
  ```
- **Risk:** JavaScript injection via template processing
- **Testing:** Run all backend tests

#### 4. Orchestrator: @grpc/grpc-js (pulls protobufjs)
- **Files:** `platform/orchestrator/package.json`
- **Current:** @grpc/grpc-js with protobufjs@<=7.6.5
- **Target:** @grpc/grpc-js@1.14.5+ (or latest)
- **Effort:** 1 hour
- **Command:**
  ```bash
  cd platform/orchestrator
  npm update @grpc/grpc-js
  ```
- **Risk:** Code injection in work item orchestration
- **Testing:** Test orchestrator startup and basic operations

---

## Priority 2: HIGH (This Month - 4 hours)

### Must fix before 2027-01-15

#### 5. Backend: body-parser, js-yaml
- **Files:** `Source/Backend/package.json`
- **Target:** Latest versions
- **Effort:** 1 hour
- **Command:**
  ```bash
  cd Source/Backend
  npm update body-parser js-yaml
  npm test
  ```

#### 6. Frontend: browserslist, form-data
- **Files:** `Source/Frontend/package.json`
- **Target:** Latest versions
- **Effort:** 1 hour
- **Command:**
  ```bash
  cd Source/Frontend
  npm update browserslist form-data
  ```

#### 7. Frontend: jsdom, react-router-dom
- **Files:** `Source/Frontend/package.json`
- **Target:** react-router-dom@7.x or 6.30.7+
- **Effort:** 2 hours (may require refactoring for 7.x)
- **Command:**
  ```bash
  cd Source/Frontend
  npm update jsdom
  npm update react-router-dom  # Test carefully; may need code changes
  npm test
  ```

#### 8. Backend: cross-spawn
- **Files:** `Source/Backend/package.json`
- **Target:** cross-spawn@7.1.1+
- **Effort:** 1 hour
- **Command:**
  ```bash
  cd Source/Backend
  npm update cross-spawn
  ```

#### 9. Orchestrator: path-to-regexp
- **Files:** `platform/orchestrator/package.json`
- **Target:** Latest version
- **Effort:** 1 hour
- **Command:**
  ```bash
  cd platform/orchestrator
  npm update path-to-regexp
  ```

---

## Priority 3: MEDIUM (Next Month - 2 days)

### Technical Debt & Outdated Versions

#### React Major Version Upgrade (18 → 19)
- **Effort:** 2 days
- **Command:**
  ```bash
  cd Source/Frontend
  npm update react react-dom --save
  # May require code changes for new API
  npm test
  ```
- **Testing:** Full browser testing required
- **Timeline:** Next quarter

#### React Router Major Version Upgrade (6 → 7)
- **Effort:** 3 days
- **Command:**
  ```bash
  cd Source/Frontend
  npm update react-router-dom --save
  # Likely requires significant refactoring
  npm test
  ```
- **Testing:** Full browser testing, check all routes
- **Timeline:** Next quarter

#### Pino Logging Library (8 → 10)
- **Effort:** 1 day
- **Command:**
  ```bash
  cd Source/Backend
  npm update pino --save
  npm test
  ```
- **Testing:** Check logging output format
- **Timeline:** Next sprint

---

## Execution Plan

### Phase 1: Patch Critical (Today - this sprint)
1. Create feature branch: `feature/dependency-audit-critical-patches`
2. Apply P1 fixes in order:
   - Frontend: vite + vitest
   - Backend: proxy-addr
   - Backend: handlebars
   - Orchestrator: @grpc/grpc-js
3. Run full test suite: `npm test --workspaces`
4. Create PR with test results
5. Code review (security + engineer)
6. Merge & deploy to staging
7. Smoke test staging environment
8. Deploy to production

### Phase 2: Patch High (This month)
1. Create new feature branch: `feature/dependency-audit-high-patches`
2. Apply P2 fixes incrementally:
   - Each fix gets commit message
   - Test after each major update
3. Run full test suite
4. Create PR
5. Code review
6. Merge & deploy

### Phase 3: Plan Upgrades (Next quarter)
1. Create design document for React 18→19 upgrade
2. Create design document for React Router 6→7 upgrade
3. Estimate effort with team
4. Schedule into next quarter sprint

---

## Testing Checklist

After each set of updates, verify:

### Backend Tests
- [ ] `npm test` passes in `Source/Backend`
- [ ] API start-up completes without errors
- [ ] Manual smoke test: `curl http://localhost:3001/health`
- [ ] Work item CRUD operations work
- [ ] No new console errors/warnings

### Frontend Tests
- [ ] `npm test` passes in `Source/Frontend`
- [ ] `npm run build` completes
- [ ] Dev server starts: `npm run dev`
- [ ] Manual smoke test: Browser can load app
- [ ] Routing works (click links, navigate)
- [ ] No new console errors/warnings

### Orchestrator Tests
- [ ] `npm install` completes without errors
- [ ] Orchestrator process can start
- [ ] No new error logs on startup

### Full System Tests
- [ ] All workspaces pass: `npm test --workspaces`
- [ ] No dependency conflicts
- [ ] No duplicate packages in tree

---

## Delegation & Tracking

### Recommended Assignments
- **Frontend (vite/vitest):** Frontend team
- **Backend (proxy-addr/handlebars/cross-spawn):** Backend team
- **Orchestrator (grpc/protobufjs):** Backend team
- **Coordination:** TheInspector tracks completion

### Progress Tracking
- Use PR labels: `security`, `cve-patch`, `high-priority`
- Each PR should reference this remediation plan
- Update findings directory as fixes are merged
- Post-remediation: Run full audit again to verify

---

## Escalations

### For TheGuardians
1. **proxy-addr (DEP-006)** - IP spoofing auth bypass
   - Review threat model impact
   - Confirm fix priority with security team
   
2. **vite/vitest/protobufjs (DEP-001/002/003)** - Code execution
   - Assess developer machine compromise risk
   - Recommend security baseline for dev environment
   
3. **handlebars (DEP-004)** - Template injection
   - Check if any user input flows to templates
   - Verify exploit path in this codebase

### For red-teamer
- Once patches are applied, verify non-exploitability of:
  - Handlebars template injection
  - cross-spawn command injection
  - path-to-regexp ReDoS

---

## Rollback Plan

If any update causes production issues:

1. **Identify** which package update caused the issue
2. **Revert** that specific package to previous version
3. **Document** the incompatibility in learnings
4. **File issue** with package maintainer if bug in new version
5. **Coordinate** with package owner for fix

Example:
```bash
npm install vite@5.4.0 --save-dev  # Downgrade if 5.5.0 breaks something
```

---

## Success Criteria

✅ Audit complete when:
- [ ] All P1 CVEs patched and tested
- [ ] All P2 CVEs patched and tested
- [ ] Full test suite passes
- [ ] Zero new CVE warnings in `npm audit`
- [ ] No new console errors introduced
- [ ] Staging deployment succeeds
- [ ] Production deployment succeeds
- [ ] Post-audit run shows improved vulnerability count

**Expected Outcome:** Reduce 127 CVEs → <10 (remaining P3/P4 technical debt)

---

## References

- **Full Audit Report:** `dependency-audit-2026-12-29.md`
- **Summary:** `audit-summary.json`
- **Backend Details:** `backend-audit.json`
- **Frontend Details:** `frontend-audit.json`
- **Orchestrator Details:** `orchestrator-audit.json`

