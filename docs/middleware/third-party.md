# Third-party Middleware

Third-party middleware refers to middleware not bundled within the Hono package.
Most of this middleware leverages external libraries.

### Authentication

- [Auth.js(Next Auth)](https://github.com/honojs/middleware/tree/main/packages/auth-js)
- [Casbin](https://github.com/honojs/middleware/tree/main/packages/casbin)
- [Clerk Auth](https://github.com/honojs/middleware/tree/main/packages/clerk-auth)
- [Cloudflare Access](https://github.com/honojs/middleware/tree/main/packages/cloudflare-access)
- [OAuth Providers](https://github.com/honojs/middleware/tree/main/packages/oauth-providers)
- [OIDC Auth](https://github.com/honojs/middleware/tree/main/packages/oidc-auth)
- [Firebase Auth](https://github.com/honojs/middleware/tree/main/packages/firebase-auth)
- [Verify RSA JWT (JWKS)](https://github.com/wataruoguchi/verify-rsa-jwt-cloudflare-worker)
- [Rolebook (authorization)](https://rolebook.dev/docs/hono)
- [SSOJet Auth](https://github.com/ssojet/ssojet-hono)
- [Stytch Auth](https://github.com/honojs/middleware/tree/main/packages/stytch-auth)
- [Shopify Auth](https://github.com/besart-k/hono-shopify-auth)
- [Workload Authorization Grant (WAG)](https://github.com/agentregistrar/hono-wag)

### Validators

- [Ajv Validator](https://github.com/honojs/middleware/tree/main/packages/ajv-validator)
- [AllSwap Crypto Address Validator](https://allswap.io/tools/address-validator) ([GitHub](https://github.com/zhangglnuo-art/hono-address-validator))
- [ArkType Validator](https://github.com/honojs/middleware/tree/main/packages/arktype-validator)
- [Class Validator](https://github.com/honojs/middleware/tree/main/packages/class-validator)
- [Conform Validator](https://github.com/honojs/middleware/tree/main/packages/conform-validator)
- [Effect Schema Validator](https://github.com/honojs/middleware/tree/main/packages/effect-validator)
- [Standard Schema Validator](https://github.com/honojs/middleware/tree/main/packages/standard-validator)
- [TypeBox Validator](https://github.com/honojs/middleware/tree/main/packages/typebox-validator)
- [Typia Validator](https://github.com/honojs/middleware/tree/main/packages/typia-validator)
- [unknownutil Validator](https://github.com/ryoppippi/hono-unknownutil-validator)
- [Valibot Validator](https://github.com/honojs/middleware/tree/main/packages/valibot-validator)
- [VeerSwap Address Validator](https://github.com/naonao7k7k-cloud/hono-veerswap-address-validator)
- [Zod Validator](https://github.com/honojs/middleware/tree/main/packages/zod-validator)

### OpenAPI

- [Zod OpenAPI](https://github.com/honojs/middleware/tree/main/packages/zod-openapi)
- [Scalar](https://github.com/scalar/scalar/tree/main/integrations/hono)
- [Swagger UI](https://github.com/honojs/middleware/tree/main/packages/swagger-ui)
- [Swagger Editor](https://github.com/honojs/middleware/tree/main/packages/swagger-editor)
- [Hono OpenAPI](https://github.com/rhinobase/hono-openapi)
- [hono-zod-openapi](https://github.com/paolostyle/hono-zod-openapi)
- [RapiDoc](https://github.com/rapi-doc/RapiDoc/tree/master/packages/rapidoc-hono)

### Development

- [apiprofiler (Per-request profiler: SQL, N+1 detection, timeline)](https://github.com/jul6art/apiprofiler/tree/master/packages/hono)
- [ESLint Config](https://github.com/honojs/middleware/tree/main/packages/eslint-config)
- [hono-testkit](https://github.com/md-sagban/hono-testkit)
- [SSG Plugin Essential](https://github.com/honojs/middleware/tree/main/packages/ssg-plugins-essential)

### Monitoring / Tracing

- [Apitally (API monitoring & analytics)](https://docs.apitally.io/frameworks/hono)
- [Auditstream (Database audit trail context)](https://auditstream.dev/docs/typescript/http/) ([GitHub](https://github.com/auditstream/auditstream-js))
- [FlareLog (Error tracking & logging)](https://docs.flarelog.dev/frameworks/hono)
- [Highlight.io](https://www.highlight.io/docs/getting-started/backend-sdk/js/hono)
- [LogBrew (Error monitoring & tracing)](https://docs.logbrew.co/guides/hono) ([GitHub](https://github.com/LogBrewCo/sdk/tree/main/js/logbrew-hono))
- [LogTape (Logging)](https://logtape.org/manual/integrations#hono)
- [OpenTelemetry](https://github.com/honojs/middleware/tree/main/packages/otel)
- [Prometheus Metrics](https://github.com/honojs/middleware/tree/main/packages/prometheus)
- [Sentry](https://github.com/honojs/middleware/tree/main/packages/sentry)
- [Pino logger](https://github.com/maou-shonen/hono-pino)

### Server / Adapter

- [GraphQL Server](https://github.com/honojs/middleware/tree/main/packages/graphql-server)
- [oRPC](https://orpc.dev/docs/adapters/hono)
- [tRPC Server](https://github.com/honojs/middleware/tree/main/packages/trpc-server)
- [mcp-use (MCP Server)](https://github.com/mcp-use/mcp-use)
- [hono-mcp-bridge (Expose routes as MCP tools)](https://github.com/serikshaikamalov/hono-mcp-bridge)
- [chanx-js (Typed WebSockets with AsyncAPI docs)](https://js.chanx.dev/server/integrations/hono)
- [InertiaJS](https://github.com/dogbyte-labs/hono-inertiajs)

### Transpiler

- [Bun Transpiler](https://github.com/honojs/middleware/tree/main/packages/bun-transpiler)
- [esbuild Transpiler](https://github.com/honojs/middleware/tree/main/packages/esbuild-transpiler)

### UI / Renderer

- [Asyntai AI Chatbot](https://asyntai.com/documentation/integrations/hono/)
- [React Compatibility](https://github.com/honojs/middleware/tree/main/packages/react-compat)
- [React Renderer](https://github.com/honojs/middleware/tree/main/packages/react-renderer)
- [hono-plandalf (Buy buttons and inline checkouts for JSX and HTML)](https://plandalf.com/docs/frameworks/hono) ([GitHub](https://github.com/plandalf/hono-plandalf))

### Queue / Job Processing

- [GlideMQ (Message Queue REST API + SSE)](https://github.com/avifenesh/glidemq-hono)

### Internationalization

- [Intlayer i18n](https://intlayer.org/doc/environment/hono)

### Utilities

- [Bun Compress](https://github.com/honojs/middleware/tree/main/packages/bun-compress)
- [Event Emitter](https://github.com/honojs/middleware/tree/main/packages/event-emitter)
- [Geo](https://github.com/ktkongtong/hono-geo-middleware/tree/main/packages/middleware)
- [Guard Core (IP filtering, rate limiting, attack detection)](https://github.com/Guard-Core/guard-core-ts/tree/master/packages/hono)
- [hono-feed (RSS 2.0 / Atom 1.0 / JSON Feed 1.1 response helper)](https://github.com/betterlib/hono-feed)
- [Hono Rate Limiter](https://github.com/rhinobase/hono-rate-limiter)
- [Hono Problem Details (RFC 9457)](https://github.com/paveg/hono-problem-details)
- [Hono Simple DI](https://github.com/maou-shonen/hono-simple-DI)
- [InferDI](https://inferdi.com/adapters/hono) - Dependency injection with inferred service types and compile-time lifetime checks
- [Idempotency (Stripe-style idempotency keys)](https://github.com/paveg/hono-idempotency)
- [idempot-js](https://js.idempot.dev) - spec-compliant middleware, supporting multiple storage backends (redis, postgres, mysql, sqlite)
- [jsonv-ts (Validator, OpenAPI, MCP)](https://github.com/dswbx/jsonv-ts)
- [MCP](https://github.com/honojs/middleware/tree/main/packages/mcp)
- [OpenReceive (Bitcoin Lightning payments into your own wallet)](https://openreceive.org/integrations/hono) ([GitHub](https://github.com/OpenReceive/openreceive/tree/master/packages/js/hono))
- [Paymos (Crypto payment webhooks & API client)](https://paymos.io/docs/webhooks) ([GitHub](https://github.com/Paymos-labs/hono-paymos))
- [Session](https://github.com/honojs/middleware/tree/main/packages/session)
- [StitchAPI (Typed, resilient API calls + SSE)](https://github.com/rejifald/StitchAPI/tree/main/packages/hono)
- [tsyringe](https://github.com/honojs/middleware/tree/main/packages/tsyringe)
- [User Agent based Blocker](https://github.com/honojs/middleware/tree/main/packages/ua-blocker)
