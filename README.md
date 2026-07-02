# Cooplon

> **Multi-tenant SaaS backend for halal cooperative financial management in Nigeria.**

[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-22.x-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://postgresql.org/)
[![Drizzle ORM](https://img.shields.io/badge/Drizzle-ORM-C5F74F?logo=drizzle&logoColor=black)](https://orm.drizzle.team/)
[![OpenAPI](https://img.shields.io/badge/OpenAPI-3.1-6BA539?logo=openapiinitiative&logoColor=white)](./openapi.yaml)
[![API Docs](https://img.shields.io/badge/API-docs-6366f1?logo=swagger&logoColor=white)](https://abu-bilaal.github.io/cooplon)
[![Status](https://img.shields.io/badge/status-actively%20in%20development-orange)](https://github.com/abu-bilaal/cooplon)

---

## What is Cooplon?

Cooperative societies in Nigeria manage millions of naira in member savings and interest-free loans — often from a WhatsApp group and a paper ledger. When records are lost or disputes arise, members bear the cost.

Cooplon gives cooperative societies a proper backend: multi-tenant, schema-isolated, with a policy engine flexible enough to accommodate the diverse bylaws of different cooperatives. It is Sharia-compliant by design — no interest (riba), no ambiguity.

---

## The Interesting Architecture Decisions

This is not a tutorial CRUD app. Here are the decisions worth reading about.

### 1. Schema-per-Tenant Isolation (Not Row-Level Security)

Every cooperative that onboards gets its own isolated PostgreSQL schema (e.g., `tenant_alnoor`, `tenant_barakah`). Tables are identical across schemas — the isolation is at the database level, not the application level.

```
Database: cooplon_prod
├── public              ← Platform-level: tenants, platform admins, plugin registry
├── tenant_alnoor       ← Al-Noor Cooperative: members, loans, contributions, plugins...
└── tenant_barakah      ← Barakah Savings: completely isolated, same table structure
```

**Why not row-level security?** Row-level security (RLS) keeps all tenants in the same table and relies on Postgres policies to filter correctly. A bug in a policy silently exposes one tenant's data to another. Schema isolation makes cross-contamination physically impossible — a query in `tenant_alnoor` cannot reach `tenant_barakah` even if the application code is wrong.

**Why not a separate database per tenant?** Cost and operational overhead. A new Postgres instance per cooperative isn't viable at this price point. Schema isolation gives the same security guarantees with a single managed database.

At runtime, the active tenant schema is resolved from the request subdomain and injected into every query via Drizzle ORM's `withTenantSchema` helper:

```typescript
// Every tenant query looks like this — never a raw table reference
const tenantDb = withTenantSchema(schemaName);
const members = await tenantDb.select().from(tenantTables.members);
```

→ *Deep dive: [Case Study — Multi-Tenant PostgreSQL Architecture](#)* (coming soon)

---

### 2. A Code-First Policy Plugin Engine

Different cooperatives have different bylaws. One may require two guarantors on every loan. Another may cap loans at 3× the member's contribution balance. Another may suspend loan eligibility during specific months.

Rather than building these as hard-coded conditional branches (which turn into maintenance nightmares), Cooplon implements a **hook-based plugin engine**:

- Plugins are TypeScript objects that implement named lifecycle hooks: `beforeLoanApproval`, `afterLoanDisbursed`, `afterRepaymentReceived`, etc.
- All plugin code ships with the application and is registered in a central `Map<slug, Plugin>` at compile time. There is no dynamic code loading — security first.
- Activation is per-tenant: a cooperative's enabled plugins are stored in `tenant_plugins` with a JSONB config column.
- Config is validated at the API boundary using **Zod-generated JSON Schemas**, so bad configs never reach plugin logic.

```
Loan approval request
        ↓
Service layer calls runHook("beforeLoanApproval", ctx)
        ↓
Runner iterates over this tenant's enabled plugins
        ↓
loan:basic     → checks min contribution months
loan:guarantor → validates guarantor list
        ↓
Any plugin can abort the operation by throwing — loan is rejected
```

This architecture allows new business rules to be added as new plugin files, without touching existing service code, and without affecting any tenant that hasn't activated the plugin.

→ *Deep dive: [Case Study — Plugin Engine Design](#)* (coming soon)

---

### 3. Three Independent Authentication Contexts

Most multi-tenant SaaS systems have two auth layers: users and admins. Cooplon has three, and for good reason:

| Context | Actor | Scope |
|---|---|---|
| `memberAuth` | Cooperative members | Access own profile, loans, contributions |
| `adminAuth` | Cooperative admins (chairman, treasurer) | Manage their cooperative's members and finances |
| `platformAuth` | Cooplon staff | Manage all cooperatives, onboard new tenants |

Each context has separate JWT issuance, separate middleware, and separate Postgres tables. A member token physically cannot reach a platform admin endpoint — it's not just a permission check, the middleware pipeline rejects it before the route handler runs.

---

### 4. Halal by Design

This is not a compliance checkbox. Every financial workflow in Cooplon is designed around interest-free principles:

- **No interest fields** exist anywhere in the schema. There is no `interest_rate`, no `penalty_rate`.
- **Loans are disbursed at face value** and repaid at face value. The cooperative earns nothing on loans — this is the Islamic model.
- **Profit sharing** (the permissible alternative for cooperative surplus) is planned for a future iteration.

---

## API Documentation

The full API specification is documented in [`openapi.yaml`](./openapi.yaml) (OpenAPI 3.1, ~2900 lines).

**[→ View Interactive API Docs](https://abu-bilaal.github.io/cooplon)**

The documentation covers authentication flows, all CRUD operations, the plugin activation lifecycle, tenant onboarding, and Paystack webhook handling. No server setup required — browse it directly in your browser.

---

## Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Runtime | Node.js 22 (LTS) | Stable, widely supported |
| Language | TypeScript (strict mode) | Type safety across the full codebase |
| Framework | Express.js | Minimal, composable, well-understood |
| ORM | Drizzle ORM | Type-safe queries, schema-first, migration-aware |
| Database | PostgreSQL 16 | JSONB, schema isolation, proven at scale |
| Validation | Zod | Runtime schema validation with TypeScript inference |
| Auth | JWT + Refresh Tokens | Stateless access tokens, multi-device session support |
| Linter | Biome | Fast, opinionated, no config sprawl |
| Testing | Vitest + Supertest | Unit + functional HTTP integration tests |

---

## Local Setup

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

## Development Seed Credentials

All seeded accounts use the password `password123`.

### Al-Noor Cooperative (`X-Tenant-Subdomain: alnoor`)

| Role | Email / Phone |
|---|---|
| Chairman (Admin) | `chairman@alnoor.cooplon.com` |
| Fatima (Member) | `+234800000011` |
| Ali (Member) | `+234800000021` |

### Barakah Savings Society (`X-Tenant-Subdomain: barakah`)

| Role | Email / Phone |
|---|---|
| Chairman (Admin) | `chairman@barakah.cooplon.com` |
| Fatima (Member) | `+234800000012` |

### Platform Admin

| Role | Email |
|---|---|
| Super Admin | `admin@cooplon.com` |

---

## Key Commands

| Command | Description |
|---|---|
| `npm run dev` | Start dev server with hot-reload |
| `npm run check` | Biome linter + formatter |
| `npm run typecheck` | TypeScript strict mode check |
| `npm run test:unit` | Isolated unit test suite |
| `npm run test:functional` | Full HTTP integration tests |
| `npm run db:generate:public` | Generate public schema migrations |
| `npm run db:generate:tenant` | Generate tenant schema migrations |

---

## Project Status

**🚧 Active Development** — This project is under active development. The core authentication, member management, contribution tracking, loan lifecycle, virtual accounts, and plugin engine are implemented. The loans feature and extended platform admin tooling are in progress.

The API contract (`openapi.yaml`) is the source of truth. Endpoints documented there are either implemented or in progress — implementation status is noted per-tag in the spec.

Follow this repo — meaningful commits land regularly.

---

## Background

This started as a Capstone project during a backend engineering bootcamp. It has since evolved into a real product targeting the Nigerian cooperative finance market. The codebase reflects that transition — it was built to learn, but is being hardened to ship.

---

*Built by [Abu Bilaal](https://github.com/abu-bilaal)*
