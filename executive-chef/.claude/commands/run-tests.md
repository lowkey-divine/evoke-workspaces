# /run-tests — Execute Test Suites

**Purpose:** Run the full test suite with context on what each suite covers and what the results mean.

**When to use:** After making changes, before submitting contributions, or to verify system health.

## Steps

1. **Check environment.** Verify the contributor has:
   - Node.js installed (check version)
   - Dependencies installed (`npm install` in both root and `backend/`)
   - PostgreSQL accessible (for integration tests)
   - Redis accessible (for rate limiter tests)

2. **Run backend tests.**
   ```bash
   cd /Users/europa/Code/executive-chefv2/backend
   npm run test
   ```
   Expected: 132 passing, 17 skipped.

   What these cover:
   - Authentication and JWT validation
   - Route handlers and middleware
   - Encryption/decryption utilities
   - Rate limiter behavior (including fail-closed)
   - COPPA age verification
   - Nutrition filtering (31 Polaris tests)

3. **Run frontend tests.**
   ```bash
   cd /Users/europa/Code/executive-chefv2
   npm run test:unit
   ```
   Expected: 196 tests.

   What these cover:
   - Component rendering
   - Navigation flows
   - State management (Redux, Zustand)
   - Utility functions

4. **Run security tests (if applicable).**
   ```bash
   cd /Users/europa/Code/executive-chefv2/backend
   npm run test:security
   ```
   What these cover:
   - JWT hardening verification
   - Encryption configuration
   - Rate limiter fail-closed behavior

5. **Run accessibility tests (if applicable).**
   ```bash
   cd /Users/europa/Code/executive-chefv2
   npm run test:a11y
   ```

6. **Interpret results.** For any failures:
   - Read the test name and assertion message
   - Check if the failure is in the code you changed or pre-existing
   - If pre-existing: note it in `work-log/` but don't feel responsible for fixing it
   - If your change caused it: investigate and fix before contributing

## Output

A test summary with:
- Pass/fail counts for each suite
- Any new failures introduced (vs. pre-existing skips)
- Coverage gaps noticed during the run
- Notes on flaky or environment-dependent tests
