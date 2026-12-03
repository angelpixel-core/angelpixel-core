<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="Angel Szymczak — Senior Backend & Platform Engineer" src="./assets/banner-dark.svg" width="100%" />
</picture>

> **I design and build software systems that remain reliable when the real world becomes unreliable.**

Senior Backend & Platform Engineer and End-to-End Solutions Builder focused on **payments, financial ledgers, multi-tenant identity, conversational AI platforms, and cloud infrastructure**. I turn complex business workflows into explicit, auditable, and resilient systems—bridging executive product outcomes with production-grade architecture.

[Portfolio](https://angelszymczak.vercel.app) · [LinkedIn](https://linkedin.com/in/angelszymczak) · [Email](mailto:angel.szymczak@hotmail.com) · `Remote · US / EU / LATAM`

---

## Flagship Ecosystems

### 1. Payments & Developer SDK
[![OpenAPI v1](https://img.shields.io/badge/OpenAPI-v1_YAML-24292f?style=flat)](https://github.com/angelpixel-core/payment-platform/blob/main/apps/payment-sandbox/docs/openapi/v1/payment-sandbox.v1.yaml)
[![Swagger UI](https://img.shields.io/badge/Swagger_UI-Live-24292f?style=flat)](https://angelpixel-core.github.io/payment-platform/)
[![Ruby SDK](https://img.shields.io/badge/Ruby_SDK-Zero_Deps-24292f?style=flat)](https://github.com/angelpixel-core/payment-ruby-sdk)
[![YARD Docs](https://img.shields.io/badge/YARD_Docs-Live-24292f?style=flat)](https://angelpixel-core.github.io/payment-ruby-sdk/)

- **Business Value:** Standards-aware payment processing, settlement, signed webhooks, and frictionless merchant/platform integration.
- **Architecture & Engineering:** Go sandbox API ([`payment-platform`](https://github.com/angelpixel-core/payment-platform)) with versioned OpenAPI contracts and contract tests, paired with a zero-dependency Ruby client ([`payment-ruby-sdk`](https://github.com/angelpixel-core/payment-ruby-sdk)) implementing Hexagonal Ports & Adapters, CQRS, Circuit Breaker, Redis Transactional Inbox, and ActiveRecord reconciliation snapshots.

---

### 2. Financial Core & Automated Reconciliation
[![Swagger v1](https://img.shields.io/badge/Swagger-v1_YAML-24292f?style=flat)](https://github.com/angelpixel-core/financial-core-simulator/blob/main/apps/admin/swagger/v1/swagger.yaml)

- **Business Value:** Auditable accounting integrity, multi-source FX enrichment (BCRA, Binance, manual uploads), and automated discrepancy detection across payment rails.
- **Architecture & Engineering:** Deterministic Ruby/Rails financial engine ([`financial-core-simulator`](https://github.com/angelpixel-core/financial-core-simulator)) with Packwerk domain boundaries, SHA256 replayable runs, and Avo backoffice, complemented by a Python/DuckDB/Polars cross-border reconciliation pipeline ([`proj-01-reconciliation`](https://github.com/angelpixel-core/data-analytics-and-machine-learning-lab/tree/main/projects/proj-01-reconciliation)).

---

### 3. Enterprise AI Conversation Platform
[![OpenAPI ReDoc](https://img.shields.io/badge/OpenAPI-ReDoc_Live-24292f?style=flat)](https://angelpixel-core.github.io/ai-conversation-platform/)

- **Business Value:** Production-ready conversational AI services with real-time token streaming, multi-tenant governance, and an interactive operations console.
- **Architecture & Engineering:** Python/FastAPI core ([`ai-conversation-platform`](https://github.com/angelpixel-core/ai-conversation-platform)) built with Clean Architecture (DDD), CQRS, Transactional Outbox, SSE streaming, and SQL Server persistence, paired with a Next.js 14 / TypeScript Clean Architecture portal ([`ai-conversation-platform-portal`](https://github.com/angelpixel-core/ai-conversation-platform-portal)).

---

### 4. Commerce, Billing & Identity Core
[![Identity OpenAPI](https://img.shields.io/badge/Identity-OpenAPI_YAML-24292f?style=flat)](https://github.com/angelpixel-core/identity-service/blob/main/docs/openapi.yaml)
[![TypeScript SDK](https://img.shields.io/badge/SDK-TypeScript-24292f?style=flat)](https://github.com/angelpixel-core/identity-service/tree/main/sdks/typescript)
[![Order OpenAPI](https://img.shields.io/badge/Orders-OpenAPI_Spec-24292f?style=flat)](https://github.com/angelpixel-core/order-processor/blob/main/spec/contracts/api/openapi/submissions_openapi_spec.rb)
[![Terraform IaC](https://img.shields.io/badge/IaC-Terraform-24292f?style=flat)](https://github.com/angelpixel-core/identity-service/tree/main/infrastructure/terraform)

- **Business Value:** End-to-end commercial backbone covering multi-tenant access control, order intake and fulfillment, and event-driven invoicing.
- **Architecture & Engineering:**
  - [`identity-service`](https://github.com/angelpixel-core/identity-service) — TypeScript/Express/PostgreSQL multi-tenant IAM using Vertical Slice + Hexagonal DDD, TypeScript SDK, and Azure Terraform modules.
  - [`order-processor`](https://github.com/angelpixel-core/order-processor) — Modular Rails + Packwerk monolith (`identity`, `catalog`, `ordering`, `fulfillment`, `payments`, `billing`) with ActionCable and Render Terraform IaC.
  - [`invoice-platform`](https://github.com/angelpixel-core/invoice-platform) — Strict TypeScript/NestJS 11 + Fastify + Vue 3 SaaS PoC with Redis cache-aside and AWS SQS Transactional Outbox ([API spec](https://github.com/angelpixel-core/invoice-platform/blob/main/docs/engineering-and-delivery-guide.md)).

---

## Ecosystem Architecture Map

```mermaid
flowchart TD
    subgraph Commerce["Commerce and Financial Flow"]
        Identity["Identity Service (IAM)"] --> Orders["Order Processor (Rails)"]
        Orders --> Invoicing["Invoice Platform (NestJS)"]
        Orders --> Payments["Payment Platform (Go)"]
        SDK["Payment Ruby SDK"] -.-> Payments
        Payments --> Ledger["Financial Core Simulator"]
        Ledger --> Recon["Reconciliation (DuckDB)"]
    end

    subgraph AIPlatform["AI Conversation Platform"]
        Portal["AI Operations Portal (Next.js)"] --> AI["AI Conversation API (FastAPI + SSE)"]
    end
```

---

## Additional Platforms, Tooling & Labs

| Capability | Project | What it demonstrates | Stack |
| :--- | :--- | :--- | :--- |
| **Cloud & IaC** | [`portfolio-infra-aws`](https://github.com/angelpixel-core/portfolio-infra-aws) | Reproducible multi-stack (dev/prod) AWS delivery for a Next.js site with least-privilege IAM | Pulumi · TypeScript · S3 · CloudFront · ACM · Route53 |
| **Operations & Inventory** | [`hardware-store-inventory`](https://github.com/angelpixel-core/hardware-store-inventory) | Offline-first desktop POS with an immutable double-entry stock ledger (Kardex) and replenishment engine | Tauri v2 · Rust · React 19 · SQLite (WAL) |
| **Web3** | [`erc20-faucet-sol-dapp`](https://github.com/angelpixel-core/erc20-faucet-sol-dapp) | End-to-end EVM delivery: contracts, rate-limited faucet, wallet UX, on-chain event dashboard | Solidity · Foundry · Next.js · wagmi/viem |
| **Data & Applied ML** | [`data-analytics-and-machine-learning-lab`](https://github.com/angelpixel-core/data-analytics-and-machine-learning-lab) | Engineering-first analytics: idempotent, deterministic data products | Python · DuckDB · Polars · dbt · PostgreSQL |
| **Developer Experience** | [`dotfiles`](https://github.com/angelpixel-core/dotfiles) | Reproducible, secret-scanned workstation bootstrap (macOS, Linux mirror) | ZSH · WezTerm · tmux · 1Password CLI · GitHub Actions |
| **Developer Experience** | [`nvim`](https://github.com/angelpixel-core/nvim) | Modular multi-language editor setup with LSP, DAP and testing | Lua · lazy.nvim · LSP · DAP · Neotest |

---

## Engineering Principles

- **Design for failure** — retries, idempotency, outbox and circuit breakers are architecture, not afterthoughts.
- **Make state explicit** — workflows are modeled as states, transitions and invariants.
- **Correctness over cleverness** — deterministic, replayable and auditable, especially in financial systems.
- **Contracts first** — OpenAPI specs, typed SDKs and contract tests keep integrations honest.
- **Build for operability** — logging, CI/CD, IaC and recovery are part of the system.
- **Keep architecture proportional** — start simple; add complexity when the domain justifies it.

---

## Core Stack

| Area | Technologies |
| :--- | :--- |
| **Backend** | Go · Ruby / Rails · Python / FastAPI · TypeScript / NestJS / Express · Rust |
| **Frontend** | React · Next.js · Vue · Tauri |
| **Data & Messaging** | PostgreSQL · SQL Server · SQLite · Redis · AWS SQS · DuckDB · Polars |
| **Cloud & IaC** | AWS · Azure · Terraform · Pulumi · Docker · GitHub Actions |
| **Architecture** | DDD · Hexagonal · CQRS · Transactional Outbox · Event-Driven · Packwerk modular monoliths |
| **AI** | LLM streaming (SSE) · conversational platforms · structured agent tooling |

---

## Contact

Open to Senior / Staff / Principal Backend, Platform and Product Engineering roles, and to technically complex products in payments, financial infrastructure and AI.

- Portfolio: https://angelszymczak.vercel.app
- LinkedIn: https://linkedin.com/in/angelszymczak
- Email: angel.szymczak@hotmail.com
