# Executive Chef — Deep Architecture Reference

This document provides detailed technical context for contributors who want to understand the system deeply.

---

## Psychological Design Architecture

Executive Chef is not just a meal planning app. It is a structured accompaniment system for families. The design principles are load-bearing, not decorative.

### Invisible Scaffolding
The app succeeds when the family credits themselves, not the technology. The system should feel like it disappears — families cook well and think "we did that," not "the app did that."

### Voice System
- **4 personality levels:** The app's voice adapts based on family comfort
- **6 family seasons:** The app recognizes lifecycle stages (new family, growing, established, etc.)
- **Pause-without-shame:** Users can step away without guilt language or re-engagement pressure
- **Canonical copy modules:** `shadowAwareCopy.ts`, `kitchenNarrative.ts`, `encouragement.ts`
- **Language rules:** Present not performative, companion not commander, periods not exclamation marks

### Grief Awareness
- 5 grief states: raw, waves, tender, honoring, complicated
- `ChildGriefCompanionScreen` for under-13 users
- System steps back during grief: reduced notifications, simplified interface
- Trauma-informed exit language: "Pause here" instead of "Go back"
- Mental health resources accessible but not pushed

### Banned Language
No diet culture, shame-based, or restriction-focused terms. This is audited. "Healthy eating" is reframed as nourishment. No streaks, scores, compliance language, or surveillance framing.

---

## Security Architecture

### JWT Hardening
- RS256 required in production (HS256 blocked, no silent fallback)
- Token binding: unique `jti` in every token
- Concurrent session limit: max 10 per user
- Apple authentication: `jwk-to-pem` mandatory for token verification

### Encryption
- AES-256-GCM for health data at rest
- Fields: conditions, allergies, medications, incidents, growth_notes
- Hash columns for encrypted field lookups
- Keys: `PII_ENCRYPTION_KEY` (32+ chars), `PII_HASH_SALT` (base64)
- pgcrypto extension in PostgreSQL

### Rate Limiting
All 7 limiters are fail-closed — if Redis is down, requests are DENIED, not allowed:
1. `apiRateLimiter` — General API
2. `loginAttemptLimiter` — Login attempts
3. `passwordResetLimiter` — Password resets
4. `tokenRefreshLimiter` — Token refresh
5. `uploadRateLimiter` — File uploads
6. `inviteCodeLimiter` — Invite generation
7. Additional per-route limiters as needed

### COPPA Compliance
- 28 VPC-protected routes
- 5 VPC methods: signed form, email+consent, KBA, video call, government ID
- `SSCShowCalories`: hides calorie data from under-13 profiles
- Age-gating middleware with sovereign wording (not patronizing)
- Consent audit log maintained for regulator access

### Known Architectural Gap
Migration 28 grants `BYPASSRLS` to the application service role. Row-Level Security policies exist but are not evaluated for application queries. Family isolation relies on application-layer checks (105+ controller checks across 52 controllers). This is documented, not critical, but is a genuine gap for a COPPA-bound application. (Flagged by Vigilia, Mar 15, 2026.)

---

## Heritage Recipe System

The most psychologically complex feature. Heritage recipes carry emotional weight — they connect families to ancestors, cultures, and identities.

### Ontology
- **9 Intents:** celebrate, remember, processing, just_recording, searching, received, creating, reclaiming, resisting
- **10 Complexity Pathways:** searching, unknown, erased, complicated, multicultural, adopted, diaspora, displaced, received, creating
- **8 Conflict Types:** historical, religious, political, generational, colonial, war, other, rather_not_say

### Design Rules
- Never assume a user's relationship to heritage is simple or positive
- "Rather not say" is always an option and is never penalized
- The "reclaiming" and "resisting" intents exist because some families' food histories involve forced assimilation
- Testing heritage features requires understanding that these are real emotional territories

---

## Capabilities System

48 capabilities across 4 dimensions, assigned by role:

| Dimension | Count | Examples |
|-----------|-------|---------|
| Access | 14 | View recipes, browse pantry, see meal calendar |
| Authority | 10 | Edit meal plan, manage invites, set dietary rules |
| Responsibility | 10 | Stock pantry, prepare meals, clean up |
| Participation | 14 | Rate recipes, suggest meals, share cooking notes |

### Roles
| Role | Description |
|------|-------------|
| Table Keeper | Full authority — manages the family's kitchen table |
| Table Planner | Plans meals and manages recipes |
| Table Member | Participates in meals and cooking |
| Learner | Under-13 member with age-appropriate capabilities |
| Guest | Temporary access for visitors |

---

## Deployment Topology

```
User Device (Expo)
  │
  ├── expo-secure-store (credentials)
  ├── Redux/Zustand (app state)
  └── Local storage (cached data)
        │
        │ HTTPS (TLS)
        │
Railway (Production)
  ├── Express API Server
  │     ├── JWT middleware (RS256)
  │     ├── Rate limiters (Redis, fail-closed)
  │     ├── COPPA age gate
  │     └── 20+ route groups
  ├── PostgreSQL 17
  │     ├── 137 tables, 89 migrations
  │     ├── AES-256-GCM encrypted fields
  │     └── pgcrypto extension
  ├── Redis
  │     └── Rate limiter state
  └── Sentry
        └── Error tracking (no PII in payloads)
```

---

## File Landmarks

When debugging, these are the files to reach for first:

| Need | File |
|------|------|
| Route definitions | `backend/src/routes/index.ts` |
| Auth middleware | `backend/src/middleware/auth.ts` |
| Rate limiters | `backend/src/middleware/rateLimiter.ts` |
| Encryption utils | `backend/src/utils/encryption.ts` |
| Migration status | `backend/database/migrations/` (89 files) |
| Voice/copy | `src/constants/shadowAwareCopy.ts`, `kitchenNarrative.ts` |
| Heritage screens | `src/screens/cultural/` |
| Capability logic | `backend/src/services/capabilityService.ts` |
| Nutrition filter | `backend/src/utils/nutritionFilter.ts` (31 Polaris tests) |
| Deployment procedure | `docs/operations/DEPLOYMENT_PROCEDURE.md` |
