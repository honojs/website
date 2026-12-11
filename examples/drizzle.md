# Using Drizzle on Cloudflare Workers

[Drizzle ORM](https://orm.drizzle.team) is a lightweight, TypeScript-first ORM. It supports [Cloudflare D1](https://developers.cloudflare.com/d1/) directly through the `drizzle-orm/d1` driver, so it works in a Worker without a query engine or Node.js compatibility.

This guide shows how to use Drizzle ORM with D1 in a Hono app on Cloudflare Workers.

## 1. Create a project

Create a new Hono project with the `cloudflare-workers` template:

```bash
npm create hono@latest my-app
```

Then install Drizzle ORM and Drizzle Kit, the CLI that generates migrations from your schema:

```bash
npm install drizzle-orm
npm install -D drizzle-kit
```

## 2. Create a D1 database

```bash
npx wrangler d1 create my-database
```

Add the database to your Wrangler config. The `migrations_dir` option tells Wrangler to read the migrations that Drizzle Kit generates in step 4:

::: code-group

```jsonc [wrangler.jsonc]
{
  "d1_databases": [
    {
      "binding": "DB", // available in your Worker on env.DB
      "database_name": "my-database",
      "database_id": "<DATABASE_ID>",
      "migrations_dir": "drizzle",
    },
  ],
}
```

```toml [wrangler.toml]
[[d1_databases]]
binding = "DB" # available in your Worker on env.DB
database_name = "my-database"
database_id = "<DATABASE_ID>"
migrations_dir = "drizzle"
```

:::

Then generate the `CloudflareBindings` type so it includes `DB`:

```bash
npm run cf-typegen
```

## 3. Define your schema

D1 is based on SQLite, so define your tables with `drizzle-orm/sqlite-core`:

::: code-group

```ts [src/db/schema.ts]
import { integer, sqliteTable, text } from 'drizzle-orm/sqlite-core'

export const users = sqliteTable('users', {
  id: integer('id').primaryKey({ autoIncrement: true }),
  email: text('email').notNull().unique(),
  name: text('name'),
})
```

:::

## 4. Create the tables

Add a Drizzle Kit config file to the root of your project:

::: code-group

```ts [drizzle.config.ts]
import { defineConfig } from 'drizzle-kit'

export default defineConfig({
  out: './drizzle',
  schema: './src/db/schema.ts',
  dialect: 'sqlite',
})
```

:::

Generate a SQL migration from the schema, then apply it with Wrangler, first to the local database used by `wrangler dev` and then to the remote one:

```bash
npx drizzle-kit generate
npx wrangler d1 migrations apply my-database --local
npx wrangler d1 migrations apply my-database --remote
```

Run these commands again whenever you change the schema.

## 5. Query the database from Hono

`drizzle()` takes the D1 binding, which is only available on `c.env`, so create the client inside the request. A middleware keeps this in one place:

::: code-group

```ts [src/index.ts]
import { Hono } from 'hono'
import { drizzle, type DrizzleD1Database } from 'drizzle-orm/d1'
import { eq } from 'drizzle-orm'
import { users } from './db/schema'

type Env = {
  Bindings: CloudflareBindings
  Variables: { db: DrizzleD1Database }
}

const app = new Hono<Env>()

app.use(async (c, next) => {
  c.set('db', drizzle(c.env.DB))
  await next()
})

app.get('/users', async (c) => {
  const allUsers = await c.var.db.select().from(users)
  return c.json(allUsers)
})

app.get('/users/:id', async (c) => {
  const id = Number(c.req.param('id'))
  const user = await c.var.db
    .select()
    .from(users)
    .where(eq(users.id, id))
    .get()
  if (!user) {
    return c.json({ message: 'User not found' }, 404)
  }
  return c.json(user)
})

app.post('/users', async (c) => {
  const body = await c.req.json<{ email: string; name?: string }>()
  const [user] = await c.var.db
    .insert(users)
    .values({ email: body.email, name: body.name })
    .returning()
  return c.json(user, 201)
})

export default app
```

:::

Start the dev server:

```bash
npm run dev
```

Create a user and read it back:

```bash
curl -X POST http://localhost:8787/users \
  -H "content-type: application/json" \
  -d '{"email":"alice@example.com","name":"Alice"}'
curl http://localhost:8787/users
```

When everything works, deploy your app with `npm run deploy`.

## Batch queries

D1 does not support interactive transactions, but it can run several statements in a single batch. If one of them fails, none of the changes are applied. Drizzle exposes this as `db.batch()`:

```ts
app.post('/users/batch', async (c) => {
  const [, , allUsers] = await c.var.db.batch([
    c.var.db.insert(users).values({ email: 'bob@example.com' }),
    c.var.db.insert(users).values({ email: 'carol@example.com' }),
    c.var.db.select().from(users),
  ])
  return c.json(allUsers, 201)
})
```

## Resources

- [Drizzle ORM documentation for Cloudflare D1](https://orm.drizzle.team/docs/connect-cloudflare-d1)
- [Drizzle Kit migrations](https://orm.drizzle.team/docs/kit-overview)
- [Cloudflare D1 documentation](https://developers.cloudflare.com/d1/)
