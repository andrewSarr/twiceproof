# External call inside a transaction

If the transaction fails or is retried after the call, the email or the charge already happened. Meanwhile, row locks stay held while you wait on the network.

```ts
await prisma.$transaction(async (tx) => {
  await tx.order.create({ data });
  await resend.emails.send(receipt); // cannot be rolled back
});
```

## Fix

```ts
await prisma.$transaction(async (tx) => {
  await tx.order.create({ data });
  await tx.outbox.create({ data: { kind: 'receipt', payload: receipt } });
});
// a worker reads the outbox after commit and sends each message once
```

For simple cases, commit first and call afterwards.

---

Sure it cannot happen? Put `// twiceproof-ignore: <why>` on the line above.
