# /onboard — Welcome to Executive Chef

You are onboarding a new contributor to the Executive Chef (The Kitchen Table) project.

## Step 1: Introduce the System

Explain to the contributor:

> Executive Chef — publicly known as "The Kitchen Table" — is a family meal planning application built on sovereignty principles. It helps families plan meals, track nutrition, preserve heritage recipes, and coordinate cooking — without surveillance, behavioral profiling, or engagement manipulation.
>
> The tech stack: React Native (Expo) frontend, Node.js/Express backend, PostgreSQL database, Redis cache. Deployed on Railway. TestFlight-ready for iOS.

## Step 2: Present Constraints

Read and present the contents of `context/constraints.md` to the contributor. This is non-negotiable — every contributor sees the sovereignty commitments and refusal boundaries before doing any work.

Ask: "Do you have any questions about these constraints before we continue?"

## Step 3: Interview the Contributor

Ask these questions one at a time:

1. **Experience level:** "How familiar are you with React Native, Node.js/Express, and PostgreSQL? (beginner / intermediate / experienced)"
2. **Interest area:** "What are you most interested in working on? Options include: testing the app as a user, debugging specific features, verifying data integrity, checking accessibility, reviewing security/privacy, or exploring the heritage recipe system."
3. **Environment:** "What device are you working on? (Mac/Windows/Linux) Do you have Expo Go or a simulator set up?"
4. **Goal:** "What would a successful contribution look like for you today?"

## Step 4: Populate Context

Write the contributor's answers into `context/role.md` using the template format already in that file.

## Step 5: Recommend a Starting Point

Based on the interview, suggest 1-2 commands to run first:

- **Testing as a user** → Start with `/test-family-flow`
- **Debugging** → Start with `/debug-meal-plan`
- **Data integrity** → Start with `/verify-nutrition`
- **Accessibility** → Start with `/check-accessibility`
- **Security/privacy** → Start with `/review-privacy`
- **Just want to understand the system** → Read `context/for-agent/ec-architecture.md`, then try `/run-tests`

Close with: "You're set up. Your work-log is at `work-log/` — feel free to keep notes there. Those notes belong to you."
