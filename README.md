# Ecommerce Microservices

## Project overview

An e-commerce backend organized as a TypeScript monorepo. It combines an API
gateway, domain services, shared libraries, versioned Protobuf/gRPC and event
contracts, and deployment infrastructure. npm workspaces and Turborepo manage
the applications and packages.

The identity, catalog, and order services contain the implemented core flows,
using PostgreSQL/Prisma, Redis, gRPC, and a transactional outbox. The gateway
provides authenticated REST endpoints and delegates to those services. The
inventory, payment, cart, search, notification, and media services are buildable
foundations; their full domain workflows and persistence are not yet implemented.

## Project structure

![Project structure](docs/project-structure.svg)

## Getting started

Requires Node.js 22 and npm 10 or later.

```sh
npm ci
npm run db:generate
npm run contracts:check
npm run build
npm run check
```

For the local stack, copy `.env.example` to `.env`, configure its values, and
start the services:

```sh
docker compose up --build -d
curl http://localhost:8081/health/ready
```

See the [local development guide](docs/runbooks/local-development.md),
[API reference](docs/API.md), [architecture](docs/architecture.md), and
[migration notes](docs/migration.md).
