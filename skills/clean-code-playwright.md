These links are provided for human only, do not use them, start from section "POM - Page Object Model".
# Helpful links
- Rules for Playwright with a template: https://github.com/vitalics/playwright-labs/blob/main/packages/playwright-best-practices/rules/_template.md
- Rules for Playwright article: https://www.browserstack.com/guide/playwright-best-practices
- POM Playwright guide: https://www.anton.qa/blog/posts/page-object-model-in-playwright-with-typescript-complete-guide
# POM - Page Object Model

In directory `pages` should be classes representing a single view in the application.
The convention for naming pages: LoginPage.ts, SettingsPage.ts with parent class BasePage.ts
Classes should be constructed as below:

```typescript
class ExamplePage {
	// locators i.e.
	private exampleLocator: Locator = this.page.getByRole("button", {name: "Button Name" });
	
	constructor(readonly page: Page) {}
	...
}
```

Directories:
- `/fixtures` contains fixtures named: LoginFixtures.ts, SettingsFixtures.ts.
- `/helpers` contains helpers names: LoginHelper.ts, SettingsHelper.ts
## Manage Test Data and Environments Carefully

1. Prefer API-based setup over UI setup // TODO add which API clients or helpers exist and where.
2. Keep environment configuration outside the tests, in .env file in the project main directory.

## Write Tests That Are Easy to Read and Review

1. Name test after user behavior: Title "User can reset password" communicates clearer than "Test Password Reset".
2. Use `test.step()` for complex workflows (consider starting from more than 3 actions that can be logically grouped together).

## Common mistakes to avoid

God page objects - if page has 20+ methods, break it into smaller components.

## No workarounds: tests must fail honestly

1. If the application does not behave correctly, the test fails. Never change a test to hide, skip, or work around a defect.
2. Do not add any of the following to make a test pass:
   - `try`/`catch` that swallows or ignores an error, or `.catch(() => {})`
   - `waitForTimeout` or any fixed sleep
   - `force: true` on actions
   - retries or `test.retry` added to hide flakiness
   - `test.skip`, `test.fixme` or `test.fail` to silence a failing test
   - conditional logic that handles an unexpected state (`if (await element.isVisible())`)
   - weakened assertions (loosened matchers, removed assertions, a broader locator, `.first()` to dodge a strict-mode violation)
   - changing expected values to match wrong behavior
3. When a test fails, find the cause. If the cause is a defect in the application, leave the test failing and report the defect. If the cause is a defect in the test (wrong locator, wrong expectation, missing setup), fix that cause.
4. If a fix needs a workaround, stop. Do not apply it. Describe the problem and the options to the person instead.
5. A test marked `test.fixme` is allowed only when the person asks for it, with a link to the defect in the title.