### Eliminate designs through design
---
- avoid nested conditionals
- do not use early return
- replace conditionals wth:
	- polymorphism (different classes implementing the same interface)
	- strategy/command objects (pass behaviour as objects)
	- explicitly different functions (separate functions for separate paths)

**Good (polymorphism instead of conditionals):**

```ts
interface PaymentProcessor {
  process(amount: number): void;
}

class CreditCardProcessor implements PaymentProcessor {
  process(amount: number): void {
    // Credit card specific logic
  }
}

class PayPalProcessor implements PaymentProcessor {
  process(amount: number): void {
    // PayPal specific logic
  }
}

function checkout(processor: PaymentProcessor, amount: number): void {
  processor.process(amount);  // No conditionals
}
```

**Bad (conditional logic):**

```ts
function checkout(paymentType: string, amount: number): void {
  if (paymentType === 'credit-card') {
    // Credit card logic
  } else if (paymentType === 'paypal') {
    // PayPal logic
  } else if (paymentType === 'bitcoin') {
    // Bitcoin logic
  }
}
```
### Move decisions upstream
---
- the caller (UI, API client, calling service) usually knows that outcome he wants,
- if the caller is explicit, no conditional logic is needed,
- conditionals often indicate the caller delegated a decision it should have made,
- **exception**: do not apply this rules using the Factory pattern.

