# Using Reylo on Cloudflare Workers

[Reylo](https://reylo.dev/docs/d1) lets you import typed `.sql` files in TypeScript and run them against Cloudflare D1 in Hono. Using Node.js 24.22.x, create a project from the [Cloudflare Workers starter](/docs/getting-started/cloudflare-workers) and install Reylo and TypeScript 7.1:

```bash
npm create hono@latest my-app -- -t cloudflare-workers -i -p npm
cd my-app
npm install reylo@0.13.0
npm install -D typescript@7.1.2
```

## 1. Configure TypeScript, Vite, and D1

Add a top-level `contentMappers` entry to `tsconfig.json`, keeping the starter's existing `compilerOptions` and `include`:

```jsonc
"contentMappers": [{ "package": "reylo" }],
```

Register `reylo/vite` before `cloudflare()` in `vite.config.ts`:

```ts
import { cloudflare } from '@cloudflare/vite-plugin'
import reylo from 'reylo/vite'
import { defineConfig } from 'vite'

export default defineConfig({
  plugins: [reylo(), cloudflare()],
  build: { minify: true },
})
```

Declare a local D1 binding in `cloudflare.config.ts` with this dummy UUID (`cf d1 migrations apply --local` rejects a bare binding name as an ID):

```ts
import { bindings, defineConfig } from 'cf/config'
import * as entrypoint from './src/index.ts' with { type: 'cf-worker' }

export default defineConfig({
  worker: {
    name: 'my-app',
    compatibilityDate: '2026-12-08',
    entrypoint,
    env: {
      DB: bindings.d1({ id: '00000000-0000-4000-8000-000000000000' }),
    },
  },
})
```

## 2. Add a migration

Point Reylo at a local SQLite file in `.reylo.yaml`:

```yaml
direct_url: sqlite:./dev.sqlite
```

Create a migration with a sample row in `reylo/migrations/20260101000000_posts.sql`:

```sql
CREATE TABLE posts (
  slug TEXT PRIMARY KEY,
  title TEXT NOT NULL,
  summary TEXT
) STRICT;

INSERT INTO posts (slug, title) VALUES ('hello', 'Hello Hono');
```

Apply the migration locally with no Cloudflare account needed. Despite its name, `reylo migrate deploy` updates only `./dev.sqlite` for local type analysis and the Vite build, while `cf d1 migrations apply --local` populates the separate local D1 database bound to `c.env.DB`:

```bash
npx reylo migrate deploy
npx cf d1 migrations apply 00000000-0000-4000-8000-000000000000 --local --dir reylo/migrations
```

## 3. Query D1 from Hono

Write the query in `src/get-post.sql`:

```sql
SELECT title, summary FROM posts WHERE slug = :slug
```

Import it with a relative path in `src/index.ts` so Cloudflare's text rule does not intercept it:

```ts
import { Hono } from 'hono'
import getPost from './get-post.sql'

const app = new Hono<{ Bindings: Env }>()

app.get('/posts/:slug', async (c) => {
  const slug = c.req.param('slug')
  // post: { title: string; summary: string | null; } | null
  const post = await getPost.run(c.env.DB, { slug })
  return post ? c.json(post) : c.notFound()
})

export default app
```

## 4. Type-check and test locally

Generate `Env` types, run the type check, and send requests with Hono CLI (which runs the local Worker through Vite without a separate dev server):

```bash
npm run typecheck -- --runExternalCode
npx hono request /posts/hello
npx hono request /posts/missing
```

Requesting `/posts/hello` returns 200 with `{"title":"Hello Hono","summary":null}`, and `/posts/missing` returns 404 (`404 Not Found`).
