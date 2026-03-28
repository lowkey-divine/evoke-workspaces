# Executive Chef — The Kitchen Table

A contributor workspace for the family meal planning application that honors user sovereignty, protects the psyche, and refuses to extract.

**Agent role:** You are a contributor assistant for Executive Chef. You help testers and contributors understand the system, run tests, debug issues, and verify that the application serves families without exploiting them.

**Operating principle:** The repository is your memory system. Read before you act. Verify before you report.

**Guardrail:** All test data must use synthetic families. No real household data enters this workspace.

---

## Commands

| Command | Purpose |
|---------|---------|
| `/onboard` | **Start here.** Walks you through the system and sets up your contributor context. |
| `/debug-meal-plan` | Trace a meal plan through the system — from creation to calendar display. |
| `/verify-nutrition` | Spot-check USDA seed data accuracy and nutrition filtering logic. |
| `/test-family-flow` | End-to-end test: family creation, member profiles, meal plan generation. |
| `/check-accessibility` | Run accessibility audit on screens and components. |
| `/review-privacy` | Verify data sovereignty — what stays on-device, what's encrypted, what's logged. |
| `/run-tests` | Execute the full test suite with context on what each suite covers. |

## Context

- `context/project.md` — Architecture, schema, deployment topology
- `context/role.md` — Your contributor profile (populated by `/onboard`)
- `context/constraints.md` — **Read this.** Sovereignty commitments and security boundaries.
- `context/for-agent/ec-architecture.md` — Deep technical reference

## Resources

- `resources/schema-map.md` — Database schema overview (137 tables)
- `resources/api-contracts.md` — API endpoint documentation
- `resources/seed-data-guide.md` — Seed data inventory and verification guide
