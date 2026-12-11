# NestJS documentation — reference index

Faithful Markdown conversion of the official NestJS documentation (https://docs.nestjs.com), generated from the [nestjs/docs.nestjs.com](https://github.com/nestjs/docs.nestjs.com) `content/` source by `tools/build_references.py`. Each file keeps a `> Source:` link to its upstream file on GitHub. See `LICENSE` (MIT, Kamil Myśliwiec).

Targets **NestJS v11**. **193 pages.**

## Introduction

- [Introduction](introduction.md) — `introduction.md`

## Overview

- [First steps](first-steps.md) — `first-steps.md`
- [Controllers](controllers.md) — `controllers.md`
- [Providers](components.md) — `components.md`
- [Modules](modules.md) — `modules.md`
- [Middleware](middlewares.md) — `middlewares.md`
- [Exception filters](exception-filters.md) — `exception-filters.md`
- [Pipes](pipes.md) — `pipes.md`
- [Guards](guards.md) — `guards.md`
- [Interceptors](interceptors.md) — `interceptors.md`
- [Custom route decorators](custom-decorators.md) — `custom-decorators.md`

## Fundamentals

- [Custom providers](fundamentals/dependency-injection.md) — `fundamentals/dependency-injection.md`
- [Asynchronous providers](fundamentals/async-components.md) — `fundamentals/async-components.md`
- [Dynamic modules](fundamentals/dynamic-modules.md) — `fundamentals/dynamic-modules.md`
- [Injection scopes](fundamentals/provider-scopes.md) — `fundamentals/provider-scopes.md`
- [Circular dependency](fundamentals/circular-dependency.md) — `fundamentals/circular-dependency.md`
- [Module reference](fundamentals/module-reference.md) — `fundamentals/module-reference.md`
- [Lazy loading modules](fundamentals/lazy-loading-modules.md) — `fundamentals/lazy-loading-modules.md`
- [Execution context](fundamentals/execution-context.md) — `fundamentals/execution-context.md`
- [Lifecycle Events](fundamentals/lifecycle-events.md) — `fundamentals/lifecycle-events.md`
- [Discovery service](fundamentals/discovery-service.md) — `fundamentals/discovery-service.md`
- [Platform agnosticism](fundamentals/platform-agnosticism.md) — `fundamentals/platform-agnosticism.md`
- [Testing](fundamentals/unit-testing.md) — `fundamentals/unit-testing.md`

## Security

- [Authentication](security/authentication.md) — `security/authentication.md`
- [Authorization](security/authorization.md) — `security/authorization.md`
- [Encryption and Hashing](security/encryption-hashing.md) — `security/encryption-hashing.md`
- [Security headers](security/helmet.md) — `security/helmet.md`
- [CORS](security/cors.md) — `security/cors.md`
- [CSRF Protection](security/csrf.md) — `security/csrf.md`
- [Rate Limiting](security/rate-limiting.md) — `security/rate-limiting.md`

## GraphQL

- [Harnessing the power of TypeScript & GraphQL](graphql/quick-start.md) — `graphql/quick-start.md`
- [Resolvers](graphql/resolvers-map.md) — `graphql/resolvers-map.md`
- [Mutations](graphql/mutations.md) — `graphql/mutations.md`
- [Subscriptions](graphql/subscriptions.md) — `graphql/subscriptions.md`
- [Scalars](graphql/scalars.md) — `graphql/scalars.md`
- [Directives](graphql/directives.md) — `graphql/directives.md`
- [Interfaces](graphql/interfaces.md) — `graphql/interfaces.md`
- [Unions](graphql/unions-and-enums.md) — `graphql/unions-and-enums.md`
- [Field middleware](graphql/field-middleware.md) — `graphql/field-middleware.md`
- [Mapped types](graphql/mapped-types.md) — `graphql/mapped-types.md`
- [Plugins with Apollo](graphql/plugins.md) — `graphql/plugins.md`
- [Complexity](graphql/complexity.md) — `graphql/complexity.md`
- [Extensions](graphql/extensions.md) — `graphql/extensions.md`
- [CLI Plugin](graphql/cli-plugin.md) — `graphql/cli-plugin.md`
- [Generating SDL](graphql/schema-generator.md) — `graphql/schema-generator.md`
- [Sharing models](graphql/sharing-models.md) — `graphql/sharing-models.md`
- [Other features](graphql/guards-interceptors.md) — `graphql/guards-interceptors.md`
- [Federation](graphql/federation.md) — `graphql/federation.md`

## WebSockets

- [Gateways](websockets/gateways.md) — `websockets/gateways.md`
- [Exception filters](websockets/exception-filters.md) — `websockets/exception-filters.md`
- [Pipes](websockets/pipes.md) — `websockets/pipes.md`
- [Guards](websockets/guards.md) — `websockets/guards.md`
- [Interceptors](websockets/interceptors.md) — `websockets/interceptors.md`
- [Adapters](websockets/adapter.md) — `websockets/adapter.md`

## Microservices

- [Overview](microservices/basics.md) — `microservices/basics.md`
- [Redis](microservices/redis.md) — `microservices/redis.md`
- [MQTT](microservices/mqtt.md) — `microservices/mqtt.md`
- [NATS](microservices/nats.md) — `microservices/nats.md`
- [RabbitMQ](microservices/rabbitmq.md) — `microservices/rabbitmq.md`
- [Kafka](microservices/kafka.md) — `microservices/kafka.md`
- [gRPC](microservices/grpc.md) — `microservices/grpc.md`
- [Custom transporters](microservices/custom-transport.md) — `microservices/custom-transport.md`
- [Exception filters](microservices/exception-filters.md) — `microservices/exception-filters.md`
- [Pipes](microservices/pipes.md) — `microservices/pipes.md`
- [Guards](microservices/guards.md) — `microservices/guards.md`
- [Interceptors](microservices/interceptors.md) — `microservices/interceptors.md`

## Deployment

- [Deployment](deployment.md) — `deployment.md`

## Standalone applications

- [Standalone applications](application-context.md) — `application-context.md`

## CLI

- [Overview](cli/overview.md) — `cli/overview.md`
- [Workspaces](cli/workspaces.md) — `cli/workspaces.md`
- [Libraries](cli/libraries.md) — `cli/libraries.md`
- [CLI command reference](cli/usages.md) — `cli/usages.md`
- [Nest CLI and scripts](cli/scripts.md) — `cli/scripts.md`

## OpenAPI

- [Introduction](openapi/introduction.md) — `openapi/introduction.md`
- [Types and parameters](openapi/types-and-parameters.md) — `openapi/types-and-parameters.md`
- [Operations](openapi/operations.md) — `openapi/operations.md`
- [Security](openapi/security.md) — `openapi/security.md`
- [Mapped types](openapi/mapped-types.md) — `openapi/mapped-types.md`
- [Decorators](openapi/decorators.md) — `openapi/decorators.md`
- [CLI Plugin](openapi/cli-plugin.md) — `openapi/cli-plugin.md`
- [Other features](openapi/other-features.md) — `openapi/other-features.md`

## Recipes

- [Read-Eval-Print-Loop (REPL)](recipes/repl.md) — `recipes/repl.md`
- [CRUD generator (TypeScript only)](recipes/crud-generator.md) — `recipes/crud-generator.md`
- [SWC](recipes/swc.md) — `recipes/swc.md`
- [Passport (authentication)](recipes/passport.md) — `recipes/passport.md`
- [Hot Reload](recipes/hot-reload.md) — `recipes/hot-reload.md`
- [Router module](recipes/router-module.md) — `recipes/router-module.md`
- [CQRS](recipes/cqrs.md) — `recipes/cqrs.md`
- [Serve Static](recipes/serve-static.md) — `recipes/serve-static.md`
- [Nest Commander](recipes/nest-commander.md) — `recipes/nest-commander.md`
- [Async Local Storage](recipes/async-local-storage.md) — `recipes/async-local-storage.md`

## FAQ

- [Serverless](faq/serverless.md) — `faq/serverless.md`
- [HTTP adapter](faq/http-adapter.md) — `faq/http-adapter.md`
- [Keep alive connections](faq/keep-alive-connections.md) — `faq/keep-alive-connections.md`
- [Global prefix](faq/global-prefix.md) — `faq/global-prefix.md`
- [Raw body](faq/raw-body.md) — `faq/raw-body.md`
- [Hybrid application](faq/hybrid-application.md) — `faq/hybrid-application.md`
- [HTTPS](faq/multiple-servers.md) — `faq/multiple-servers.md`
- [Request lifecycle](faq/request-lifecycle.md) — `faq/request-lifecycle.md`
- [Common errors](faq/errors.md) — `faq/errors.md`

## Devtools

- [Overview](devtools/overview.md) — `devtools/overview.md`
- [CI/CD integration](devtools/ci-cd.md) — `devtools/ci-cd.md`

## Migration guide

- [Migration guide](migration.md) — `migration.md`

## Discover & support

- [Who is using Nest?](discover/who-uses.md) — `discover/who-uses.md`
- [Official NestJS Consulting](enterprise.md) — `enterprise.md`
- [Support](support.md) — `support.md`

## Other pages

- [Agents](ai/agents.md) — `ai/agents.md`
- [Embeddings](ai/embeddings.md) — `ai/embeddings.md`
- [Models](ai/models.md) — `ai/models.md`
- [AI](ai/overview.md) — `ai/overview.md`
- [Testing](ai/testing.md) — `ai/testing.md`
- [Tools](ai/tools.md) — `ai/tools.md`
- [Configuration](application/configuration.md) — `application/configuration.md`
- [Events](application/events.md) — `application/events.md`
- [File storage](application/file-storage.md) — `application/file-storage.md`
- [HTTP client](application/http-client.md) — `application/http-client.md`
- [Internationalization](application/i18n.md) — `application/i18n.md`
- [Logger](application/logger.md) — `application/logger.md`
- [Mail](application/mail.md) — `application/mail.md`
- [Queues](application/queues.md) — `application/queues.md`
- [Serialization](application/serialization.md) — `application/serialization.md`
- [Task scheduling](application/task-scheduling.md) — `application/task-scheduling.md`
- [Validation](application/validation.md) — `application/validation.md`
- [Caching](data/caching.md) — `data/caching.md`
- [Drizzle](data/drizzle.md) — `data/drizzle.md`
- [MikroORM](data/mikroorm.md) — `data/mikroorm.md`
- [Mongo](data/mongo.md) — `data/mongo.md`
- [Overview](data/overview.md) — `data/overview.md`
- [Prisma](data/prisma.md) — `data/prisma.md`
- [Sequelize](data/sequelize.md) — `data/sequelize.md`
- [TypeORM](data/typeorm.md) — `data/typeorm.md`
- [Batteries included](faq/batteries-included.md) — `faq/batteries-included.md`
- [Cloudflare Workers](faq/cloudflare-workers.md) — `faq/cloudflare-workers.md`
- [Nest vs Fastify, Express and Hono](faq/nest-vs-fastify-express-hono.md) — `faq/nest-vs-fastify-express-hono.md`
- [Version compatibility](faq/versions.md) — `faq/versions.md`
- [Compression](http/compression.md) — `http/compression.md`
- [Cookies](http/cookies.md) — `http/cookies.md`
- [File upload and streaming](http/file-upload.md) — `http/file-upload.md`
- [Model-View-Controller](http/mvc.md) — `http/mvc.md`
- [HTTP adapters](http/performance.md) — `http/performance.md`
- [Server-Sent Events](http/server-sent-events.md) — `http/server-sent-events.md`
- [Session](http/sessions.md) — `http/sessions.md`
- [Streaming responses](http/streaming-responses.md) — `http/streaming-responses.md`
- [Versioning](http/versioning.md) — `http/versioning.md`
- [Webhooks](http/webhooks.md) — `http/webhooks.md`
- [Migration](mcp/migration.md) — `mcp/migration.md`
- [Model Context Protocol (MCP)](mcp/overview.md) — `mcp/overview.md`
- [Primitives](mcp/primitives.md) — `mcp/primitives.md`
- [Testing](mcp/testing.md) — `mcp/testing.md`
- [Transports](mcp/transports.md) — `mcp/transports.md`
- [Pre-request hooks](microservices/pre-request-hooks.md) — `microservices/pre-request-hooks.md`
- [Coming from ASP.NET Core](migrating/aspnet-core.md) — `migrating/aspnet-core.md`
- [Coming from Django](migrating/django.md) — `migrating/django.md`
- [Migrating from Express](migrating/express.md) — `migrating/express.md`
- [Coming from FastAPI](migrating/fastapi.md) — `migrating/fastapi.md`
- [Migrating from Fastify](migrating/fastify.md) — `migrating/fastify.md`
- [Coming from Laravel](migrating/laravel.md) — `migrating/laravel.md`
- [Coming from Spring Boot](migrating/spring-boot.md) — `migrating/spring-boot.md`
- [Choosing an APM](observability/choosing-an-apm.md) — `observability/choosing-an-apm.md`
- [Dashboard](observability/dashboard.md) — `observability/dashboard.md`
- [Distributed tracing](observability/distributed-tracing.md) — `observability/distributed-tracing.md`
- [Error monitoring](observability/error-monitoring.md) — `observability/error-monitoring.md`
- [Manual instrumentation](observability/manual-instrumentation.md) — `observability/manual-instrumentation.md`
- [MCP server](observability/mcp-server.md) — `observability/mcp-server.md`
- [OpenTelemetry](observability/opentelemetry.md) — `observability/opentelemetry.md`
- [Overview](observability/overview.md) — `observability/overview.md`
- [Production rules](observability/production-rules.md) — `observability/production-rules.md`
- [SDK](observability/sdk.md) — `observability/sdk.md`
- [Next.js](recipes/nextjs.md) — `recipes/nextjs.md`
- [Socket activation](recipes/socket-activation.md) — `recipes/socket-activation.md`
- [Supabase](recipes/supabase.md) — `recipes/supabase.md`
- [Idempotency keys](reliability/idempotency.md) — `reliability/idempotency.md`
- [Distributed locks](reliability/locks.md) — `reliability/locks.md`
- [Outbox](reliability/outbox.md) — `reliability/outbox.md`
- [Resilience](reliability/resilience.md) — `reliability/resilience.md`
- [Health checks](reliability/terminus.md) — `reliability/terminus.md`
- [Durable workflows](reliability/workflows.md) — `reliability/workflows.md`
- [Build an AI chat backend in Node.js that streams answers](tutorials/ai-chat-backend.md) — `tutorials/ai-chat-backend.md`
- [Send emails and run background jobs in Node.js](tutorials/background-jobs.md) — `tutorials/background-jobs.md`
- [Build a booking system in Node.js without double bookings](tutorials/booking-system.md) — `tutorials/booking-system.md`
- [Build an e-commerce backend in Node.js](tutorials/ecommerce-backend.md) — `tutorials/ecommerce-backend.md`
- [Build a file upload service in Node.js](tutorials/file-uploads.md) — `tutorials/file-uploads.md`
- [Add Google login to a Node.js API](tutorials/google-login.md) — `tutorials/google-login.md`
- [Build a GraphQL API in Node.js](tutorials/graphql-api.md) — `tutorials/graphql-api.md`
- [Build an MCP server in Node.js](tutorials/mcp-server.md) — `tutorials/mcp-server.md`
- [Build microservices in Node.js with RabbitMQ](tutorials/microservices-rabbitmq.md) — `tutorials/microservices-rabbitmq.md`
- [Build a CRUD REST API with Node.js and MongoDB](tutorials/mongodb-crud-api.md) — `tutorials/mongodb-crud-api.md`
- [Build a multi-tenant SaaS backend in Node.js](tutorials/multi-tenant-saas.md) — `tutorials/multi-tenant-saas.md`
- [Node.js backend tutorials](tutorials/overview.md) — `tutorials/overview.md`
- [Accept payments with webhooks in Node.js](tutorials/payments-webhooks.md) — `tutorials/payments-webhooks.md`
- [Build a project-management API in Node.js](tutorials/project-management-api.md) — `tutorials/project-management-api.md`
- [Build a real-time chat backend in Node.js](tutorials/realtime-chat.md) — `tutorials/realtime-chat.md`
- [Build a REST API with JWT authentication in Node.js](tutorials/rest-api-jwt-authentication.md) — `tutorials/rest-api-jwt-authentication.md`

