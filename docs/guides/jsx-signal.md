# Signals <Badge style="vertical-align: middle;" type="warning" text="Experimental" />

`hono/jsx/signal` brings signals to Hono's JSX. A signal holds a value, and what reads it is updated when the value changes. It works on the server with `hono/jsx` and on the client with `hono/jsx/dom`.

On the client, we recommend signals rather than hooks such as `useState()`. They are small, and they update only the part of the page that reads the value.

From v5, we do not add new features to the hooks. If signals work well, the hooks that a signal can replace may be deprecated in the future. See [the discussion](https://github.com/honojs/hono/issues/5706).

::: warning
`hono/jsx/signal` is experimental. The behavior in a component might be changed in 5.x.
:::

## Usage

```tsx
import { render } from 'hono/jsx/dom'
import { signal, computed } from 'hono/jsx/signal'

const count = signal(0)
const double = computed(() => count.value * 2)

function Counter() {
  return (
    <div>
      <p>
        {count} x 2 = {double}
      </p>
      <button onClick={() => count.value++}>Increment</button>
    </div>
  )
}

render(<Counter />, document.getElementById('root')!)
```

## Passing a signal and reading `.value`

There are two ways to use a signal in JSX, and they update the page differently.

If you pass the signal as it is, only the text or the attribute is updated. The component does not run again.

```tsx
const name = signal('Hono')
const disabled = signal(false)

function Form() {
  return (
    <div>
      <p>Hello {name}</p>
      <button disabled={disabled}>Send</button>
    </div>
  )
}
```

If you read `.value` in a component, the component is rendered again when the value changes. Use it when the structure depends on the value.

```tsx
const user = signal<User | null>(null)

function Header() {
  return user.value ? (
    <p>{user.value.name}</p>
  ) : (
    <a href='/login'>Login</a>
  )
}
```

## API

### `signal()`

Creates a signal. Read and write the value with `.value`.

```ts
const count = signal(0)
count.value++
```

`peek()` reads the value without tracking it. `subscribe()` calls the function with the current value and whenever it changes, and returns a function to stop it.

```ts
count.peek() // 1
const unsubscribe = count.subscribe((value) => console.log(value))
```

### `computed()`

Creates a read-only signal from other signals. It is calculated again only when a signal it read changes.

```ts
const double = computed(() => count.value * 2)
```

### `effect()`

Runs the function, and runs it again when a signal it read changes. If the function returns a function, it is called before the next run and when the effect is disposed. `effect()` returns a function to dispose it.

```ts
const dispose = effect(() => {
  document.title = `Count: ${count.value}`
})
```

### `batch()`

Changes in the function are applied together, so an effect or a component that reads them runs once.

```ts
batch(() => {
  first.value = 'Hono'
  last.value = 'Framework'
})
```

### `untracked()`

Reads signals in the function without tracking them.

```ts
effect(() => {
  console.log(
    count.value,
    untracked(() => other.value)
  )
})
```

## Signals in a component

You can call `signal()`, `computed()`, `effect()` and `subscribe()` in a component. They are created once for the component and kept across renders, and the effects are disposed when the component is unmounted.

```tsx
function Counter() {
  const count = signal(0)
  return <button onClick={() => count.value++}>{count}</button>
}
```

They are matched by the order of the calls, so call them in the same order in every render. Do not call them in a condition or a loop. If the order changes, an error is thrown.

## On the server

A signal is rendered as its current value.

```tsx
const title = signal('Hello')

app.get('/', (c) => c.html(<h1>{title}</h1>))
```

`effect()` in a component does not run on the server.

### A signal created outside a component

A signal created outside a component, such as one at the module level, is shared by all requests. So the server render reads it as it was created, and ignores a value written to it. A warning is logged once when a written value is ignored.

```tsx
const count = signal(0)

app.get('/', (c) => {
  count.value++ // ignored in the server render
  return c.html(<p>{count}</p>) // <p>0</p>
})
```

Write to it only in the browser. For a value of one request, create the signal in a component.

A `computed()` created outside a component is computed from the values as they were created.

In an async component, a signal created after `await` is treated in the same way. Create it before `await`.

## Limitations

- A signal in a `style` object, such as <code v-pre>style={{ color: sig }}</code>, is not supported. Pass `sig.value`.
- With the `precompile` JSX transform of Deno, a signal passed to a boolean attribute, such as `disabled={sig}`, is always rendered. Pass `sig.value`.
- In an async component, an `effect()` after `await` runs on the server.
