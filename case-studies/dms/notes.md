# DMS case study: working notes

Page: https://tiffanytykuo.webflow.io/work/benq-dms. Plan and earlier facts: `portfolio-spec.md` sections 8, 9, and 11.

## Owner's answers to spec section 11 (Dec 5, 2026)

1. **Test participants:** 3 FAEs. All 3 completed all three tasks.
2. **Where the override vs. add-on confusion came up:** task 2 (redeploy to newly added devices) or task 3 (change a setting in a policy and redeploy it). Owner isn't sure which.
3. **Shopping-cart idea:** nobody's single idea; it came out of group discussions. Decided on real user scenarios the PM described: type 1 settings usually stay the same, type 2 settings need periodic updates, so the team designed different mechanisms to fit each.
4. **IA changes vs. the old DMS:**
   - Dashboard with stats at a glance was promoted to the homepage.
   - Settings that were scattered were integrated into Policy.
   - App management and firmware management were separated, for clarity and version control.
5. **Scoping:** the PM scoped the project. The owner and the other UX designer gave feedback and helped the PM prioritize features.
   (Spec Q5, the owner's part in the design system, is answered in `DS_DECK_PHASE1.md` slide 14.)

## Open

- [ASK] Two setting types: decided before the usability test (from PM scenarios, answer 3) or after it (spec 8.4 says the split was the change that came out of testing)? Possibly both: the types existed, and testing showed how they relate wasn't clear.
