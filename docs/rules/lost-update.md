# Lost update

The new value is computed in your code from a value you read a moment ago. Two requests read the same old value, both compute from it, and one change overwrites the other.

```ts
const wallet = await prisma.wallet.findUnique({ where: { id } });
if (wallet.balance < amount) throw new Error('not enough money');
await prisma.wallet.update({ where: { id }, data: { balance: wallet.balance - amount } });
// Two withdrawals of 80 from 100: both pass, the balance ends at 20, 160 left the account.
```

## Fix

```ts
const { count } = await prisma.wallet.updateMany({
  where: { id, balance: { gte: amount } },
  data: { balance: { decrement: amount } },
});
if (count === 0) throw new Error('not enough money');
```

The database checks and subtracts in one statement. Alternative for complex rules: `SELECT ... FOR UPDATE` inside a transaction, or a version column (`where: { id, version }`).

---

Sure it cannot happen? Put `// twiceproof-ignore: <why>` on the line above.
