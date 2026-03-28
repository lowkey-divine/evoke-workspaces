# /verify-nutrition — Spot-Check Nutrition Data

**Purpose:** Verify that seed nutrition data matches USDA reference values and that the nutrition filtering logic works correctly.

**When to use:** After seed data changes, when nutrition values look wrong, or as a periodic data integrity check.

## Steps

1. **Select sample items.** Pick 5-10 food items from the seed data (`backend/database/seed.sql`) across different categories:
   - At least 2 proteins
   - At least 2 vegetables
   - At least 1 grain
   - At least 1 dairy (if present)

2. **Cross-reference USDA.** For each item, verify:
   - Calorie count (within 5% of USDA FoodData Central)
   - Macronutrients (protein, carbs, fat)
   - Key micronutrients if stored (iron, calcium, vitamin C)
   - Serving size matches the USDA reference serving

3. **Test nutrition filtering.** Verify the `nutritionFilter` logic:
   - `sanitizeReasoning` — Does it strip extractive language from AI-generated nutrition text?
   - `filterNutritionForProfile` — Does it correctly hide calorie data for under-13 profiles (SSCShowCalories)?
   - Run the 31 Polaris unit tests: `npm run test -- --testPathPattern=nutritionFilter`

4. **Check dietary restriction filters.** Verify that:
   - Allergen flags (nut, dairy, gluten, shellfish) correctly exclude recipes
   - Religious dietary filters (halal, kosher) work as expected
   - Medical dietary restrictions (celiac, diabetes-friendly) apply correctly

5. **Document findings.** For any discrepancies:
   - Note the food item, expected value, actual value, and USDA source
   - Flag whether this is a seed data error or a calculation error
   - Record in `work-log/`

## Output

A nutrition verification report with:
- Items checked and their accuracy status
- Any discrepancies found with severity (cosmetic / functional / safety-critical)
- Test results from the nutritionFilter suite
- Recommendations for fixes if needed
