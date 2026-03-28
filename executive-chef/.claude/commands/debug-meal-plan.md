# /debug-meal-plan — Trace a Meal Plan

**Purpose:** Trace a meal plan through the full system — from creation request to calendar display — identifying where failures or unexpected behavior occur.

**When to use:** A meal plan isn't generating correctly, displays wrong data, or a contributor wants to understand the meal planning pipeline.

## Steps

1. **Identify the scenario.** Ask the contributor:
   - Is this a new meal plan or editing an existing one?
   - What family size and dietary restrictions are involved?
   - What's the expected behavior vs. what's actually happening?

2. **Trace the backend path.** Follow the request through:
   - `backend/src/routes/` — Which route handles meal plan CRUD?
   - `backend/src/controllers/` — What controller processes it?
   - `backend/src/services/` — What business logic transforms the data?
   - Database — What tables are read/written? (meal_plans, recipes, inventory)

3. **Check the AI path (if applicable).** If the meal plan uses AI suggestions:
   - `backend/src/services/llama4Service` — Is the AI endpoint responding?
   - Token limits (2048 max) — Is the prompt too large?
   - Fallback behavior — What happens when AI is unavailable?

4. **Trace the frontend path.** Follow the data to the screen:
   - Which screen renders the meal plan calendar?
   - What state management holds the data? (Redux store, local state)
   - Are there loading/error states handling edge cases?

5. **Check data integrity.** Verify:
   - Recipe references resolve to real seed data
   - Nutrition calculations match USDA reference values
   - Family dietary restrictions are correctly applied as filters

## Output

Provide the contributor with:
- A step-by-step trace of the meal plan flow
- The specific point where the issue occurs (if debugging)
- Suggested fix or investigation path
- Any related test files that cover this flow
