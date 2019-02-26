# Microservices Architecture Plan

## Prisma
[Prisma](https://prisma.io)
is a modern ORM that runs as a microservice.
Prisma is compatible with MongoDB, Postgres, MySQL, Amazon RDS (more DBs on the roadmap).
Models and their relationships are written in GraphQL's SDL (schema definition language).
Models are deployed to a running Prisma instance via the Prisma CLI.
The Prisma CLI also supports resetting and seeding the DB.

### Why Prisma?
- With Prisma, models and their relationships are easy to define using SDL.
- Decisions about how to represent relationships are already made and consistent.
- Prisma generates a client who's API is custom-fit to the data models.
- Prisma maintains the proprery-type and relationship integrity of all database records.
- Prisma's CLI can act as a database management tool, with commands for deploying models, resetting, and seeding the DB.
- By using Prisma, LPWAN Server supports all databases supported by Prisma.
- Prisma supports transactions via nested-mutations (upserting relationship records while upserting the main record).
- Prisma exposes an endpoint for running GraphQL queries against the dataset.  It's like using Postman, but much easier. The "GraphQL Playground", as it's called, also has a documentation section so you can view all the supported queries and mutations.
- Parts of the GraphQL API exposed by Prisma can be proxied to by the web server, so the web server doesn't have to implement the resolvers for GraphQL queries.
- The Prisma client maintains an open socket with the Prisma service and emits events for DB changes.

## Pubsub
Most communication within the application happens over pubsub topics.  By subscribing and publishing to pubsub topics, a microservice can easily be pulled out of the main application. The microservice could be written in any language and run on a separate machine, so long as it depends on the same underlying pubsub infrastructure, like Redis or Google PubSub. The app uses a simple protocol for supporting the request-response pattern over pubsub.

### Pubsub implementation
Pubsub in the app is a singleton instance of the Apollo Server's pubsub utility.  Apollo Server and it's community will provide the adapters for various PubSub engines, like Redis.  LPWAN Server can take advantage of that, and by changing a few lines of code, deployments can use any pubsub engine.

### Request Response
The request-response protocol uses the metadata properties "responseTopic$" and "correlationId$" in the request message.  A service to whom a request is made will respond to the responseTopic$ and include the correlationId$ in the response message so that the requester can properly identify it as the response.  correlationId$ is a list of correlation IDs.  If the service responding to a request needs to make a request out to another service, the next correlation ID is appended to the list, so that all sub-requests can be associated with the original request.  The protocol is implemented in a utility, so the services using the utility don't have to ever see "responseTopic$" or "correlationId$".

## Services
The service layer is built around the pubsub system.  Currently, all the services are Node.js.  The services import the Primsa client in order to interact with the DB. The Prisma client is available in a few languages, but any unsupported language can make requests to Prisma's GraphQL API.

## Postgres
LPWAN Server is moving from SQLite3 to Postgres to be better able to scale.  LPWAN Server SQLite databases that contain data can be migrated to Prisma-controlled Postgres via these steps:

1.  Export DB to a `.sql` file and import into a new Postgres instance.
2.  Use [Prisma introspection](https://www.prisma.io/docs/1.16/develop-prisma-service/workflows/introspection-mapping-to-existing-db-soi1/) to generate a Prisma datamodel from the Postgres instance.
3.  Use `prisma deploy` to deploy the generated datamodel.

At this point, the data will be moved to Postgres and compatible with Prisma.


### Migrations
To migrate an existing prisma-controlled DB to new models, use [Prisma's Migration process](https://www.prisma.io/docs/1.16/develop-prisma-service/workflows/migrations-asdf/).  The process is essentially this:

1. Create a new datamodel file that contains special directives for how the old models transition to the new models.
2. Deploy that datamodel.
3. Remove the special migration directives from datamodel.

## REST APIs
REST API handlers will map the HTTP request to a pubsub message that follows the request/response protocol.
Initially, for the current version, I'll add these routes manually.  Eventually `openapi-backend` can be used to help map the requests based on the "operationId" property of the openapi doc.  `openapi-backend` also validates all aspects of the requests and responses, including body and headers, based on the openapi doc. The message sent to the service will include the REST API version.

## Koa
Koa.js is the middleware framework for HTTP requests.  Koa was chosen instead of Express because the middleware
is more versatile.

## Apollo Server and Apollo Client
Not needed yet, but eventually Apollo Server will be used to expose the GraphQL API, which will include
(by stitching) part of the Prisma GraphQL API. Apollo Server works with Koa or Express.  The client can later be rewritten to take advantage of the GraphQL API.  By exposing a GraphQL API, LPWAN Server makes it much easier for clients to be written.

## GraphQL resolvers
GraphQL resolvers are the equivalent of HTTP request handlers.  Once Apollo Server is used, these resolvers
will also just essentially map GraphQL requests to pubsub messages.