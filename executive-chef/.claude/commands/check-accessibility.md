# /check-accessibility — Accessibility Audit

**Purpose:** Audit screens and components for accessibility compliance. Accessibility is architecture, not an add-on.

**When to use:** When reviewing UI changes, before releases, or as a focused audit of specific screen groups.

## Steps

1. **Identify scope.** Ask the contributor:
   - Full audit or specific screens?
   - If specific: which screen group? (consent, cultural, coordination, capabilities, meal planning)

2. **Check TouchableOpacity usage.** Known issue: 2,133 raw `TouchableOpacity` instances that may lack accessibility labels.
   - Search for `TouchableOpacity` without `accessibilityLabel` or `accessibilityRole`
   - Prioritize: consent screens (COPPA), navigation elements, action buttons
   - Each interactive element needs: label, role, and hint where behavior isn't obvious

3. **Verify screen reader navigation.**
   - Heading hierarchy: Does each screen use proper heading levels (h1 → h2 → h3)?
   - Focus order: Does tab navigation follow visual layout?
   - Dynamic content: Are loading states, errors, and updates announced?
   - Heritage system: Are grief-aware screens navigable without visual cues?

4. **Check color and contrast.**
   - Text contrast ratios (minimum 4.5:1 for normal text, 3:1 for large)
   - Information conveyed by color alone (dietary restriction indicators, status badges)
   - Theme system (`src/theme/`) — does it support high contrast?

5. **Test with VoiceOver/TalkBack.**
   - If contributor has iOS: test key flows with VoiceOver enabled
   - If contributor has Android: test with TalkBack
   - Document: Can a user complete family setup → meal plan using only screen reader?

6. **Run automated tests.**
   - `npm run test:a11y` — Automated accessibility test suite
   - Check `src/components/` for `accessibilityLabel` coverage

## Output

An accessibility report with:
- Issues found, sorted by severity (blocker / major / minor)
- Specific file:line references for each issue
- Suggested fixes with code examples
- Overall coverage assessment (percentage of interactive elements with proper labels)
