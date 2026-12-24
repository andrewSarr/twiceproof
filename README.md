# Twiceproof

**Find code that can happen twice. Then prove it.**

![Twiceproof underlines a race condition, writes the test and proves it: ten orders for the last pair](https://raw.githubusercontent.com/andrewSarr/twiceproof/main/images/demo.gif)

Detection is free. [Twiceproof Pro](https://javacrafter06.gumroad.com/l/twiceproof) is $29, one payment: database proofs, webhook replays and CI.

A double click, a retried request, a webhook delivered again, two people buying in the same second: code that reads, decides, then writes will do it twice. Your tests stay green because they send one request at a time.

```ts
const product = await db.product.findUnique({ where: { id } });
if (product.stock < 1) return res.status(409).json({ error: 'sold out' });
await db.product.update({ where: { id }, data: { stock: product.stock - 1 } });
// "stock" is computed from a value read earlier. Two requests at once
// both start from the old value, and one change disappears.
```

## 1. See it while you type

Twiceproof follows what each function reads from the database into what it later writes, charges or sends, and underlines the places where a second request in between changes the outcome.

It reads Prisma, Drizzle, Mongoose, Sequelize, TypeORM, raw SQL (including `FOR UPDATE` and `$queryRaw`), Redis and Stripe, and knows the routes of Express, Fastify, Hono, NestJS and Next.js.

**Twiceproof: Scan Workspace** checks the whole project and fills the Problems panel.

## 2. Prove it against your local server

A warning is an opinion. **Prove it** turns it into a test in `twiceproof.json`:

```json
{
  "scenarios": [{
    "name": "Buy the last pair",
    "method": "POST",
    "url": "http://localhost:3000/buy",
    "body": { "productId": "sneaker" },
    "expect": { "maxSuccesses": 1 },
    "probe": { "url": "http://localhost:3000/stats", "path": "orders", "expectDelta": 1 }
  }]
}
```

Press **Run**. Each request is sent except its last byte, then all the last bytes go together, so your handlers really do overlap. Output from the demo shop, which has one pair in stock:

```
FAIL  Buy the last pair
      Race confirmed: 10 of 10 simultaneous requests succeeded; at most 1 should.
      - The probe moved by +10 (0 → 10); expected +1.
PASS  Buy the last pair, done right
      Held this time: 1 of 10 simultaneous requests succeeded.
```

The **probe** reads your data before and after: a JSON endpoint, or a command such as `psql -tAc "select count(*) from orders"`. Status codes say a request "succeeded"; the probe says what it did.

Use `"mode": "replay"` to send the same request twice in a row: the test for webhooks and idempotency keys. Add `"sign"` and your Stripe, GitHub, Shopify or Standard Webhooks handler accepts the test event.

## 3. Fix it

Each finding comes with:

- **Why is this a problem?** a short page with the bad code and the fixed code.
- **Copy Fix Prompt:** the function, the problem and the constraints (the database must enforce it, no in-memory lock, add a concurrent test), ready for your AI assistant.
- **Ignore this line**, for when you know better: `// twiceproof-ignore: why`.

## What it finds

| Finding | Typical case |
|---|---|
| Lost update | `balance: wallet.balance - amount` |
| Check, then write | `if (coupon.used) ...` then `update({ used: true })` |
| Update result ignored | `updateMany` with a condition, then carry on anyway |
| Duplicate create | "not found, so create": two accounts, two subscriptions |
| Limit can be exceeded | `count()` then `create()` past the plan limit |
| Duplicate number | two invoices with the same number |
| Can run twice | charge or email sent before the flag is saved |
| Charge without idempotency key | a retry charges again |
| External call inside a transaction | email sent, then the transaction rolls back |
| Lock outside a transaction | `FOR UPDATE` that protects nothing |
| Webhook applied on every delivery | the same event credited twice |

Want the list without installing anything? [The double-action checklist](https://javacrafter06.gumroad.com/l/double-action-checklist) is a free 3-page PDF: 12 ways an API can do something twice, with the fix for each.

## Free and Pro

| | Free | Pro |
|---|---|---|
| Findings in the editor, workspace scan | yes | yes |
| Explanations and fix prompts | yes | yes |
| Race test judged on status codes | up to 10 requests | up to 100 |
| Database probe (see the actual damage) | | yes |
| Replay tests and signed webhooks | | yes |
| Command line file for continuous integration | | yes |

Pro is one payment of $29, not a subscription: [get Twiceproof Pro](https://javacrafter06.gumroad.com/l/twiceproof). Enter the key with **Twiceproof: Enter License Key**.

## In continuous integration (Pro)

Your Pro purchase includes `twiceproof.cjs`, a single file with no dependencies. Add it to your repository:

```bash
node twiceproof.cjs scan --fail-on error  # fails the build on errors
node twiceproof.cjs test                  # runs twiceproof.json, with TWICEPROOF_LICENSE set
```

## Settings

| Setting | Default | |
|---|---|---|
| `twiceproof.enable` | `true` | Show findings |
| `twiceproof.run` | `onType` | or `onSave` |
| `twiceproof.baseUrl` | `http://localhost:3000` | Used when **Prove It** writes a test |

`twiceproof.json` has autocompletion. `${NAME}` in a header is replaced by an environment variable or a `.env` value, so tokens stay out of the file.

## What it cannot do

- Reading code is guessing. Twiceproof looks at one function at a time: a lock taken in a helper, a check done in another file or a home-made data layer can mislead it, in both directions. No finding does not mean safe.
- A passing test means that run did not trigger the problem, not that it cannot happen.
- JavaScript and TypeScript only.
- Tests only target your own machine or private network, unless a scenario says `"allowRemote": true`. Only test servers you own.

## Questions and bugs

[Open an issue](https://github.com/andrewSarr/twiceproof/issues). A false alarm is a bug too: please include the lines that triggered it.

## Privacy

No account, no telemetry, and your code never leaves your computer. The only network traffic is your own test requests and, for keys bought on Gumroad, the license check.
