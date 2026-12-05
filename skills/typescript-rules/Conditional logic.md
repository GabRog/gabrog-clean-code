## Replacing conditionals

1. Tests contain no conditional logic (`if`, `switch`, ternaries). A test follows one path. If a scenario needs two paths, write two tests. If two tests differ only by data - parametrize the test.
2. Page objects and components do not branch on a parameter to choose behavior. Write one method per path and let the test choose.
3. Use polymorphism (one interface, one class per variant) only when there are three or more variants and the same caller uses them through the same interface. With one or two variants, use separate functions.
4. A single flat condition is allowed. Nested conditions and `else if` chains are not. Replace them using rules 2 and 3.
5. Factories, and the one place that maps input to a variant, may contain the conditional.

```ts
class CheckoutPage {
  async payByCard(card: Card): Promise<void> {
    await this.fillCardDetails(card);
    await this.payButton.click();
  }

  async payByPayPal(account: PayPalAccount): Promise<void> {
    await this.logInToPayPal(account);
    await this.confirmPayPalPayment();
  }
}

test('User can pay by card', async ({ checkoutPage }) => {
  await checkoutPage.payByCard(validCard);

  await expect(checkoutPage.confirmation).toBeVisible();
});
```

Move decisions upstream
---

1. The caller decides, the callee executes. If a function branches on a parameter to choose what to do, the caller already knew the answer. Split the function so the caller picks the path.
2. No boolean or mode parameters that switch behavior (`save(user, sendEmail)`, `login(user, { rememberMe })`). Write one function per path.
3. No function inspects the state of the page to decide what to do next (`if (await dialog.isVisible())`). The test knows which state to expect and calls the matching method.
4. A function that returns a value only for the caller to branch on is a signal the decision belongs in the caller's design. Return the data and let the caller use it.
5. Factories, and the single place that maps external input to a variant, may contain the conditional. Everything downstream of them must not.

```ts
// Bad
async function login(user: Credentials, rememberMe: boolean): Promise<void> {
  await this.fillCredentials(user);
  if (rememberMe) {
    await this.rememberMeCheckbox.check();
  }
  await this.submitButton.click();
}
```

```ts
// Good
class LoginPage {
  async logIn(user: Credentials): Promise<void> {
    await this.fillCredentials(user);
    await this.submitButton.click();
  }

  async logInWithPersistentSession(user: Credentials): Promise<void> {
    await this.fillCredentials(user);
    await this.rememberMeCheckbox.check();
    await this.submitButton.click();
  }
}

test('User stays logged in after choosing remember me', async ({ loginPage }) => {
  await loginPage.logInWithPersistentSession(validUser);

  await expect(loginPage.page).toHaveURL(/dashboard/);
});
```