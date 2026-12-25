# LINE Webhook

This example shows how to receive [LINE Messaging API](https://developers.line.biz/en/docs/messaging-api/overview/) webhook events with Hono on Cloudflare Workers and reply to a message.

## Preparation

Create a project from the [Cloudflare Workers starter](/docs/getting-started/cloudflare-workers) and install the official LINE SDK:

```bash
npm create hono@latest my-app -- -t cloudflare-workers -i -p npm
cd my-app
npm install @line/bot-sdk
```

Get the channel secret and a channel access token of your Messaging API channel from the [LINE Developers Console](https://developers.line.biz/console/), and put them in `.dev.vars`:

```txt [.dev.vars]
LINE_CHANNEL_SECRET=xxx
LINE_CHANNEL_ACCESS_TOKEN=xxx
```

Declare them as secrets in `cloudflare.config.ts`. The SDK uses Node.js APIs, so add the `nodejs_compat` flag too:

```ts [cloudflare.config.ts]
import { bindings, defineConfig } from 'cf/config'
import * as entrypoint from './src/index.ts' with { type: 'cf-worker' }

export default defineConfig({
  worker: {
    name: 'my-app',
    compatibilityDate: '2026-12-17',
    compatibilityFlags: ['nodejs_compat'],
    entrypoint,
    env: {
      LINE_CHANNEL_SECRET: bindings.secret(),
      LINE_CHANNEL_ACCESS_TOKEN: bindings.secret(),
    },
  },
})
```

## Receive events and reply

Anyone can send a request to a webhook URL, so check the `x-line-signature` header before you use the events. The signature is made from the raw request body, so read it with `c.req.text()`, not `c.req.json()`:

```ts [src/index.ts]
import { messagingApi, validateSignature } from '@line/bot-sdk'
import type { webhook } from '@line/bot-sdk'
import { Hono } from 'hono'

const app = new Hono<{ Bindings: Env }>()

app.post('/webhook', async (c) => {
  const body = await c.req.text()
  const signature = c.req.header('x-line-signature')

  if (
    !signature ||
    !validateSignature(body, c.env.LINE_CHANNEL_SECRET, signature)
  ) {
    return c.text('Invalid signature', 401)
  }

  const { events }: webhook.CallbackRequest = JSON.parse(body)
  const client = new messagingApi.MessagingApiClient({
    channelAccessToken: c.env.LINE_CHANNEL_ACCESS_TOKEN,
  })

  for (const event of events) {
    if (
      event.type === 'message' &&
      event.message.type === 'text' &&
      event.replyToken
    ) {
      c.executionCtx.waitUntil(
        client.replyMessage({
          replyToken: event.replyToken,
          messages: [{ type: 'text', text: event.message.text }],
        })
      )
    }
  }

  return c.body(null, 200)
})

export default app
```

LINE recommends [processing events asynchronously](https://developers.line.biz/en/docs/messaging-api/receiving-messages/), so `waitUntil()` sends the reply without delaying the response.

## Deploy

Deploy the Worker together with its secrets:

```bash
npm run deploy -- --secrets-file .dev.vars
```

Then, in the LINE Developers Console, set the webhook URL of the channel to `https://<your-worker>.<your-subdomain>.workers.dev/webhook` and turn on "Use webhook". Send a message to your LINE Official Account, and it replies with the same text.

## See also

- [Receive messages (webhook)](https://developers.line.biz/en/docs/messaging-api/receiving-messages/)
- [Verify webhook signature](https://developers.line.biz/en/docs/messaging-api/verify-webhook-signature/)
- [LINE Messaging API SDK for Node.js](https://github.com/line/line-bot-sdk-nodejs)
