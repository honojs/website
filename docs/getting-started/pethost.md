# Pethost

[Pethost](https://pethost.dev/) runs the Node.js starter from `create-hono` in a container. You can use the starter's `@hono/node-server` entry point as it is.

## 1. Setup

Install the [Pethost CLI](https://pethost.dev/docs/cli/#install). You'll need a Pethost account with a plan to deploy.

## 2. Hello World

Create a Node.js app and install its dependencies with npm.

```sh
npm create hono@latest my-app -- --template nodejs --install --pm npm
cd my-app
```

## 3. Deploy

```sh
pethost deploy
```

Sign in if prompted and press Enter to use `my-app` as the project name.

If you see a message about a missing `compose.yaml`, let the command finish. The CLI detects the Node.js project and writes a `Dockerfile` that runs `npm run build` to compile the app and `npm run start` to start it.

Pethost detects the server on port `3000`. Open the HTTPS URL printed by the CLI. You should see `Hello Hono!`.

To try a change, edit the response in `src/app.ts` and run `pethost deploy` again. Reload the same URL to see the new response.
