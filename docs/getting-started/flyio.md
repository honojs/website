# Fly.io

[Fly.io](https://fly.io) runs your application as containers on Fly Machines, which are fast-booting VMs in regions around the world.

Fly.io builds a container image from your project, so the Node.js starter from create-hono runs there without changes.

New accounts start on the [Free plan](https://docs.fly.io/about/free-plan).

## 1. Install the CLI

Install [flyctl](https://docs.fly.io/flyctl/install), the Fly.io CLI.

For example, on macOS using Homebrew:

```sh
brew install flyctl
```

Sign up for an account.

```sh
fly auth signup
```

Or, if you already have an account, log in.

```sh
fly auth login
```

## 2. Hello World

Start your project with "create-hono" command. Select `nodejs`.

```sh
npm create hono@latest my-app
```

Move to `my-app` and install the dependencies.

```sh
cd my-app
npm i
```

Run the development server locally. Then, access `http://localhost:3000` in your Web browser.

```sh
npm run dev
```

## 3. Deploy

Create the app and deploy it.

```sh
fly launch
```

`fly launch` detects Node.js, writes a `Dockerfile` and a `fly.toml`, and adds `@flydotio/dockerfile` to your dev dependencies. Before it creates anything, it shows the settings it picked, such as the app name and region, and lets you change them. The generated `fly.toml` sends traffic to port `3000`, which is the port the starter listens on, so you do not need to change the code.

When the deploy finishes, open the app in your browser.

```sh
fly apps open
```

To deploy again after you change your code, run:

```sh
fly deploy
```

## Database

To create a [Managed Postgres](https://docs.fly.io/postgres) database together with the app, run this in step 3 instead of `fly launch`.

```sh
fly launch --db=mpg
```

On the Free plan, the database uses the Developer Postgres plan, which costs $4 a month. Other organizations get the Basic plan by default, so check the plan that `fly launch` shows before you continue.

The connection string is set as the `DATABASE_URL` secret, so you can read it from `process.env.DATABASE_URL` with any PostgreSQL client.
