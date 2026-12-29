# Cloudflare Workers

[Cloudflare Workers](https://workers.cloudflare.com) is a JavaScript edge runtime on Cloudflare CDN.

The starter uses [Vite](https://vite.dev) with the [`@cloudflare/vite-plugin`](https://developers.cloudflare.com/workers/vite-plugin/) and the `cf` CLI of Cloudflare. You develop the application locally and publish it with a few commands. The `cf` CLI is in beta, and it needs Node.js `^22.23.0`, `^24.22.0`, or `^26.12.0`.

If your project uses [Wrangler](https://developers.cloudflare.com/workers/wrangler/), see [Using Wrangler](#using-wrangler).

## 1. Setup

A starter for Cloudflare Workers is available.
Start your project with "create-hono" command.
Select `cloudflare-workers` template for this example.

::: code-group

```sh [npm]
npm create hono@latest my-app
```

```sh [yarn]
yarn create hono my-app
```

```sh [pnpm]
pnpm create hono my-app
```

```sh [bun]
bun create hono@latest my-app
```

```sh [deno]
deno init --npm hono my-app
```

:::

Move to `my-app` and install the dependencies.

::: code-group

```sh [npm]
cd my-app
npm i
```

```sh [yarn]
cd my-app
yarn
```

```sh [pnpm]
cd my-app
pnpm i
```

```sh [bun]
cd my-app
bun i
```

:::

Below is a basic directory structure.

```text
./
├── AGENTS.md // How a coding agent runs and checks the app.
├── cloudflare.config.ts // The Worker and its bindings.
├── package.json
├── src
│   └── index.ts // The Hono app.
├── tsconfig.json
└── vite.config.ts
```

## 2. Hello World

Edit `src/index.ts` like below.

```ts
import { Hono } from 'hono'
const app = new Hono()

app.get('/', (c) => c.text('Hello Cloudflare Workers!'))

export default app
```

## 3. Run

Run the development server locally. Then, access `http://localhost:5173` in your web browser.

::: code-group

```sh [npm]
npm run dev
```

```sh [yarn]
yarn dev
```

```sh [pnpm]
pnpm dev
```

```sh [bun]
bun run dev
```

:::

You can also send a request without the server, using [Hono CLI](/docs/agents/cli). It is in the starter.

```sh
npx hono request /
```

## 4. Deploy

If you have a Cloudflare account, you can deploy to Cloudflare.

::: code-group

```sh [npm]
npm run deploy
```

```sh [yarn]
yarn deploy
```

```sh [pnpm]
pnpm run deploy
```

```sh [bun]
bun run deploy
```

:::

That's all!

## Bindings

In the Cloudflare Workers, we can bind the environment values, KV namespace, R2 bucket, or Durable Object. Declare them in `cloudflare.config.ts` with the `bindings` helpers. No ID is needed for local development.

```ts
import { bindings, defineConfig } from 'cf/config'
import * as entrypoint from './src/index.ts' with { type: 'cf-worker' }

export default defineConfig({
  worker: {
    name: 'my-app',
    compatibilityDate: '2026-10-06',
    entrypoint,
    env: {
      MY_KV: bindings.kv(),
      MY_BUCKET: bindings.r2(),
      MY_NAME: bindings.text('Hono'),
    },
  },
})
```

Then generate the types. The `typecheck` script writes the `Env` type from the config.

::: code-group

```sh [npm]
npm run typecheck
```

```sh [yarn]
yarn typecheck
```

```sh [pnpm]
pnpm run typecheck
```

```sh [bun]
bun run typecheck
```

:::

Pass `Env` to the `Hono` as generics, and access the bindings in `c.env`.

```ts
const app = new Hono<{ Bindings: Env }>()

app.put('/upload/:key', async (c) => {
  const key = c.req.param('key')
  await c.env.MY_BUCKET.put(key, c.req.raw.body)
  return c.text(`Put ${key} successfully!`)
})
```

`hono request` also has the local bindings in `c.env`.

### Secrets

Declare a secret, such as a password or an API token, with `bindings.secret()`.

```ts
env: {
  API_TOKEN: bindings.secret(),
}
```

For local development, put its value in a `.dev.vars` file in the root directory of the project. Do not commit this file.

```
API_TOKEN=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
```

Then get it from `c.env.API_TOKEN`.

::: info
It is recommended to get environment variables from `c.env`, which works with every compatibility date. Variables and secrets are also available in `process.env` by default if your compatibility date is `2026-08-04` or later. For dates from `2025-04-01`, add the [`nodejs_compat`](https://developers.cloudflare.com/workers/runtime-apis/nodejs/) flag. For earlier dates, also add the [`nodejs_compat_populate_process_env`](https://developers.cloudflare.com/workers/configuration/compatibility-flags/#enable-auto-populating-processenv) flag. You can also import `env` from `cloudflare:workers`. For details, please see [How to access `env` on Cloudflare docs](https://developers.cloudflare.com/workers/runtime-apis/bindings/#how-to-access-env)
:::

## Using Variables in Middleware

If you want to use Variables or Secret Variables in Middleware, for example, "username" or "password" in Basic Authentication Middleware, you need to write like the following.

```ts
import { basicAuth } from 'hono/basic-auth'

const app = new Hono<{ Bindings: Env }>()

//...

app.use('/auth/*', async (c, next) => {
  const auth = basicAuth({
    username: c.env.USERNAME,
    password: c.env.PASSWORD,
  })
  return auth(c, next)
})
```

The same is applied to Bearer Authentication Middleware, JWT Authentication, or others.

## Using Hono with other event handlers

You can integrate Hono with other event handlers (such as `scheduled`) in _Module Worker mode_.

To do this, export `app.fetch` as the module's `fetch` handler, and then implement other handlers as needed:

```ts
const app = new Hono()

export default {
  fetch: app.fetch,
  scheduled: async (batch, env) => {},
}
```

## Testing

For testing, we recommend using `@cloudflare/vitest-plugin`.
Refer to [Cloudflare Testing](/examples/cloudflare-vitest) for setting it up.

If there is the application below.

```ts
import { Hono } from 'hono'

const app = new Hono()
app.get('/', (c) => c.text('Please test me!'))
```

We can test if it returns "_200 OK_" Response with this code.

```ts
describe('Test the application', () => {
  it('Should return 200 response', async () => {
    const res = await app.request('http://localhost/')
    expect(res.status).toBe(200)
  })
})
```

## Using Wrangler

Hono also works in a project that uses [Wrangler](https://developers.cloudflare.com/workers/wrangler/) and `wrangler.jsonc`. The application code is the same. The differences are below.

- `wrangler dev` runs the development server on `http://localhost:8787`, and `wrangler deploy` deploys.
- Bindings are declared in `wrangler.jsonc`.
- Variables for local development are in a `.dev.vars` file or a `.env` file.

### Types of the bindings

Generate the types from your Wrangler config with the `wrangler types` command. Use the `--env-interface` flag to avoid a naming collision with Hono's built-in `Env` type:

```sh
wrangler types --env-interface CloudflareBindings
```

This generates a `worker-configuration.d.ts` file with the interface name you specify. Then pass it to Hono:

```ts
const app = new Hono<{ Bindings: CloudflareBindings }>()
```

### Serve static files

If you want to serve static files, you can use [the Static Assets feature](https://developers.cloudflare.com/workers/static-assets/) of Cloudflare Workers. Specify the directory for the files in `wrangler.jsonc`:

```jsonc
"assets": { "directory": "public" }
```

Then create the `public` directory and place the files there. For instance, `./public/static/hello.txt` will be served as `/static/hello.txt`.

```
.
├── package.json
├── public
│   ├── favicon.ico
│   └── static
│       └── hello.txt
├── src
│   └── index.ts
└── wrangler.jsonc
```

### Deploy from GitHub Actions

Before deploying code to Cloudflare via CI, you need a Cloudflare token. You can manage it from [User API Tokens](https://dash.cloudflare.com/profile/api-tokens).

If it's a newly created token, select the **Edit Cloudflare Workers** template. If you already have another token, make sure the token has the corresponding permissions.

then go to your GitHub repository settings dashboard: `Settings->Secrets and variables->Actions->Repository secrets`, and add a new secret with the name `CLOUDFLARE_API_TOKEN`.

then create `.github/workflows/deploy.yml` in your Hono project root folder, paste the following code:

```yml
name: Deploy

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    name: Deploy
    steps:
      - uses: actions/checkout@v4
      - name: Deploy
        uses: cloudflare/wrangler-action@v3
        with:
          apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
```

then edit `wrangler.jsonc`, and add this code after the `compatibility_date` line.

```jsonc
"main": "src/index.ts",
"minify": true
```

Everything is ready! Now push the code and enjoy it.
