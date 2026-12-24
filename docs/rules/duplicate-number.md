# Duplicate sequence number

A number derived from a count or from the last row is given to two requests at once: two invoices with the same number.

```ts
const count = await prisma.invoice.count();
await prisma.invoice.create({ data: { number: count + 1 } });
```

## Fix

```ts
await prisma.$transaction(async (tx) => {
  const counter = await tx.counter.update({
    where: { name: 'invoice' },
    data: { value: { increment: 1 } },
  });
  await tx.invoice.create({ data: { number: counter.value } });
});
```

The counter row stays locked until commit, so numbers are unique and have no gaps. If gaps are fine, use a database sequence or `autoincrement()`.

---

Sure it cannot happen? Put `// twiceproof-ignore: <why>` on the line above.
