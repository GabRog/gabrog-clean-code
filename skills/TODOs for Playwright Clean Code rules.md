This is a file for human only, skip it when using skills. 

**What's missing, and what Claude can't guess**

- File naming (`login.page.ts` vs `LoginPage.ts`) and where tests, fixtures and helpers live
- How to import the custom `test` (so Claude doesn't import from `@playwright/test` directly)
- Auth handling (storage state, login fixture)
- How to run tests and which env/base URL to use
- Your locator policy, if it differs from the default (e.g., `getByTestId` first)

**To validate:** pick 2-3 realistic tasks (add a page object, write a test for a new flow) and run Claude Code once without the skill and once with it. Whatever it already does right, you can cut.

Want me to draft a trimmed version of the skill based on this?