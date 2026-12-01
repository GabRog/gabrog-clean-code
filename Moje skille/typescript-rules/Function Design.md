### Write small, focused functions that do one thing well
---
- function names must use verbs to describe the action
- minimize parameters - ideally no more than two
- keep functions small: ideally no more than 8 meaningful lines of code
	- **exclude**: function signature, blank lines, braces-only lines, try-catch, logging calls, statements inlined into function calls or object/array literals
	- **count**: fluid APIs and chained calls as a single statement, array/object literal initialization as a single statement
	- **exception**: do not apply function rules to third-party library functions
- functions must not cause hidden side effects

**Good (small, single purpose, verb name):**

```ts
function validateEmail(email: string): boolean {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return emailRegex.test(email);
}

function sendWelcomeEmail(user: User): void {
  const template = getWelcomeTemplate();
  const message = populateTemplate(template, user);
  emailService.send(user.email, message);
}
```

**Bad (too large, multiple responsibilities):**

```ts
function processUser(user: User, sendEmail: boolean): void {  // Boolean parameter
  // Validation
  if (!user.email) throw new Error('No email');
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  if (!emailRegex.test(user.email)) throw new Error('Invalid email');

  // Save to database
  const connection = createConnection();
  connection.query('INSERT INTO users...');

  // Send email conditionally
  if (sendEmail) {  // Conditional logic from boolean param
    const template = fs.readFileSync('welcome.html');
    const message = template.replace('{{name}}', user.name);
    smtp.send(user.email, message);
  }
}
```

### Operate at a single level of abstraction
---
- function describes either what happens (high-level) or how it happens (low-level) - never both
- don't mix high-level orchestration with low-level implementation
- if a function switches between abstraction levels, split it into separate functions

**Good (single level of abstraction - high level):**

```ts
function processOrder(order: Order): void {
  validateOrder(order);
  chargePayment(order);
  shipProducts(order);
  sendConfirmation(order);
}
```

**Bad (mixed abstraction levels):**

```ts
function processOrder(order: Order): void {
  // High-level: validation
  validateOrder(order);

  // Low-level: payment processing details mixed in
  const stripe = new Stripe(apiKey);
  const charge = await stripe.charges.create({
    amount: order.total * 100,
    currency: 'usd',
    source: order.token
  });

  // High-level: shipping
  shipProducts(order);
}
```