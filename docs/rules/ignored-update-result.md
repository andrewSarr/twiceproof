# Conditional update result ignored

The update has the right condition, but nothing checks whether it matched. The request that lost the race carries on as if it had won.

```ts
await prisma.order.updateMany({ where: { id, status: 'pending' }, data: { status: 'paid' } });
await sendReceipt(id); // also runs for the request that changed nothing
```

## Fix

```ts
const { count } = await prisma.order.updateMany({
  where: { id, status: 'pending' },
  data: { status: 'paid' },
});
if (count === 1) await sendReceipt(id);
```

Every ORM returns the count or the rows; use it.

---

Sure it cannot happen? Put `// twiceproof-ignore: <why>` on the line above.
