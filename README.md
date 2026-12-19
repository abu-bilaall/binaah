# Binaah (formerly Cooplon)

> **The API docs for a multi-tenant cooperative management platform designed for halal cooperatives in Nigeria.**

[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-22.x-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://postgresql.org/)
[![Drizzle ORM](https://img.shields.io/badge/Drizzle-ORM-C5F74F?logo=drizzle&logoColor=black)](https://orm.drizzle.team/)
[![OpenAPI](https://img.shields.io/badge/OpenAPI-3.1-6BA539?logo=openapiinitiative&logoColor=white)](./openapi.yaml)
[![API Docs](https://img.shields.io/badge/API-docs-6366f1?logo=swagger&logoColor=white)](https://abu-bilaal.github.io/binaah)
[![Frontend](https://img.shields.io/badge/Frontend-live-0070f3?logo=vercel&logoColor=white)](https://binaah.vercel.app)
[![Status](https://img.shields.io/badge/status-actively%20in%20development-orange)](https://github.com/abu-bilaal/binaah)

---

## Description

Binaah is a multi-tenant cooperative management platform designed for Halal cooperatives in Nigeria. Most Nigerian cooperatives still run on pen and paper ledgers, making contribution tracking, loan management, and member oversight error-prone and difficult to scale as membership grows. The existing digital solutions aren't designed for their context or price point.

---

## Motivation

I was approached by a friend to help build the backend for a cooperative management platform after he had validated the problem with a family friend. At the time, I lacked the skills to build a backend system capable of handling financial operations at that level of complexity. I was honest with him about where I stood and he understood, but I made a commitment to myself to build it as my capstone project on [boot.dev](https://www.boot.dev).

So here we are.

My friend and I are actively working to bring this to market. The **frontend is now live** at [https://binaah.vercel.app](https://binaah.vercel.app). What is public is the OpenAPI specification: a full documentation of the API's endpoints, request/response shapes, and authentication requirements. This gives a clear picture of the system's scope and design.

---

## Quick Start

The full API specification is documented in [`openapi.yaml`](./docs/openapi.yaml) (OpenAPI 3.1).

**[→ View Interactive API Docs](https://abu-bilaal.github.io/binaah)**

**[→ Try the Frontend](https://binaah.vercel.app)**

The documentation covers authentication flows, the policy engine (vocabulary, rules, rule change history), tenant onboarding, loans state management, virtual accounts, and more. No server setup required, you can browse it directly in your browser.

---

## Key Features (v1)

- **Multi-tenant architecture** — Each cooperative is an isolated PostgreSQL schema
- **Three auth contexts** — Members, cooperative admins, and platform staff
- **Policy engine** — Declarative rules at evaluation points (`loan.approval.requested`, `membership.activation.requested`, etc.) with vocabulary items (loan products, contribution schemes, membership tiers)
- **Halal-compliant** — Interest-free loans only; profit-sharing as the permissible alternative
- **Virtual accounts** — Paystack-powered dedicated virtual accounts per member for contributions
- **Loan lifecycle** — Application → policy-gated approval → manual disbursement → repayment tracking
- **Audit trail** — Policy change history, loan policy snapshots at approval, transaction logs

---

## Usage

**🚧 Active Development** — This project is under active development. The frontend at [https://binaah.vercel.app](https://binaah.vercel.app) is the current interface. The API spec here is the source of truth for backend capabilities.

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
- → *Deep dive 01: [Case Study — Policy Engine Design](#)* (coming soon)

---

## Contact

If you'd like to give me feedback or get in touch with me, you can hit me on X at [abu_bilaall](https://x.com/abu_bilaall). Thank you.