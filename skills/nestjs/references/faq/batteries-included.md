> Source: https://github.com/nestjs/docs.nestjs.com/blob/master/content/faq/batteries-included.md

# Batteries included

Nest is a batteries-included Node.js framework, with first-party packages for authentication, data access, queues, mail, file storage, observability and AI. Together with the core, they cover what a backend needs beyond routing, from validation and configuration to GraphQL, WebSockets, microservices, OpenAPI and testing. This page lists them by need, with the chapter that documents each one.

Each battery is its own package, so a project installs only what it uses, and they plug in the same way: a module you import, providers you inject, and decorators on your classes.

## What a new project starts with

`nest new` generates a TypeScript project with modules, dependency injection, an HTTP server, a test setup, and scripts to build, run and watch it. The CLI also sets up [NestJS Observe](https://docs.nestjs.com/observability/overview) for tracing and error monitoring, and the official agent skills for coding agents. See [First steps](https://docs.nestjs.com/first-steps).

These come with the core, with no extra package:

| Need | What Nest gives you |
| --- | --- |
| Validate request bodies, parameters and queries | [Validation pipes](https://docs.nestjs.com/application/validation), with class-validator classes or Zod, Valibot, ArkType and other Standard Schema libraries |
| Shape and filter responses | [Serialization](https://docs.nestjs.com/application/serialization) |
| Protect routes and handle errors | [Guards](https://docs.nestjs.com/guards), [interceptors](https://docs.nestjs.com/interceptors) and [exception filters](https://docs.nestjs.com/exception-filters) |
| Security headers, CSRF protection and CORS | [Security headers](https://docs.nestjs.com/security/helmet), [CSRF protection](https://docs.nestjs.com/security/csrf) and [CORS](https://docs.nestjs.com/security/cors), on every HTTP adapter |
| Cookies | [Cookies](https://docs.nestjs.com/http/cookies), on every HTTP adapter |
| File uploads | [File upload and streaming](https://docs.nestjs.com/http/file-upload), with type and size validators. On Fastify, install `@fastify/multipart` as well |
| Stream responses and server-sent events | [Streaming responses](https://docs.nestjs.com/http/streaming-responses) and [Server-Sent Events](https://docs.nestjs.com/http/server-sent-events) |
| Version an API | [Versioning](https://docs.nestjs.com/http/versioning) |
| Logging | [Logger](https://docs.nestjs.com/application/logger) |
| Lifecycle hooks and graceful shutdown | [Lifecycle events](https://docs.nestjs.com/fundamentals/lifecycle-events) |
| An interactive console into a running application | [REPL](https://docs.nestjs.com/recipes/repl) |
| Run on Express, Fastify or `node:http` | [HTTP adapters](https://docs.nestjs.com/http/performance) |

## First-party packages, by need

The packages below are maintained by the Nest core team. Install the ones a project needs with npm.

**Security**

| Need | Package | Chapter |
| --- | --- | --- |
| Sign-in with passwords, sessions, access and refresh tokens, two-factor authentication, magic links, OpenID Connect and API keys | `@nestjs/authentication` | [Authentication](https://docs.nestjs.com/security/authentication) |
| Permissions checked in policies | `@nestjs/authorization` | [Authorization](https://docs.nestjs.com/security/authorization) |
| Rate limiting | `@nestjs/throttler` | [Rate limiting](https://docs.nestjs.com/security/rate-limiting) |
| Sign and verify JWTs | `@nestjs/jwt` | [Passport (auth)](https://docs.nestjs.com/recipes/passport) |

**Data**

| Need | Package | Chapter |
| --- | --- | --- |
| SQL with Drizzle ORM | `@nestjs/drizzle` | [Drizzle](https://docs.nestjs.com/data/drizzle) |
| SQL with TypeORM | `@nestjs/typeorm` | [TypeORM](https://docs.nestjs.com/data/typeorm) |
| SQL with Sequelize | `@nestjs/sequelize` | [Sequelize](https://docs.nestjs.com/data/sequelize) |
| MongoDB with Mongoose | `@nestjs/mongoose` | [MongoDB](https://docs.nestjs.com/data/mongodb) |
| Caching | `@nestjs/cache-manager` | [Caching](https://docs.nestjs.com/data/caching) |

**Application services**

| Need | Package | Chapter |
| --- | --- | --- |
| Configuration and environment variables | `@nestjs/config` | [Configuration](https://docs.nestjs.com/application/configuration) |
| Background jobs | `@nestjs/bullmq` | [Queues](https://docs.nestjs.com/application/queues) |
| Cron jobs, intervals and timeouts | `@nestjs/schedule` | [Task scheduling](https://docs.nestjs.com/application/task-scheduling) |
| In-process events | `@nestjs/event-emitter` | [Events](https://docs.nestjs.com/application/events) |
| Calls to other HTTP APIs | `@nestjs/http-client` | [HTTP client](https://docs.nestjs.com/application/http-client) |
| Email from templates, over SMTP or an email API | `@nestjs/mail` | [Mail](https://docs.nestjs.com/application/mail) |
| Files in a local folder, S3 or an S3-compatible store, with signed URLs | `@nestjs/storage` | [File storage](https://docs.nestjs.com/application/file-storage) |
| Translations | `@nestjs/i18n` | [Internationalization](https://docs.nestjs.com/application/i18n) |
| Static files | `@nestjs/serve-static` | [Serve static](https://docs.nestjs.com/recipes/serve-static) |
| Commands, queries and events kept apart | `@nestjs/cqrs` | [CQRS](https://docs.nestjs.com/recipes/cqrs) |

**Reliability**

| Need | Package | Chapter |
| --- | --- | --- |
| Retries, timeouts and circuit breakers | `@nestjs/resilience` | [Resilience](https://docs.nestjs.com/reliability/resilience) |
| Requests that are safe to repeat | `@nestjs/idempotency` | [Idempotency keys](https://docs.nestjs.com/reliability/idempotency) |
| Messages sent in the same transaction as the data | `@nestjs/outbox` | [Transactional outbox](https://docs.nestjs.com/reliability/outbox) |
| Long-running processes that survive restarts | `@nestjs/workflows` | [Durable workflows](https://docs.nestjs.com/reliability/workflows) |
| One instance at a time doing a piece of work | `@nestjs/locks` | [Distributed locks](https://docs.nestjs.com/reliability/locks) |
| Webhooks: signed and retried when you send them, verified when you receive them | `@nestjs/webhooks` | [Webhooks](https://docs.nestjs.com/http/webhooks) |
| Health checks | `@nestjs/terminus` | [Health checks](https://docs.nestjs.com/reliability/terminus) |

**APIs and transports**

| Need | Package | Chapter |
| --- | --- | --- |
| OpenAPI documents and Swagger UI | `@nestjs/swagger` | [OpenAPI](https://docs.nestjs.com/openapi/introduction) |
| GraphQL, with Apollo or Mercurius | `@nestjs/graphql` | [GraphQL](https://docs.nestjs.com/graphql/quick-start) |
| WebSockets, with Socket.IO or `ws` | `@nestjs/websockets` | [Gateways](https://docs.nestjs.com/websockets/gateways) |
| Redis, MQTT, NATS, RabbitMQ, Kafka and gRPC transports | `@nestjs/microservices` | [Microservices](https://docs.nestjs.com/microservices/basics) |
| MCP servers for AI assistants | `@nestjs/mcp` | [MCP](https://docs.nestjs.com/mcp/overview) |

**AI**

| Need | Package | Chapter |
| --- | --- | --- |
| Language models, agents that call your providers as tools, and embeddings | `@nestjs/ai` | [AI](https://docs.nestjs.com/ai/overview) |

**Observability and operations**

| Need | Package | Chapter |
| --- | --- | --- |
| Tracing, error monitoring and logs, with NestJS Observe | `@nestjs/observe` | [Observability](https://docs.nestjs.com/observability/overview) |
| A live graph of modules, providers and routes | `@nestjs/devtools-integration` | [Devtools](https://docs.nestjs.com/devtools/overview) |
| Deployment to AWS with Mau | `@nestjs/mau` | [Deployment](https://docs.nestjs.com/deployment) |

**Tooling**

| Need | Package | Chapter |
| --- | --- | --- |
| Generate projects, modules, resources and libraries | `@nestjs/cli` | [CLI](https://docs.nestjs.com/cli/overview) |
| Unit and end-to-end tests that replace providers | `@nestjs/testing` | [Testing](https://docs.nestjs.com/fundamentals/testing) |

## Works with what you already use

The batteries plug into the services and libraries your team already runs:

- **Your database.** First-party packages integrate Drizzle, TypeORM, Sequelize and Mongoose, and [Prisma](https://docs.nestjs.com/data/prisma) and [MikroORM](https://docs.nestjs.com/data/mikroorm) have integrations of their own, so you work with the ORM your team knows. [Data](https://docs.nestjs.com/data/overview) compares them.
- **Your infrastructure.** Background jobs run on Redis, through BullMQ. Mail goes out over SMTP or an email provider's API, and files are kept in a local folder or a bucket such as S3 or R2.
- **Any model provider.** `@nestjs/ai` builds on the AI SDK, so it works with the provider package of the models you use, such as `@ai-sdk/anthropic` or `@ai-sdk/openai`.
- **Your frontend.** Nest builds the backend for web and mobile apps alike. It renders server-side pages with [Model-View-Controller](https://docs.nestjs.com/http/mvc), and a separate frontend such as [Next.js](https://docs.nestjs.com/recipes/nextjs) can share types with the API.

## Common questions

### What does batteries-included mean?

A batteries-included framework ships, next to routing, the pieces most applications need: sign-in, permissions, data access, configuration, background jobs, email and testing, maintained by one team and built to work together. A minimal framework, such as Express, leaves each of those choices to you. Nest takes the batteries-included approach, and keeps each battery an optional package.

### Is NestJS batteries-included?

Yes. Besides routing, validation and dependency injection in the core, the Nest team maintains the packages listed on this page, from authentication and queues to webhooks, workflows, GraphQL, WebSockets, mail and translations. Nest is written in TypeScript and every package is typed, so it's also a batteries-included TypeScript framework.

### Does Nest have an ORM?

Nest has first-party packages for four: [Drizzle](https://docs.nestjs.com/data/drizzle), [TypeORM](https://docs.nestjs.com/data/typeorm) and [Sequelize](https://docs.nestjs.com/data/sequelize) for SQL databases, and [Mongoose](https://docs.nestjs.com/data/mongodb) for MongoDB. Each registers the database connection, and the ORM's models or repositories, as providers you inject. Most of the [tutorials](https://docs.nestjs.com/tutorials/overview) use Drizzle, and [Data](https://docs.nestjs.com/data/overview) compares them.

### Does Nest have built-in authentication?

Yes: [`@nestjs/authentication`](https://docs.nestjs.com/security/authentication) signs users in with passwords, sessions, access and refresh tokens, two-factor authentication, magic links, OpenID Connect providers such as Google, and API keys, with no Passport strategies to configure. [`@nestjs/authorization`](https://docs.nestjs.com/security/authorization) checks permissions in policies.

### Is Nest a full-stack framework?

Nest is a backend framework. It can render server-side pages with [Model-View-Controller](https://docs.nestjs.com/http/mvc), but most applications pair it with a separate frontend, such as [Next.js](https://docs.nestjs.com/recipes/nextjs), a mobile app, or both.

### How do I add a battery?

Install its package with npm and import its module in your `AppModule`, as each chapter shows. [First steps](https://docs.nestjs.com/first-steps) creates the project, and the [tutorials](https://docs.nestjs.com/tutorials/overview) add the packages an application needs one chapter at a time.

## See them together

Each [tutorial](https://docs.nestjs.com/tutorials/overview) builds a complete application from an empty project, and most combine several of these packages: the [multi-tenant SaaS backend](https://docs.nestjs.com/tutorials/multi-tenant-saas) and the [e-commerce backend](https://docs.nestjs.com/tutorials/ecommerce-backend), for example. Each tutorial has a matching example repository on GitHub.

To compare Nest with minimal frameworks, see [Nest vs Fastify, Express and Hono](https://docs.nestjs.com/faq/nest-vs-fastify-express-hono). If you're coming from another batteries-included framework, the guides for [Laravel](https://docs.nestjs.com/migrating/laravel), [Django](https://docs.nestjs.com/migrating/django), [Spring Boot](https://docs.nestjs.com/migrating/spring-boot) and [ASP.NET Core](https://docs.nestjs.com/migrating/aspnet-core) map its concepts to Nest.
