# Lock outside a transaction

Without a transaction each statement commits by itself, so the row lock is released before the next line runs.

```ts
await prisma.$queryRaw`SELECT * FROM "Item" WHERE id = ${id} FOR UPDATE`;
await prisma.item.update({ where: { id }, data });
```

## Fix

```ts
await prisma.$transaction(async (tx) => {
  await tx.$queryRaw`SELECT * FROM "Item" WHERE id = ${id} FOR UPDATE`;
  await tx.item.update({ where: { id }, data });
});
```

Use the transaction's client (`tx`) for every statement that must be covered.

---

Sure it cannot happen? Put `// twiceproof-ignore: <why>` on the line above.
