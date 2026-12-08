# Handler Helper

The Handler Helper provides functions for defining handlers and middleware with the proper TypeScript types.

## Import

```ts
import { Hono } from 'hono'
import {
  composeHandlers,
  defineHandler,
  defineMiddleware,
} from 'hono/handler'
```

## `defineHandler()` <Badge style="vertical-align: middle;" type="warning" text="Experimental" />

`defineHandler()` defines a handler. The value returned from the handler is converted to a Response, so you can return a plain object or a string.

```ts
import { defineHandler } from 'hono/handler'

app.get(
  '/ping',
  defineHandler(() => ({ pong: true }))
)
```

The returned value is converted as follows:

| Returned value        | Response              |
| --------------------- | --------------------- |
| An object             | JSON, like `c.json()` |
| A string or JSX       | HTML, like `c.html()` |
| `null` or `undefined` | `204 No Content`      |
| A `Response`          | Returned as is        |

To set the status, call `c.status()` before returning. The status is not included in the types, so return `c.json()` when you want the status in the types for the [RPC](/docs/guides/rpc) client.

```ts
app.post(
  '/users',
  defineHandler((c) => {
    c.status(201)
    return { id: '1' }
  })
)
```

### Middleware

Pass middleware before the handler. The middleware runs first, and its `Env` flows into the handler, so `c.get()` is typed.

```ts
const auth = defineMiddleware<{ Variables: { user: User } }>(
  async (c, next) => {
    c.set('user', await getUser(c))
    await next()
  }
)

app.get(
  '/me',
  defineHandler(auth, (c) => c.get('user')) // `User`
)
```

### Validation

Pass an options object to validate the request before the handler runs. Each option is a [Standard Schema](https://standardschema.dev/), such as a Zod or Valibot schema, for one target of the request: `param`, `query`, `header`, `cookie`, `form`, `json`, or `body`. The validated values are passed to the handler as the second argument, and are also available through `c.req.valid()`.

```ts
import * as z from 'zod'

app.post(
  '/users/:id',
  defineHandler({
    param: z.object({ id: z.string() }),
    query: z.object({ page: z.coerce.number() }),
    json: z.object({ name: z.string() }),
  })((c, { param, query, json }) => {
    return { id: param.id, page: query.page, name: json.name }
  })
)
```

`body` is the request body as JSON or as a form. It is read by the `Content-Type` of the request, so one handler accepts both. The validated value is passed as `body`.

```ts
app.post(
  '/posts',
  defineHandler({
    body: z.object({ title: z.string() }),
  })((c, { body }) => {
    return { title: body.title }
  })
)
```

A form can be sent from another site, so use the [CSRF Protection Middleware](/docs/middleware/builtin/csrf) with `body`.

Add `response` to validate the returned value. The value is validated, transformed by the schema, and returned as JSON. With `response`, the handler can return only a value of the schema's input type or a non-JSON `Response` like `c.redirect()`.

```ts
app.get(
  '/users/:id',
  defineHandler({
    param: z.object({ id: z.string() }),
    response: z.object({ id: z.string(), name: z.string() }),
  })(async (c, { param }) => {
    return await findUser(param.id)
  })
)
```

When the request fails validation, the handler does not run and the response is `400 Bad Request` with the issues of every failed target. The input values are not included.

```json
{
  "error": "Validation failed",
  "issues": [
    {
      "slot": "json",
      "issues": [
        {
          "message": "Invalid input: expected string, received number",
          "path": "name"
        }
      ]
    }
  ]
}
```

When the returned value fails validation, the response is `500 Internal Server Error` with `{ "error": "Response validation failed" }` and without the issues.

Both are thrown as an [`HTTPException`](/docs/api/exception), so you can customize the response in `app.onError()`. The raw issues are in `err.cause.issues`.

```ts
app.onError((err, c) => {
  if (err instanceof HTTPException && err.status === 400) {
    console.log(err.cause) // { issues: [{ slot: 'json', issues: [...] }] }
    return c.json({ message: 'Bad Request' }, 400)
  }
  return c.text('Internal Server Error', 500)
})
```

Instead of a schema, you can pass a function. It receives the value and the Context, and the value it returns is used as the validated value. If it returns a `Response`, that response is sent and the handler does not run.

```ts
app.get(
  '/search',
  defineHandler({
    query: (value, c) => {
      const q = value.q
      if (typeof q !== 'string') {
        return c.text('q is required', 400)
      }
      return { q }
    },
  })((c, { query }) => ({ results: search(query.q) }))
)
```

Middleware can be passed before the handler here too. It runs before the validation.

```ts
app.post(
  '/users',
  defineHandler({ json: UserSchema })(auth, (c, { json }) => {
    return createUser(c.get('user'), json)
  })
)
```

The validated input and the response are inferred by the [RPC](/docs/guides/rpc) client. With `response`, the response type is the schema's output, without the failure responses.

```ts
const client = hc<typeof app>('http://localhost')

const res = await client.users[':id'].$post({
  param: { id: '1' },
  json: { name: 'Hono' },
})
const user = await res.json() // { id: string; name: string }
```

### Typing the Context

Without middleware, pass the `Env` and the path as type arguments.

```ts
type Env = {
  Variables: {
    user: User
  }
}

app.get(
  '/users/:id',
  defineHandler<Env, '/users/:id'>((c) => {
    c.get('user') // `User`
    c.req.param('id') // `string`
    return c.get('user')
  })
)
```

To set the `Env` only once, use [`factory.defineHandler()`](/docs/helpers/factory#factory-definehandler).

### `respondWith()`

A handler defined by `defineHandler()` has `respondWith()`. It returns the same handler, but the function you pass converts the value to a Response. So one handler can serve a JSON API and a page.

```tsx
const loader = defineHandler(async () => {
  return { books: await db.books.list() }
})

app.get('/api/books', loader)
app.get(
  '/books',
  loader.respondWith((c, value) =>
    c.html(<Books books={value.books} />)
  )
)
```

The middleware and the validation of the handler run in both routes.

## `defineMiddleware()`

`defineMiddleware()` defines a middleware with the types.

```ts
import { defineMiddleware } from 'hono/handler'

const messageMiddleware = defineMiddleware(async (c, next) => {
  await next()
  c.res.headers.set('X-Message', 'Good morning!')
})
```

Tip: If you want to get an argument like `message`, you can create it as a function like the following.

```ts
const messageMiddleware = (message: string) => {
  return defineMiddleware(async (c, next) => {
    await next()
    c.res.headers.set('X-Message', message)
  })
}

app.use(messageMiddleware('Good evening!'))
```

## `composeHandlers()` <Badge style="vertical-align: middle;" type="warning" text="Experimental" />

`composeHandlers()` makes one handler from middleware and a handler. The `Env` of the middleware flows into the handler, as in `defineHandler()`, but the handler returns a Response as usual.

```ts
import { composeHandlers } from 'hono/handler'

const handler = composeHandlers(auth, logger(), (c) => {
  return c.json({ user: c.var.user })
})

app.get('/me', handler)
```

The app registers the middleware and the handler one by one, so they run in the same way as `app.get('/me', auth, logger(), (c) => ...)`.
