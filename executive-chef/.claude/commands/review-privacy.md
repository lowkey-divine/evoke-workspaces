# /review-privacy — Data Sovereignty Verification

**Purpose:** Verify that the application's data handling matches its sovereignty commitments. What stays on-device? What's encrypted? What's logged? What's refused?

**When to use:** After changes to data flows, before releases, or when a contributor wants to verify the privacy architecture.

## Steps

1. **Verify on-device data boundaries.**
   - Check what data the frontend stores locally (`expo-secure-store`, AsyncStorage, Redux persist)
   - Verify that family composition and dietary data don't leave the device without explicit user action
   - Check network requests: are there any background syncs sending personal data?

2. **Audit encryption at rest.**
   - Health data fields must use AES-256-GCM: conditions, allergies, medications, incidents, growth notes
   - Check `backend/src/utils/encryption` — are encryption/decryption functions applied consistently?
   - Verify hash columns exist for encrypted field lookups
   - Check that PII_ENCRYPTION_KEY is not hardcoded anywhere

3. **Audit transport security.**
   - All API calls use HTTPS (no HTTP fallbacks)
   - JWT tokens use RS256 in production (not HS256)
   - Token binding: verify jti (unique token ID) is present
   - Session limits: max 10 concurrent sessions enforced

4. **Check rate limiters.**
   - All 7 rate limiters are fail-closed (deny on Redis error, not allow):
     - apiRateLimiter, loginAttemptLimiter, passwordResetLimiter
     - tokenRefreshLimiter, uploadRateLimiter, inviteCodeLimiter
   - Verify fail-closed behavior in code, not just documentation

5. **Verify COPPA compliance.**
   - 28 VPC-protected routes — are all still protected?
   - Age verification middleware: does it gate correctly?
   - SSCShowCalories: is calorie data hidden for under-13 profiles?
   - Consent audit log: are records being created for regulator access?

6. **Check for data leaks.**
   - Error payloads (Sentry): no personal data in error messages
   - API logs: route + status only, no request bodies
   - No analytics on meal choices, dietary patterns, or household composition
   - No third-party SDKs with data collection (review dependencies)

## Output

A privacy verification report with:
- Each sovereignty commitment: verified / gap found / unable to verify
- Specific code references for any gaps
- Severity assessment (critical for COPPA violations, high for encryption gaps)
- Recommendations for remediation
