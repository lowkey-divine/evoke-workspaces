# Project Context — Executive Chef (The Kitchen Table)

## Architecture

```
┌─────────────────────────────────────┐
│  React Native (Expo SDK 54)         │
│  React Navigation v7                │
│  Redux Toolkit + Zustand            │
│  81 screens, 53 component dirs      │
├─────────────────────────────────────┤
│  Node.js + Express + TypeScript     │
│  20+ route groups, JWT auth (RS256) │
│  AES-256-GCM health data encryption │
│  Fail-closed rate limiters (Redis)  │
├─────────────────────────────────────┤
│  PostgreSQL 17 (Railway)            │
│  89 migrations, 137 tables          │
│  pgcrypto encryption at rest        │
│  RLS policies (app-layer enforced)  │
├─────────────────────────────────────┤
│  Railway (production hosting)       │
│  Sentry (error tracking)            │
│  TestFlight (iOS distribution)      │
└─────────────────────────────────────┘
```

## Source Repository

`/Users/europa/Code/executive-chefv2`

| Directory | Contents |
|-----------|----------|
| `backend/src/routes/` | 20+ Express route files |
| `backend/src/controllers/` | Request handlers |
| `backend/src/services/` | Business logic |
| `backend/src/middleware/` | Auth, rate limiting, age gate |
| `backend/database/migrations/` | 89 SQL migration files |
| `backend/database/seed.sql` | Food items + recipe seeds |
| `src/screens/` | 81 React Native screens |
| `src/components/` | 53 component directories |
| `src/navigation/` | React Navigation config |
| `docs/` | API reference, schema, voice spec, deployment |

## Key Systems

**Heritage Recipes:** 9 intents (celebrate, remember, processing, reclaiming...), 10 complexity pathways, 8 conflict types. Trauma-informed design with grief awareness.

**Capabilities:** 48 capabilities across 4 dimensions (Access, Authority, Responsibility, Participation). Role model: Table Keeper, Table Planner, Table Member, Learner, Guest.

**COPPA Compliance:** 28 VPC-protected routes, 5 verification methods, calorie hiding for under-13s, age-gated features with sovereign wording.

**AI Integration:** Llama4 (local/remote), optional feature for recipe suggestions and meal planning. 2048 token limit.

## Deployment

- **Production API:** `api-production-288e.up.railway.app`
- **Database:** PostgreSQL on Railway
- **Frontend:** TestFlight (iOS), Expo Go (development)
- **Build:** 11 TestFlight builds completed

## Seed Data (Current)

- 40 recipes (25 basics + 15 culturally diverse)
- 42 food items
- 50 tags
- Nutrition data: seeded but verification pending (USDA spot-check needed)

## Test Status

- Backend: 132 tests passing, 17 skipped
- Frontend: 196 tests
- E2E: Maestro tests for login, registration, logout, coordination
- Polaris code contribution (Mar 27): 31 unit tests for nutritionFilter
