# Seed Data Guide

All seed data in Executive Chef uses synthetic content with USDA-referenced nutrition values.

---

## Current Seed Inventory

| Data Type | Count | Source File |
|-----------|-------|-------------|
| Recipes | 40 | `backend/database/seed.sql` |
| Food Items | 42 | `backend/database/seed.sql` |
| Tags | 50 | `backend/database/seed.sql` |
| Nutrition Data | Seeded | `backend/database/seed_nutrition_complete.sql` |

### Recipe Breakdown
- **25 basics:** Common family meals across cuisines
- **15 culturally diverse:** Heritage-representative recipes from multiple traditions

### Seeding Commands

```bash
# Load seed data (from backend/)
npm run seed:staging

# Or manually:
psql $DATABASE_URL < database/seed.sql
psql $DATABASE_URL < database/seed_nutrition_complete.sql
```

---

## Verification Process

Nutrition values should be spot-checked against USDA FoodData Central:
- URL: https://fdc.nal.usda.gov/
- Acceptable variance: within 5% of USDA reference
- Priority items: allergens, calorie counts, macronutrients

### Known Issues
- Nutrition seed data loaded but USDA spot-check not yet completed
- Lux + Geordi verification session pending

---

## Creating Test Data

When contributing, all test families must be synthetic:

**Example synthetic family:**
```
Family: The Riverside Family
Members:
  - Alex (Table Keeper, adult, vegetarian)
  - Jordan (Table Planner, adult, no restrictions)
  - Sam (Learner, age 10, nut allergy)
  - Pat (Member, adult, celiac)
```

**Rules:**
- Use fictional names
- Include realistic dietary restrictions
- Include at least one under-13 member when testing COPPA flows
- Never use real people's dietary information
- Treat allergies and restrictions with the seriousness they deserve in real life
