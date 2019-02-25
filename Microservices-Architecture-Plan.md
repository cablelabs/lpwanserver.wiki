# Microservices Architecture Plan

## Prisma
[Prisma](https://prisma.io)
is a modern ORM that runs as a microservice.
Prisma is compatible with MongoDB, Postgres, MySQL, Amazon RDS (more DBs on the roadmap).
Models and their relationships are written in SDL (Schema Definition Language).
Models are deployed to a running Prisma instance via the Prisma CLI
Prisma CLI also supports resetting and seeding the DB.

### Why Prisma?
- With Prisma, models and their relationships are easy to define using GraphQL's Schema Definition Language.
- Decisions about how to represent relationships are already made and consistent.
- Prisma generates a client who's API is custom-fit to the data models.
- Prisma maintains the proprery-type and relationship integrity of all database records.
- Prisma's CLI can act as a database management tool, with command for deploying models, resetting, and seeding the DB.
- By using Prisma, lpwanserver supports all databases supported by Prisma.
- Prisma supports transactions via nested-mutations (upserting relationship records while upserting the main record).
- Prisma exposes an endpoint for running GraphQL queries against the dataset.  It's like using Postman, but much easier. The "GraphQL Playground", as it's called, also has a documentation section so you can view all the supported queries and mutations.
- Parts of the GraphQL API exposed by Prisma can be proxied to by the web server, so the web server doesn't have to implement the resolvers for GraphQL queries.
- The Prisma client maintains an open socket with the Prisma service and emits events for DB changes.

## Pubsub
The service layer is built around a pubsub system.  I'm using a simple protocol for supporting
the request-response pattern over pubsub.  Implementing the services around pubsub enables
the services to be written in any language supported by the pubsub engine used.  Currently,
the pubsub engine is a local singleton and all the services are Node.js.  To scale, Redis, Google PubSub,
etc. could be used for pubsub, and then the services could run in separate processes and
written in different languages.  The services import the Primsa client in order to interact with the DB.
The Prisma client is available in a few languages, but any unsupported language can make requests
to the GraphQL API.

If the web-client is using GraphQL, the web-client can listen to pubsub events, once the
web-server is configured to forward those events to the web-client.

## REST APIs
REST API handlers will map the HTTP request to a pubsub message that follows the request/response protocol.
Initially, for the current version, I'll add these routes manually.  Eventually, and definitely for v2,
I'll use a library, called openapi-backend, to help map the requests based on the "operationId" property
of the openapi doc.  Openapi-backend also validates all aspects of the requests and responses, including
body and headers, based on the openapi doc.

## Koa
Koa.js is the middleware framework for HTTP requests.  I like Koa over Express because the middleware
is more versitile.

## Apollo Server and Apollo Client
Not needed yet, but eventually Apollo Server will be used to expose the GraphQL API, which will include
(by stitching) part of the Prisma GraphQL API. Apollo Server works with Koa or Express.  When rewriting
the client, I'll most likely keep it in React, but use Apollo Client for data management.

## GraphQL resolvers
GraphQL resolvers are the equivalent of HTTP request handlers.  Once Apollo Server is used, these resolvers
will also just essentially map requests to service commands over pubsub.