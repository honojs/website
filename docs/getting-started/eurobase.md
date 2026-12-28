# Eurobase

[Eurobase](https://eurobase.dev) runs Hono apps on V8 Workers isolates on European infrastructure using your existing Wrangler configuration.

## 1. Install the CLI

Sign in with the Eurobase CLI:

```sh
npx eurobase login
```

## 2. Hello World

Create a project with `create-hono` and select `cloudflare-workers`:

```sh
npm create hono@latest my-app
```

Move into `my-app` and install dependencies:

```sh
cd my-app
npm install
```

Start the local development server:

```sh
npm run dev
```

## 3. Deploy

Create the project and deploy from `my-app`:

```sh
npx eurobase deploy --name my-app
```

Eurobase detects Hono from `wrangler.jsonc` or `wrangler.toml`, bundles the Worker, and serves it at `<name>.eurobase.dev`.

To deploy again after changing your code, run:

```sh
npx eurobase deploy
```

You can also deploy from GitHub or start from the [Hono starter](https://github.com/eurobase-dev/hono-starter). See the [Eurobase Hono guide](https://eurobase.dev/docs/guides/hono) for secrets and GitHub deploys.
