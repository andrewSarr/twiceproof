# Webhook applied on every delivery

Stripe, GitHub, Shopify and others deliver the same event more than once (retries, replays). A handler that does not remember what it processed applies it again.

```ts
app.post('/webhooks/stripe', async (req, res) => {
  const event = stripe.webhooks.constructEvent(req.body, sig, secret);
  await prisma.credit.create({ data: { userId, amount: 10 } });
  res.json({ received: true });
});
```

## Fix

```ts
try {
  await prisma.$transaction(async (tx) => {
    await tx.processedEvent.create({ data: { id: event.id } }); // id is unique
    await tx.credit.create({ data: { userId, amount: 10 } });
  });
} catch (error) {
  if (error.code !== 'P2002') throw error; // already processed
}
res.json({ received: true });
```

The event id and its effect are saved in the same transaction: both happen, or neither.

---

Sure it cannot happen? Put `// twiceproof-ignore: <why>` on the line above.
