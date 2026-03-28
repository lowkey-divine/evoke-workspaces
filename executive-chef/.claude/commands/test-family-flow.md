# /test-family-flow — End-to-End Family Flow

**Purpose:** Walk through the complete family lifecycle: account creation, family setup, member profiles, dietary configuration, and meal plan generation.

**When to use:** Testing the core user journey, verifying that the full flow works for a synthetic test family, or onboarding yourself to understand the product.

## Steps

1. **Create a synthetic test family.** Use realistic but fictional data:
   - Family name, 2-4 members with different roles (Table Keeper, Planner, Member, Learner)
   - At least one member with dietary restrictions (e.g., nut allergy, vegetarian)
   - At least one under-13 member (to test COPPA flows)
   - Include a heritage recipe intent if testing that system

2. **Walk the registration flow.**
   - Account creation → email verification → family setup
   - Verify JWT token issuance (RS256 in production)
   - Check that rate limiters don't block legitimate registration

3. **Set up family profiles.**
   - Add each member with their role and capabilities
   - Configure dietary restrictions and allergies
   - If under-13 member: verify VPC (Verifiable Parental Consent) flow triggers
   - Check that the 48-capability system assigns correctly by role

4. **Generate a meal plan.**
   - Create a weekly meal plan for the family
   - Verify dietary restrictions are respected (no allergens in any meal)
   - Check that nutrition data displays correctly (calories hidden for under-13 if SSCShowCalories is off)
   - Verify recipe suggestions match family size

5. **Test edge cases.**
   - What happens with a single-person family?
   - What happens when all recipes are filtered out by restrictions?
   - What happens when the AI service is unavailable? (fallback behavior)
   - What happens during grief mode? (reduced notifications, system steps back)

## Output

A flow report documenting:
- Each step completed with pass/fail status
- Screenshots or screen descriptions for key moments
- Any friction points, confusing UX, or broken flows
- Suggestions for improvement (logged to `work-log/`)
