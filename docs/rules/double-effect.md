# Can run twice

A charge, an email or a message is sent after checking a flag that is only written afterwards. Two requests both send it.

```ts
const order = await prisma.order.findUnique({ where: { id } });
if (order.status === 'paid') return;
await stripe.paymentIntents.create({ amount: order.total, currency: 'eur' });
await prisma.order.update({ where: { id }, data: { status: 'paid' } });
```

## Fix

```ts
const claim = await prisma.order.updateMany({
  where: { id, status: 'pending' },
  data: { status: 'charging' },
});
if (claim.count === 0) return; // someone else is on it
await stripe.paymentIntents.create(
  { amount: order.total, currency: 'eur' },
  { idempotencyKey: `order-${id}` },
);
await prisma.order.update({ where: { id }, data: { status: 'paid' } });
```

Claim first, act second. Also decide what happens to an order left in `charging` after a crash (a job that asks Stripe, then repairs).

---

Sure it cannot happen? Put `// twiceproof-ignore: <why>` on the line above.
