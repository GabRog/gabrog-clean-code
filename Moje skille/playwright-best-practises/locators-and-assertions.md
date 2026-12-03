# Locators and assertions
1. Locators in page/component, at the top of the class. No locators in specs, all interaction via methods, private (protected only for existing child classes).
1. Locators are private by default and used only inside their page or component class.
1. A locator that a test asserts on is exposed as a public getter. Do not expose locators that are only interacted with.
3. In tests, an exposed locator may be passed only to `expect()`. Never call `click`, `fill`, `check` or any other action on it. Interactions go through page object methods.
1. Page objects and components contain no assertions. Assertions live only in tests.
1. Assert with web-first matchers on the exposed locator. Never read a value first and compare it (`isVisible()`, `textContent()`, `inputValue()`). 

	```ts
	class LoginPage {
	constructor(readonly page: Page) {}

	get welcomeMessage(): Locator {
		return this.page.getByText('Welcome');
	}

	private get submitButton(): Locator {
		return this.page.getByRole('button', { name: 'Submit' });
	}

	async logIn(user: Credentials): Promise<void> {
		await this.fillCredentials(user);
		await this.submitButton.click();
	}
	}

	test('User can log in with valid credentials', async ({ loginPage }) => {
	await loginPage.logIn(validUser);

	await expect(loginPage.welcomeMessage).toBeVisible();
	});
	```

1. Choose locators in this order and use the first one that uniquely identifies the element:
   1. `getByRole` with `name` (add `exact: true` when names overlap)
   2. `getByLabel` for form fields
   3. `getByPlaceholder` when there is no label
   4. `getByText` for non-interactive content
   5. `getByAltText` and `getByTitle` for images and titled elements
   6. `getByTestId` only when none of the above is stable: dynamic content, icon-only controls, or text that changes with locale
   
   The test id attribute is `data-testid`. Do not add or change test ids in the application code.
   Never fall back to CSS or XPath. If no option above works, stop and report it instead of working around it.

	```ts
	// Good
	get submitButton(): Locator {
	return this.page.getByRole('button', { name: 'Submit' });
	}
	// Avoid (evaluated too early)
	submitButton = this.page.getByRole('button', { name: 'Submit' });
	```

