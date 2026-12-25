# Binaah (formerly Cooplon)

> **The API docs for a multi-tenant cooperative management platform designed for halal cooperatives in Nigeria.**

[![TypeScript](https://img.shields.io/badge/TypeScript-6.x-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-22.x-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-database-4169E1?logo=postgresql&logoColor=white)](https://postgresql.org/)
[![Drizzle ORM](https://img.shields.io/badge/Drizzle-ORM-C5F74F?logo=drizzle&logoColor=black)](https://orm.drizzle.team/)
[![OpenAPI](https://img.shields.io/badge/OpenAPI-3.1-6BA539?logo=openapiinitiative&logoColor=white)](./docs/openapi.yaml)
[![API Docs](https://img.shields.io/badge/API-docs-6366f1?logo=swagger&logoColor=white)](https://abu-bilaall.github.io/binaah)
[![Frontend](https://img.shields.io/badge/Frontend-live-0070f3?logo=vercel&logoColor=white)](https://binaah.vercel.app)
[![Status](https://img.shields.io/badge/status-actively%20in%20development-orange)](https://github.com/abu-bilaall/binaah)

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

**[→ View Interactive API Docs](https://abu-bilaall.github.io/binaah)**

**[→ Try the Frontend](https://binaah.vercel.app)**

The documentation covers sign-in, registering a co-op, joining as a member, bylaws, officers and their sign-offs, loans and repayments, virtual accounts, subscriptions, and more. No server setup required, you can browse it directly in your browser.

---

## Key Features (v1)

**For the co-op**

- **Self-service registration** — A co-op registers online and opens once Paystack confirms its first year's payment. It pays for the number of members it has, and can pay for more during the year
- **Bylaws** — Each co-op runs on its own. Officers answer a questionnaire about how the co-op saves, lends and admits members, read the answers back in plain sentences, and can try a loan for a made-up member. Signing puts them into effect: the savings scheme, member categories, loan products and joining requirements
- **Two-person control** — Where a co-op has two or more active officers, new bylaws, new officers, role changes and the co-op's bank account all wait for a second officer to confirm

**For members**

- **Joining step by step** — Members join by invite, then see what is left to do: details, documents, guarantors, a referrer or fees, depending on what their co-op asks for
- **Virtual accounts** — Each approved member gets a dedicated Paystack account number to pay into, once their identity is confirmed
- **Loans** — Members see the repayment schedule, the most they can borrow, and every reason they would be refused before they apply. Each loan product says how many officers must sign off, and which roles may. The co-op then pays the loan out by bank transfer, outside the platform
- **Repayments** — Co-ops choose whether a member's transfer clears their loan first, or only what is due, with the rest going to savings

**Under the hood**

- **Multi-tenant architecture** — Each cooperative is an isolated PostgreSQL schema
- **Three auth contexts** — Members, officers, and platform staff. Platform staff cannot open a co-op's loans, contributions or transactions
- **Bylaws become enforced terms** — Signed answers are compiled into loan products, member categories and a savings scheme, applied in one transaction. Each loan product enforces its own limits, guarantors and repayment schedule, and a refusal lists every unmet reason at once
- **Double-entry ledger** — Membership fees, contributions, loan payouts, repayments and refunds are each posted as a balanced journal entry, in the same database transaction as the record itself
- **Audit trail** — Who signed the bylaws and who confirmed them, the terms each loan was approved on, transaction logs, and a record of changes made by platform staff
- **Halal by design** — Loans are interest-free. Profit-sharing, the permissible alternative, is planned but not built yet

---

## Usage

**🚧 Active Development** — This project is under active development. The frontend at [https://binaah.vercel.app](https://binaah.vercel.app) is the current interface. The API spec here is the source of truth for backend capabilities.

---

## Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Runtime | Node.js 22 (LTS) | Stable, widely supported |
| Language | TypeScript 6 (strict mode) | Type safety across the full codebase |
| Framework | Express 5 | Minimal, composable, well-understood |
| ORM | Drizzle ORM | Type-safe queries, schema-first, migration-aware |
| Database | PostgreSQL | JSONB, schema isolation, beast at scale |
| Validation | Zod | Runtime schema validation with TypeScript inference |
| Auth | JWT + Refresh Tokens | Stateless access tokens, multi-device session support |
| Payments | Paystack | Dedicated virtual accounts, identity checks, subscription payments |
| Linter | Biome | Fast, opinionated, no config sprawl |
| Testing | Vitest + Fast-check + Supertest | Unit + PBT + functional HTTP integration tests |

---

## Deep Dives (coming soon)

- → *Deep dive 00: [Case Study — Multi-Tenant PostgreSQL Architecture](#)* (coming soon)
- → *Deep dive 01: [Case Study — Turning a Co-op's Bylaws into Enforced Terms](#)* (coming soon)

---

## Contact

If you'd like to give me feedback or get in touch with me, you can hit me on X at [abu_bilaall](https://x.com/abu_bilaall). Thank you.