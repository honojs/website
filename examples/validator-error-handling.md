# Error handling in Validator

By using a validator, you can handle invalid input more easily. This example shows you can utilize the callback result for implementing custom error handling.

Although this snippet employs [Standard Schema Validator](https://github.com/honojs/middleware/tree/main/packages/standard-validator), you can apply a similar approach with any supported validator library.

```ts
import { Hono } from 'hono'
import * as z from 'zod'
import { sValidator } from '@hono/standard-validator'

const app = new Hono()

const userSchema = z.object({
  name: z.string(),
  age: z.number(),
})

app.post(
  '/users/new',
  sValidator('json', userSchema, (result, c) => {
    if (!result.success) {
      return c.text('Invalid!', 400)
    }
  }),
  async (c) => {
    const user = c.req.valid('json')
    console.log(user.name) // string
    console.log(user.age) // number
    return c.json(user, 201)
  }
)
```

## See also

- [Standard Schema Validator](https://github.com/honojs/middleware/tree/main/packages/standard-validator)
- [Zod Validator](https://github.com/honojs/middleware/tree/main/packages/zod-validator)
- [Valibot Validator](https://github.com/honojs/middleware/tree/main/packages/valibot-validator)
- [Typebox Validator](https://github.com/honojs/middleware/tree/main/packages/typebox-validator)
- [Typia Validator](https://github.com/honojs/middleware/tree/main/packages/typia-validator)
