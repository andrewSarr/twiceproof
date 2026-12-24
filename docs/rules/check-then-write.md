# Check, then write

The code checks a column, then changes it in a second query. Both requests pass the check before either one writes.

```ts
const coupon = await prisma.coupon.findUnique({ where: { code } });
if (coupon.used) throw new Error('already used');
await prisma.coupon.update({ where: { code }, data: { used: true } });
return discount(coupon); // given twice
```

## Fix

```ts
const { count } = await prisma.coupon.updateMany({
  where: { code, used: false },
  data: { used: true },
});
if (count === 0) throw new Error('already used');
return discount(coupon);
```

The condition moves into the `where` of the write, and the number of changed rows decides.

---

Sure it cannot happen? Put `// twiceproof-ignore: <why>` on the line above.
