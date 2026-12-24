# Charge without idempotency key

A network timeout, a retry or a double click repeats the call, and the customer pays twice.

```ts
await stripe.paymentIntents.create({ amount, currency, customer });
```

## Fix

```ts
await stripe.paymentIntents.create(
  { amount, currency, customer },
  { idempotencyKey: `order-${order.id}` },
);
```

Build the key from your own record, never from the current time or a random value made at each attempt.

---

Sure it cannot happen? Put `// twiceproof-ignore: <why>` on the line above.
