# Duplicate create

"Look it up, and create it if it is missing" creates it twice when two requests look at the same time (double click, retry, two tabs).

```ts
const existing = await prisma.user.findUnique({ where: { email } });
if (!existing) await prisma.user.create({ data: { email } });
```

## Fix

```ts
// schema.prisma:  email String @unique
try {
  await prisma.user.create({ data: { email } });
} catch (error) {
  if (error.code !== 'P2002') throw error; // unique violation: someone was first
  return res.status(409).json({ error: 'email already registered' });
}
```

Only the database can promise uniqueness. `upsert` or `ON CONFLICT DO NOTHING` also work.

---

Sure it cannot happen? Put `// twiceproof-ignore: <why>` on the line above.
