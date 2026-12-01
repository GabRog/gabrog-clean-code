1. Locators should be defined in page or component. 
2. They should be placed at the very top of the class.
3. Locators should not be used in specs and tests directly. There should be methods that encapsulate interaction with elements. Locators and getters for them should be private, might be proctected only if there were existing child classes that need to use them.
4. Prefer semantic and accessibility-based locators, resilient selectors.
	1. `getByTestId` (if agreed with developers, for dynamic or icon-only controls)
	2. `getByRole` (with name, proper options i.e. `exact` if needed)
	3. `getByLabel` (for form fields users also recognize)
	4. `getByText`
	5. `getByPlaceholder`
	6. identification by stable data attributes and accessible names.
5. Use chaining and filtering to identify the locator if needed to narrow down the search to a particular part of the page.
6. Prefer user-facing attributes to XPath or CSS selectors.
7. Use getters for locators - they are resolved when accessed, not when the class is instantiated
8. Never use long absolute XPath, positional indexes, and selectors tied to CSS styling classes that change during redesigns.

```ts
// Good
get submitButton(): Locator {
  return this.page.getByRole('button', { name: 'Submit' });
}
// Avoid (evaluated too early)
submitButton = this.page.getByRole('button', { name: 'Submit' });
```
