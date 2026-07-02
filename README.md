# Cooplon

> **The API docs for a multi-tenant cooperative management platform designed for halal cooperatives in Nigeria.**

[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-22.x-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://postgresql.org/)
[![Drizzle ORM](https://img.shields.io/badge/Drizzle-ORM-C5F74F?logo=drizzle&logoColor=black)](https://orm.drizzle.team/)
[![OpenAPI](https://img.shields.io/badge/OpenAPI-3.1-6BA539?logo=openapiinitiative&logoColor=white)](./openapi.yaml)
[![API Docs](https://img.shields.io/badge/API-docs-6366f1?logo=swagger&logoColor=white)](https://abu-bilaal.github.io/cooplon)
[![Status](https://img.shields.io/badge/status-actively%20in%20development-orange)](https://github.com/abu-bilaal/cooplon)

---

## Description

Cooplon is a multi-tenant cooperative management platform designed for Halal cooperatives in Nigeria. Most Nigerian cooperatives still run on pen and paper ledgers, making contribution tracking, loan management, and member oversight error-prone and difficult to scale as membership grows. The existing digital solutions aren't designed for their context or price point.


---

## Motivation

I was approached by a friend to help build the backend for a cooperative management platform after he had validated the problem with a family friend. At the time, I lacked the skills to build a backend system capable of handling financial operations at that level of complexity. I was honest with him about where I stood and he understood, but I made a commitment to myself to build it as my capstone project on [boot.dev](https://www.boot.dev).

So here we are.

My friend and I are actively working to bring this to market, which is why the source code isn't public. What is public is the OpenAPI specification: a full documentation of the API's endpoints, request/response shapes, and authentication requirements. This gives a clear picture of the system's scope and design.

---

## Quick Start

The full API specification is documented in [`openapi.yaml`](./docs/openapi.yaml) (OpenAPI 3.1).

**[→ View Interactive API Docs](https://abu-bilaal.github.io/cooplon)**

The documentation covers authentication flows, the policy plugin activation lifecycle, tenant onboarding, and loans state managemet. No server setup required, you can browse it directly in your browser.

---

## Usage

**🚧 Active Development** — This project is under active development.  When its v1 is ready, I'll provide an interactive front-facing application where you'll able to take the platform for a full spin. **Stay tuned.**

---

## Contributing
### Prerequisites
- Node.js 22+
- PostgreSQL 16+

### Steps

```bash
# 1. Install dependencies
npm install

# 2. Configure environment
cp .env.example .env
# Edit .env with your local Postgres connection string

# 3. Run public schema migrations
npm run db:migrate:public

# 4. Seed development data
npm run db:seed:dev

# 5. Start the server
npm run dev
```

The dev server starts at `http://localhost:3000`.  
Swagger UI is at `http://localhost:3000/api/docs`.

---

## Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Runtime | Node.js 22 (LTS) | Stable, widely supported |
| Language | TypeScript (strict mode) | Type safety across the full codebase |
| Framework | Express.js | Minimal, composable, well-understood |
| ORM | Drizzle ORM | Type-safe queries, schema-first, migration-aware |
| Database | PostgreSQL 16 | JSONB, schema isolation, beast at scale |
| Validation | Zod | Runtime schema validation with TypeScript inference |
| Auth | JWT + Refresh Tokens | Stateless access tokens, multi-device session support |
| Linter | Biome | Fast, opinionated, no config sprawl |
| Testing | Vitest + Fast-check + Supertest | Unit + PBT + functional HTTP integration tests |

---

## Deep Dives (coming soon)
- → *Deep dive 00: [Case Study — Multi-Tenant PostgreSQL Architecture](#)* (coming soon)
- → *Deep dive 01: [Case Study — Plugin Engine Design](#)* (coming soon)

## Contact
If you'd like to give me feedback or get in touch with me, you can hit me on X at [abu_bilaall](https://x.com/abu_bilaall). Thank you.
