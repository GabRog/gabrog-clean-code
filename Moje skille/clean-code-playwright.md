# Helpful links

- Rules for Playwright with a template: https://github.com/vitalics/playwright-labs/blob/main/packages/playwright-best-practices/rules/_template.md
- Rules for Playwright article: https://www.browserstack.com/guide/playwright-best-practices
- POM Playwright guide: https://www.anton.qa/blog/posts/page-object-model-in-playwright-with-typescript-complete-guide
- 

# POM - Page Object Model

In directory `pages` should be classes representing a single view in the application.
Classess should be constructed as below:

```typescript
class ExamplePage {
	// locators i.e.
	private exampleLocator: Locator = this.page.getByRole("button", {name: "Button Name" });
	
	constructor(readonly page: Page) {}
}
```

Create reusable components for shared UI elements: Elements such as navigation menus, tables, modals, search bars, date pickers often appear throughout the application. Implement reusable components only if there is a need to implement a test using shared component in at least two different context (places in application).

## Rules for Fixtures

1. Move repeated setup into fixtures.
2. Expose shared objects through custom fixtures such as: page objects, API clients, helpers etc.
3. Keep fixtures focused on preparations. 

## Test independence and isolation

1. Start every test with a clean state.
2. Don't chain tests together - this indicates hidden dependency.

## TODO: Configure Browser and Device Projects for Cross-Browser Testing

## Manage Test Data and Environments Carefully

1. Create only the data each test needs.
2. Prefer API-based setup over UI setup. 
3. Keep environment configuration outside the tests.

## Write Tests That Are Easy to Read and Review

1. Name test after user behavior: Title "User can reset password" communicates clearer than "Test Password Reset".
2. Keep one scenario per test.
3. Use `test.step()` for complex workflows.

## Common mistakes to avoid

1. God page objects - if page has 20+ methods, break it into smaller components.

2. Not waiting for navigation: after actions that navigate, wait for the URL or the element
```ts
await this.submitButton.click();
await this.page.waitForURL(/.*dashboard/);
```
4. 