- blank lines within functions suggest logical blocks that can be extracted into separate well-named functions
- keep the functions small enough that visual separation isn't necessary
- **exceptions**: in unit tests, blank lines may separate setup, execution and assertion blocks, but only if the block contains multiple lines

**Good (blank lines appropriate for multi-line setup and assertions):**

```ts
it('applies discount to premium users with large orders', () => {
  const cart = new ShoppingCart();
  cart.addItem({ price: 100 });
  cart.addItem({ price: 50 });
  const user = { isPremium: true };

  const discount = cart.calculateDiscount(user);

  eq(discount, 15);
  eq(cart.getTotal(), 135);
  eq(cart.items.length, 2);
  ok(user.isPremium);
  eq(cart.discountApplied, true);
});
```