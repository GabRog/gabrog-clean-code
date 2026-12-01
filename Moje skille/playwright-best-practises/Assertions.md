1. Always use web-first assertions, don't use manual assertions.

```ts
// Bad
expect(await page.getByText('welcome').isVisible()).toBe(true);
```

```ts
// Good
await expect(page.getByText('welcome')).toBeVisible();
```

2. Avoid using non-retrying assertions - use auto-retrying instead.
3. Don't add assertions in page objects (usually) - assertions belong in tests. Page objects encapsulate interactions.

// TODO - where they should be placed if they are more complicated and need to use locators from inside the class? 
loginPage.assertions.ts - it's more Functional Page Model