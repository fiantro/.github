<p align="center">
  <a href="https://fiantro.com/"><img src="https://fiantro.com/og.png" alt="Fiantro: crypto and fiat banking on one platform" width="720"></a>
</p>

# Fiantro

**Crypto and fiat banking on one platform for licensed fintechs.**

Fiantro is a ready core banking platform for e-money institutions, payment institutions and crypto-asset service providers. It includes IBAN accounts, payments, crypto wallets, cards, a back office and a double-entry ledger built to pass a regulator's review, with AI agents on Claude.

🌐 [fiantro.com](https://fiantro.com/) · ✉️ [info@fiantro.com](mailto:info@fiantro.com) · 📅 [Request a demo](https://fiantro.com/#demo)

---

## What the platform covers

| Module | What it does |
| --- | --- |
| **Client cabinet** | Web and mobile, under your brand: IBAN accounts, wallets, transfers, exchange, cards, statements, 2FA |
| **Back office** | KYC, payments, AML alerts, tariffs, treasury, reconciliation, roles and an audit trail |
| **Ledger** | Double entry for crypto and fiat in one book; balances change only in the database |
| **Crypto** | Wallets through custodians, deposits, withdrawals with four-eyes approval, KYT, Travel Rule |
| **Fiat** | EUR, USD, CHF, GBP and other currency accounts; SEPA, SEPA Instant, SWIFT, internal transfers, FX |
| **AML** | Rules changed only with a second signature, alerts, AML hold and returns |

## Built around EU rules

MiCA · PSD2 · AMLR · Travel Rule (IVMS101) · ISO 20022 · ISO 4217 · DAC8 / CARF

Your company holds the licence. Fiantro is software that covers the IT requirements and provides the technical documents a regulator asks for.

## Stack

- **Apps:** React, Vite, TanStack Router and Query, Tailwind CSS, installable PWA
- **API:** Node.js, TypeScript, NestJS on Fastify, shared Zod contracts
- **Data:** PostgreSQL with Drizzle ORM, exact decimal amounts, money invariants enforced by database triggers
- **Reliability:** transactional outbox, job queue with leases and retries, idempotency keys on every money command
- **Security:** envelope encryption with AWS KMS or HashiCorp Vault, 2FA, role-based access, append-only audit trail

Providers (custody, KYT, banks and payment rails, card issuing, FX rates) connect through adapters, each with its own sandbox simulator.

## How it is delivered

- **Fiantro cloud:** a dedicated instance with its own database and encryption keys, run and updated by us
- **Your cloud:** AWS, Google Cloud or Azure in your account and region, on the Enterprise plan under a licence agreement
- **Source licence:** for large teams, by separate agreement

Pricing is on request.

## Source code

The platform source code is private. Repositories in this organization contain only public material about Fiantro. A technical pack covering architecture, data flows and security controls is available under NDA for due diligence.

---

Read about Fiantro in other languages: [English](https://fiantro.com/) · [Русский](https://fiantro.com/ru/) · [Español](https://fiantro.com/es/) · [Português](https://fiantro.com/pt/) · [Français](https://fiantro.com/fr/) · [Deutsch](https://fiantro.com/de/) · [العربية](https://fiantro.com/ar/) · [हिन्दी](https://fiantro.com/hi/)
