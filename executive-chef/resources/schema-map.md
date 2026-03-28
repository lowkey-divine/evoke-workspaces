# Database Schema Map

Executive Chef uses PostgreSQL 17 with 89 migrations and 137 tables. This document covers the core tables contributors interact with most.

---

## Core Tables

### Users & Authentication
| Table | Purpose |
|-------|---------|
| `users` | User accounts, email, OAuth providers |
| `sessions` | Active sessions (max 10 per user) |
| `consent_records` | COPPA VPC consent audit trail |
| `audit_logs` | Security audit events |

### Family Structure
| Table | Purpose |
|-------|---------|
| `families` | Family organizations |
| `profiles` | Family members with roles and capabilities |
| `capabilities` | 48-capability matrix (Access, Authority, Responsibility, Participation) |
| `family_invites` | Invite codes for joining families |
| `dining_groups` | Dining group management |

### Food & Recipes
| Table | Purpose |
|-------|---------|
| `recipes` | Recipe database (40 seeded) |
| `food_items` | Food item reference (42 seeded) |
| `tags` | Recipe/food tags (50 seeded) |
| `heritage_recipes` | Family heritage recipe preservation (41 columns) |
| `cooking_notes` | Session notes for recipes |

### Meal Planning
| Table | Purpose |
|-------|---------|
| `meal_plans` | Weekly meal plan calendars |
| `inventory` | Pantry items with expiration tracking |
| `batch_cooking` | Batch cooking session records |
| `nutrition_data` | Health and dietary tracking (encrypted) |

---

## Key Relationships

```
users ─── families (many-to-many via profiles)
  │
  ├── profiles ─── capabilities (one-to-many)
  │
  ├── meal_plans ─── recipes (many-to-many)
  │
  ├── heritage_recipes (belong to family)
  │
  └── inventory (belong to family)
```

---

## Encryption

Health-sensitive fields use AES-256-GCM encryption at rest:
- `nutrition_data.conditions`
- `nutrition_data.allergies`
- `nutrition_data.medications`
- `nutrition_data.incidents`
- `nutrition_data.growth_notes`

Hash columns exist alongside encrypted fields for searchable lookups.

---

## Heritage System Tables

The heritage recipe system has its own ontology:
- **9 intents:** celebrate, remember, processing, just_recording, searching, received, creating, reclaiming, resisting
- **10 complexity pathways:** searching, unknown, erased, complicated, multicultural, adopted, diaspora, displaced, received, creating
- **8 conflict types:** historical, religious, political, generational, colonial, war, other, rather_not_say

---

## Migration History

Migrations are numbered sequentially (001-089). Key ranges:

| Range | Focus |
|-------|-------|
| 001-030 | Core schema: users, families, profiles, recipes |
| 031-050 | Heritage system, capabilities, meal planning |
| 051-070 | COPPA compliance, encryption, audit logging |
| 071-089 | Refinements: dining groups, inventory, notifications, nutrition goals |

To check migration status: `npm run migrate:status` (from `backend/`)
