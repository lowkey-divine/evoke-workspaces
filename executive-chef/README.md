# Executive Chef Workspace — The Kitchen Table

A contributor workspace for [Executive Chef](https://github.com/erinstanley358/executive-chefv2), a family meal planning application built on sovereignty principles.

---

## Quick Start

1. Clone this workspace
2. Run `/onboard` — it will walk you through the system in about 15 minutes
3. Start contributing with the recommended commands

## What This App Does

The Kitchen Table helps families plan meals, track nutrition, preserve heritage recipes, and coordinate cooking. It does this without surveillance, behavioral profiling, or engagement manipulation.

- **React Native** (Expo) frontend — iOS, Android, Web
- **Node.js/Express** backend — 20+ API route groups
- **PostgreSQL** database — 137 tables, 89 migrations
- **TestFlight-ready** — build #11 deployed

## What This App Refuses To Do

- Track what families eat for any purpose other than their own planning
- Optimize for engagement, session frequency, or time-in-app
- Profile dietary behavior or sell recommendations
- Treat children's data casually (COPPA-compliant, 28 VPC-protected routes)

Read the full constraints: [context/constraints.md](./context/constraints.md)

## Available Commands

| Command | What It Does |
|---------|-------------|
| `/onboard` | **Start here.** System introduction and contributor setup. |
| `/debug-meal-plan` | Trace a meal plan through the full stack. |
| `/verify-nutrition` | Spot-check USDA seed data accuracy. |
| `/test-family-flow` | End-to-end: family creation through meal planning. |
| `/check-accessibility` | Audit screens for accessibility compliance. |
| `/review-privacy` | Verify data sovereignty commitments in code. |
| `/run-tests` | Execute test suites with context. |

## Resources

- [Schema Map](./resources/schema-map.md) — Database overview (137 tables)
- [API Contracts](./resources/api-contracts.md) — Endpoint documentation
- [Seed Data Guide](./resources/seed-data-guide.md) — Test data inventory
- [Deep Architecture](./context/for-agent/ec-architecture.md) — Full technical reference

---

## Attribution

Built by [Evoked](https://evoked.dev). Workspace pattern inspired by [DaxxSec/cognitropy-lab](https://github.com/DaxxSec/cognitropy-lab).

*"We evoke — we never extract."*
