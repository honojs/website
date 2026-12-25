# Return 202 and download a report later

A CPU-heavy calculation can block other requests even inside an `async` handler. On Node.js, you can save the input, return `202 Accepted` and let a separate process do the calculation. The web process can exit as soon as it sends the response.

This example estimates how often a shop runs out of stock over 100,000 simulated months. For a quick calculation, return the result directly.

## Save the request

Use Node.js 24.20+ and run `npm install hono` in a new private directory. Save the following as `db.mts`. Both processes need the same local SQLite file. Keep it outside any directory you serve.

```ts [db.mts]
import { DatabaseSync } from 'node:sqlite'

export const db = new DatabaseSync('reports.sqlite', {
  timeout: 1000,
})
db.exec(`CREATE TABLE IF NOT EXISTS reports (
  owner TEXT NOT NULL,
  stock INTEGER NOT NULL,
  result TEXT,
  PRIMARY KEY (owner, stock)
)`)
```

In `app.mts`, look up the owner from a verified session on **both** requests. The stock level is the entire input to this fixed simulation. If the owner repeats a POST after losing the response, a `303 See Other` points to the saved request.

```ts [app.mts]
import { Hono } from 'hono'
import { db } from './db.mts'

export function createApp(
  getOwner: (request: Request) => Promise<string | null>
) {
  const app = new Hono()
  app.on(['POST', 'GET'], '/reports/:stock', async (c) => {
    c.header('Cache-Control', 'private, no-store')
    const owner = await getOwner(c.req.raw)
    if (!owner) return c.body(null, 401)

    const input = c.req.param('stock')
    if (!/^(0|[1-9]\d{0,2})$/.test(input)) {
      return c.text('Use a stock level from 0 to 999', 400)
    }
    const stock = Number(input)

    if (c.req.method === 'POST') {
      const saved = db
        .prepare(
          'INSERT INTO reports (owner, stock) VALUES (?, ?) ON CONFLICT DO NOTHING'
        )
        .run(owner, stock)
      if (!saved.changes) return c.redirect(c.req.path, 303)
      c.header('Location', c.req.path)
      return c.json({ status: 'accepted' }, 202)
    }

    const row = db
      .prepare(
        'SELECT result FROM reports WHERE owner = ? AND stock = ?'
      )
      .get(owner, stock)
    if (!row) return c.notFound()
    if (typeof row.result !== 'string') {
      return c.json({ status: 'pending' }, 202)
    }
    return c.body(row.result, 200, {
      'Content-Type': 'application/json',
      'Content-Disposition': 'attachment; filename="report.json"',
    })
  })
  return app
}
```

## Process one report

Save this as `worker.mts`. Run one worker at a time. Each day sells 0 to 20 units. If the worker exits before saving, the row stays pending. A fixed seed makes the calculation safe to repeat.

```ts [worker.mts]
import { db } from './db.mts'

function forecast(stock: number) {
  let seed = 1
  let stockouts = 0
  for (let month = 0; month < 100_000; month++) {
    let demand = 0
    for (let day = 0; day < 30; day++) {
      seed = (seed * 16807) % 2147483647
      demand += seed % 21
    }
    if (demand > stock) stockouts++
  }
  return { stock, stockouts }
}

const next = db
  .prepare(
    'SELECT owner, stock FROM reports WHERE result IS NULL ORDER BY rowid LIMIT 1'
  )
  .get()

if (next) {
  const report = forecast(Number(next.stock))
  db.prepare(
    'UPDATE reports SET result = ? WHERE owner = ? AND stock = ?'
  ).run(JSON.stringify(report), next.owner, next.stock)
}
```

## Try it without a server

Save this test as `visit.mts`. It calls [`app.request()`](/docs/api/hono#request) with two test identities. Only the first shop submits a job.

```ts [visit.mts]
import { createApp } from './app.mts'

const shop = createApp(async () => 'shop-a')
const other = createApp(async () => 'shop-b')
const path = '/reports/300'
if (process.argv[2] === 'submit') {
  const res = await shop.request(path, { method: 'POST' })
  console.log(res.status, res.headers.get('location'))
}
const result = await shop.request(path)
console.log(result.status, await result.text())
console.log('Other shop:', (await other.request(path)).status)
```

```sh
node visit.mts submit
node worker.mts
node visit.mts
```

The first visit returns `202` with `Location: /reports/300`, then `202` with a pending status. The caller exits before the worker starts. After the worker saves the result, the same GET returns `200` with a JSON attachment containing `{"stock":300,"stockouts":49173}`. The other shop gets `404` on both visits.

Use an opaque report ID for sensitive inputs, since URLs may be logged. For changing data, include the revision in the request key. This example uses synchronous SQLite calls for a single host. Before deploying, limit submissions and plan for failed jobs and report expiry.
