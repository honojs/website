# AWS Lambda Web Functions

[AWS Lambda Web Functions](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-create.html) are a form of AWS Lambda that runs a standard HTTP server instead of an event handler. Your app listens on a port, and Lambda sends HTTPS requests to it.

Because a Web Function runs a normal Node.js HTTP server, you use Hono with the [Node.js Adapter](/docs/getting-started/nodejs). You don't need `@hono/aws-lambda` or another event-to-HTTP adapter.

::: tip
AWS has renamed the original Lambda functions to "Event Functions". If you want to use those, follow the [AWS Lambda Event Functions](/docs/getting-started/aws-lambda) guide instead.
:::

## Hello World

Your server must listen on the host and port in the `AWS_LAMBDA_HTTP_ENDPOINT` environment variable. Its value has the format `host:port`.

```js
import { serve } from '@hono/node-server'
import { Hono } from 'hono'

const app = new Hono()

app.get('/', (c) => c.text('Hello Hono!'))

const [hostname, port] = (
  process.env.AWS_LAMBDA_HTTP_ENDPOINT || 'localhost:3000'
).split(':')

serve({ fetch: app.fetch, hostname, port: Number(port) })
```

## Streaming

Web Functions support streaming responses, so you can use the [Streaming Helper](/docs/helpers/streaming) as you do on Node.js. A request stays open until your app ends the response or the client disconnects, up to the timeout limit.

## Learn more

- [Create a Web Function](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-create.html)
- [Web Function samples](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-samples.html), including a Hono sample
