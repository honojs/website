# Factory Helper

The Factory Helper provides `createFactory()`, which creates Hono's components, such as an app, handlers and middleware, with one `Env` type.

To define a handler or middleware without a factory, use `defineHandler()` and `defineMiddleware()` in the [Handler Helper](/docs/helpers/handler).

## Import

```ts
import { Hono } from 'hono'
import { createFactory } from 'hono/factory'
```

## `createFactory()`

`createFactory()` will create an instance of the Factory class.

```ts
import { createFactory } from 'hono/factory'

const factory = createFactory()
```

You can pass your Env types as Generics:

```ts
type Env = {
  Variables: {
    foo: string
  }
}

const factory = createFactory<Env>()
```

### Options

### <Badge type="info" text="optional" /> defaultAppOptions: `HonoOptions`

The default options to pass to the Hono application created by `createApp()`.

```ts
const factory = createFactory({
  defaultAppOptions: { strict: false },
})

const app = factory.createApp() // `strict: false` is applied
```

## `factory.defineHandler()`

`factory.defineHandler()` is `defineHandler()` with the `Env` of the factory. Everything in [`defineHandler()`](/docs/helpers/handler#definehandler) applies.

```ts
const factory = createFactory<Env>()

const getUser = factory.defineHandler((c) => {
  return c.get('foo') // `string`
})

app.get('/users/:id', getUser)
```

## `factory.defineMiddleware()`

`factory.defineMiddleware()` is [`defineMiddleware()`](/docs/helpers/handler#definemiddleware) with the `Env` of the factory.

```ts
const factory = createFactory<Env>()

const middleware = factory.defineMiddleware(async (c, next) => {
  c.set('foo', 'bar')
  await next()
})
```

## `factory.createApp()`

`createApp()` helps to create an instance of Hono with the proper types. If you use this method with `createFactory()`, you can avoid redundancy in the definition of the `Env` type.

If your application is like this, you have to set the `Env` in two places:

```ts
import { defineMiddleware } from 'hono/handler'

type Env = {
  Variables: {
    myVar: string
  }
}

// 1. Set the `Env` to `new Hono()`
const app = new Hono<Env>()

// 2. Set the `Env` to `defineMiddleware()`
const mw = defineMiddleware<Env>(async (c, next) => {
  await next()
})

app.use(mw)
```

By using `createFactory()` and `createApp()`, you can set the `Env` only in one place.

```ts
import { createFactory } from 'hono/factory'

// ...

// Set the `Env` to `createFactory()`
const factory = createFactory<Env>()

const app = factory.createApp()

// factory also has `defineMiddleware()`
const mw = factory.defineMiddleware(async (c, next) => {
  await next()
})
```

`createFactory()` can receive the `initApp` option to initialize an `app` created by `createApp()`. The following is an example that uses the option.

```ts
// factory-with-db.ts
type Env = {
  Bindings: {
    MY_DB: D1Database
  }
  Variables: {
    db: DrizzleD1Database
  }
}

export default createFactory<Env>({
  initApp: (app) => {
    app.use(async (c, next) => {
      const db = drizzle(c.env.MY_DB)
      c.set('db', db)
      await next()
    })
  },
})
```

```ts
// crud.ts
import factoryWithDB from './factory-with-db'

const app = factoryWithDB.createApp()

app.post('/posts', (c) => {
  c.var.db.insert()
  // ...
})
```

## `createMiddleware()`

**`createMiddleware()` is deprecated**. Use [`defineMiddleware()`](/docs/helpers/handler#definemiddleware) in `hono/handler` instead. It is the same function with a new name, and `factory.createMiddleware()` is `factory.defineMiddleware()`.

```ts
// Before
const mw = createMiddleware(async (c, next) => {
  await next()
})

// After
const mw = defineMiddleware(async (c, next) => {
  await next()
})
```

## `factory.createHandlers()`

**`factory.createHandlers()` is deprecated**. Use [`defineHandler()`](/docs/helpers/handler#definehandler) instead, and pass the middleware before the handler.

```ts
// Before
const handlers = factory.createHandlers(logger(), middleware, (c) => {
  return c.json(c.var.foo)
})
app.get('/api', ...handlers)

// After
const handler = factory.defineHandler(logger(), middleware, (c) => {
  return c.json(c.var.foo)
})
app.get('/api', handler)
```
