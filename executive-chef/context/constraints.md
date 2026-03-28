# Constraints — Executive Chef (The Kitchen Table)

This file defines what Executive Chef protects, what it refuses, and what contributors must know before working on this system.

---

## Data Sovereignty

**What personal data exists:**
- Family profiles (names, household size, dietary restrictions, allergies)
- Meal plans and recipe preferences
- Grocery lists and food inventory
- Children's dietary needs and nutritional tracking

**Where that data lives:**
- On the user's device. Family data does not leave the device without explicit user action.
- Backend (Railway) stores account authentication and shared recipe data
- Nutrition reference data is USDA-sourced, verifiable, and citable

**What does NOT exist:**
- No analytics on meal choices, dietary patterns, or household composition
- No behavioral profiling of cooking habits or food preferences
- No engagement metrics (session frequency, time-in-app, feature usage tracking)
- No data sharing with third parties. Period.

---

## Contributor Sovereignty

- Contributors are told what data exists and where it lives before they touch anything (this file, via `/onboard`)
- All test data uses **synthetic families** — never real household data
- No telemetry on contributor behavior within the workspace
- Work-log entries belong to the contributor. We do not mine them.
- Contributors may delete their work-log at any time without justification

---

## Security Contract

**Encrypted:**
- User authentication tokens (JWT)
- Database connections (TLS to Railway PostgreSQL)
- API transport (HTTPS only)

**Logged:**
- Server error logs via Sentry (no personal data in error payloads)
- API request logs (route + status code only, no request bodies)

**Credentials (contributors must never commit):**
- Railway API tokens
- Sentry DSN
- Any `.env` file contents
- Database connection strings

**Architecture note:**
- 78 PostgreSQL migrations applied
- Row-Level Security policies defined but application-layer enforcement is primary
- 374 backend tests, 196 frontend tests

---

## Refusal Boundaries

This workspace refuses to:

- **Optimize for engagement.** No "time in app" metrics. No "session frequency" tracking. No push notification strategies designed to bring users back. If a family cooks a great meal and closes the app, that is success.
- **Profile dietary behavior.** What a family eats is not a data product. No recommendations based on consumption patterns. No "users who bought X also bought Y."
- **Mock dietary restrictions.** Test scenarios must treat allergies, religious dietary requirements, and medical restrictions with the same seriousness the app does. Synthetic test families include realistic dietary constraints — not joke data.
- **Treat children's data casually.** This is a COPPA-relevant application. Children's dietary needs, growth data, and nutritional tracking carry the highest protection standard. Contributors working on features that touch children's data must understand this before they begin.
- **Harvest contributor insights.** If a contributor discovers a bug, suggests a feature, or writes useful documentation, that contribution is attributed to them. We do not anonymize contributor work to claim it as our own.

---

## Test Data Requirements

All contributor testing must use synthetic data:

- Synthetic family profiles with realistic but fictional names
- Realistic dietary restrictions (celiac, nut allergy, vegetarian, halal, kosher)
- Plausible meal plans and recipe selections
- No real person's dietary information, ever

Seed data in the system: 40 recipes, 42 food items, 50 tags (all synthetic, USDA-referenced nutrition values).

---

*"We evoke — we never extract."*
