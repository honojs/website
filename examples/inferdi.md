# InferDI

With [InferDI](https://github.com/inferdi/inferdi), you register a service
once and TypeScript infers its type in your Hono handlers. In this example,
`await c.var.di.getAsync('users')` gives you a `UserService` without having
to declare a separate list of service types for Hono.

The [`@inferdi/hono`](https://www.npmjs.com/package/@inferdi/hono) middleware
creates a scope for each request and exposes it as `c.var.di`. By default,
it disposes the scope when downstream middleware finishes.

Creating a scope adds little overhead to each request. In
[InferDI's benchmarks](https://inferdi.com/guide/performance), the production
build created scopes in less than half the time of the next fastest
DI container tested.

## Installation

```bash
npm install @inferdi/inferdi@7 @inferdi/hono@7 hono@4
```

InferDI requires TypeScript 5.2 or later. Enable strict mode.
On Node.js, the adapter requires Node.js 16.9 or later and a host that
provides the Fetch APIs. Check the Node.js requirements of your server adapter as well.
The example also uses the global `crypto.randomUUID()`.

> [!NOTE]
> InferDI is also available on JSR. With Deno, run
> `deno add jsr:@inferdi/inferdi@7 jsr:@inferdi/hono@7 npm:hono@4`.

## Getting started

### 1. Build the container

The `/users/:id` route shares a database connection across requests.
Each request gets its own `UserService` with a request ID and an optional
user ID. Group these values in `RequestContext` to keep the service
independent of Hono's `Context`.

InferDI handles dependency injection without decorators, reflection, or
runtime dependencies.
It infers the factory's `config` parameter from `['config']` and
checks `['db', 'request']` against the `UserService` constructor.

```ts
// container.ts
import { Container } from '@inferdi/inferdi'
import { connectDatabase, UserService } from './services'

export interface RequestContext {
  readonly requestId: string
  readonly userId: string | undefined
}

const config = {
  dsn: 'postgres://localhost/app',
} satisfies { readonly dsn: string }

export const root = new Container()
  .registerValue('config', config)
  .declareScopeInputs<{ request: RequestContext }>()
  .registerAsyncFactory('db', (config) => connectDatabase(config.dsn), ['config'])
  .registerClass('users', UserService, ['db', 'request'], 'scoped')
```

`declareScopeInputs()` tells TypeScript which inputs the scope needs.
You'll supply the actual `request` value in the next step. Until then,
TypeScript won't let you resolve `users`. Register it as `scoped` so
each request gets its own instance. A singleton can't depend on
request-scoped data.

### 2. Create the request scope

In `app.ts`, create a scope with the request input and derive its type
from the function's return value.

```ts
// app.ts
import { root, type RequestContext } from './container'

const openRequestScope = (request: RequestContext) =>
  root.createScope({ request })

type RequestScope = ReturnType<typeof openRequestScope>
```

### 3. Add the middleware

Use `InferdiHonoScopeEnv<RequestScope>` to type `c.var.di` for this app.
The adapter leaves Hono's global `ContextVariableMap` unchanged.

```ts
import { Hono } from 'hono'
import { inferdiHono, type InferdiHonoScopeEnv } from '@inferdi/hono'

type AppEnv = InferdiHonoScopeEnv<RequestScope>

const app = new Hono<AppEnv>()

const createRequestScope = (userId: string | undefined) =>
  openRequestScope({
    requestId: crypto.randomUUID(),
    userId,
  })

app.use(
  '*',
  inferdiHono({
    container: root,
    createScope: (_root, c) =>
      createRequestScope(c.req.header('x-user-id')),
  })
)
```

If your middleware calls `root.createScope()` without arguments, you can
use `InferdiHonoEnv<typeof root>`. Here, the custom factory supplies
`request`, so we use the type returned by `openRequestScope()`.

### 4. Resolve services

Read the request data with `get('request')`. The database connection opens
asynchronously, so use `await getAsync('users')` for the service that
depends on it. TypeScript catches a call to `get('users')` before you
run the app.

```ts
app.get('/users/:id', async (c) => {
  const request = c.var.di.get('request') // RequestContext
  const users = await c.var.di.getAsync('users') // UserService
  const user = await users.profile(c.req.param('id'))

  return c.json({ requestId: request.requestId, user })
})

export default app
```

`c.get('di')` is equivalent to `c.var.di` and has the same type.

## Async dependencies

Use `registerAsyncFactory()` when a service needs the result of an
asynchronous operation. In this example, InferDI waits for
`connectDatabase()` to resolve before passing the `Database` instance
to the `UserService` constructor.

You can use `getAsync()` for both `db` and `users`. It also accepts
synchronous keys, though `get()` is simpler for those.

If you want the Promise itself as the service, return it from
`registerFactory()` and retrieve it with `get()`.

## Custom context key

If another middleware uses `di`, choose a different key and pass it to
`InferdiHonoScopeEnv` and `inferdiHono()`. A single literal key gives
you a required variable. For a union, a broad `string`, or a template
pattern, check that the variable is defined before using it.

```ts
type CustomEnv = InferdiHonoScopeEnv<RequestScope, 'container'>

const customKeyApp = new Hono<CustomEnv>()

customKeyApp.use(
  '*',
  inferdiHono({
    container: root,
    key: 'container',
    createScope: (_root, c) =>
      createRequestScope(c.req.header('x-user-id')),
  })
)

customKeyApp.get('/users/:id', async (c) => {
  const users = await c.var.container.getAsync('users')
  return c.json(await users.profile(c.req.param('id')))
})
```

The adapter checks the key before creating the scope and again before
setting the variable. It accepts `undefined` or a value with a callable
`dispose()`. Any other value causes an error and stays in place.

## Options

`inferdiHono` accepts these options:

| Option           | Default              | Description                                                                     |
| ---------------- | -------------------- | ------------------------------------------------------------------------------- |
| `container`      | Required             | Root container. The middleware never disposes it.                               |
| `key`            | `'di'`               | Context variable used by `c.var[key]` and `c.get(key)`.                         |
| `createScope`    | `root.createScope()` | Receives the root and upstream context. May return a Promise.                   |
| `setupScope`     | None                 | Runs after the scope is set on the context, before handlers. May be async.      |
| `disposeScope`   | `scope.dispose()`    | Overrides request-scope disposal. May be async.                                 |
| `autoDispose`    | `true`               | A boolean or a function of the context that returns a boolean or Promise.       |
| `onDisposeError` | `console.error`      | Receives the cleanup error and context. May be async.                           |

To handle cleanup yourself after `next()`, set `autoDispose` to `false`
or return `false` from its predicate.

If exposing the scope or running `setupScope` fails, the adapter still disposes the
new scope. Use the scope passed to `disposeScope`, since the context
may still hold an upstream value. Cleanup failures do not replace the
response.

## Streaming

Hono's `stream()`, `streamText()`, and `streamSSE()` can return a
`Response` before their callbacks finish. If the callback uses a scoped service,
call `skipInferdiDispose(c)` before returning the response. Dispose the
scope in the callback's `finally` block so cleanup runs even on errors.

```ts
import { streamText } from 'hono/streaming'
import { skipInferdiDispose } from '@inferdi/hono'

app.get('/users/:id/export', (c) => {
  skipInferdiDispose(c)

  const scope = c.var.di
  const id = c.req.param('id')

  return streamText(c, async (stream) => {
    try {
      const users = await scope.getAsync('users')
      const user = await users.profile(id)
      await stream.write(JSON.stringify(user) ?? 'null')
    } finally {
      await scope.dispose()
    }
  })
})
```

`skipInferdiDispose(c)` applies to every InferDI middleware on the same
context. Dispose each retained scope when its work finishes. If the
adapter catches a route error or sees `c.error`, it ignores the skip
and still respects `autoDispose`. Returning an HTTP error status alone
does not cancel the skip.

## See also

- [InferDI migration guide](https://inferdi.com/reference/migration)
- [InferDI Hono adapter docs](https://inferdi.com/adapters/hono)
- [`@inferdi/hono` on GitHub](https://github.com/inferdi/inferdi/tree/main/packages/hono)
