### Write small, focused functions that do one thing well
---
1. Function names must use verbs to describe the single action, they cannot contain "And".
2. Minimize parameters - ideally no more than two, at most 3 parameters are allow, but avoid it.
3. Keep functions small: ideally no more than 8 meaningful lines of code
	- **exclude**: function signature, blank lines, braces-only lines, try-catch, logging calls, statements inlined into function calls or object/array literals
	- **count**: fluid APIs and chained calls as a single statement, array/object literal initialization as a single statement
	- **exception**: do not apply function rules to third-party library functions
- 4. No swallowed errors or silent fallbacks.
- 5. Queries never change state. Keep it only for the naming part (`get`/`is`/`has`/`count` only read), since that's your convention.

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
1. Function describes either what happens (high-level) or how it happens (low-level) - never both.
2. Don't mix high-level orchestration with low-level implementation.
3. If a function switches between abstraction levels, split it into separate functions.