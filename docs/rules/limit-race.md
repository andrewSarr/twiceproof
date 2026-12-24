# Limit can be exceeded

Counting rows and then inserting is not atomic: ten requests all count 4 of 5 and all insert.

```ts
const count = await prisma.project.count({ where: { teamId } });
if (count >= 5) throw new Error('plan limit reached');
await prisma.project.create({ data: { teamId } });
```

## Fix

```ts
await prisma.$transaction(async (tx) => {
  // one creation at a time per team
  await tx.$queryRaw`SELECT id FROM "Team" WHERE id = ${teamId} FOR UPDATE`;
  const count = await tx.project.count({ where: { teamId } });
  if (count >= 5) throw new Error('plan limit reached');
  await tx.project.create({ data: { teamId } });
});
```

A counter column updated with a condition (`where: { id: teamId, projects: { lt: 5 } }`) works too.

---

Sure it cannot happen? Put `// twiceproof-ignore: <why>` on the line above.
