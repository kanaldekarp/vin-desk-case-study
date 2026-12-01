# Vin Desk: Service Centre Management System

> **Case study.** Vin Desk is a production system built for a private client, so its source code is not public. This repository describes the problem, the architecture and the main engineering decisions. A code walkthrough is available on request.

**Status:** Live in production since late 2026 at a Force Motors dealership's service centre ([live site](https://positivesales.online/login), sign-in restricted to staff)
**Users:** 4 staff (service manager, inventory, administration), roughly 5 to 6 invoices issued per day
**Team:** Co-developed by [Priyanshu Kanaldekar](https://github.com/kanaldekarp) and one other engineer, both working across the full stack

---

## The problem

Before Vin Desk, the service centre tracked each vehicle visit on paper job cards and a spreadsheet. As a result:

- the stock count didn't match what had actually been used on jobs,
- invoices took a long time to produce and were hard to send to customers, and
- managers couldn't easily see which jobs were waiting on parts, mechanics or approval.

## What it does

Vin Desk covers a vehicle's whole visit to the service centre:

1. **Reception:** search a vehicle by registration or register a new customer, then create a job card and assign a mechanic
2. **Inspection:** record recommended repairs, labour operations, priority and the spare parts needed
3. **Parts and inventory:** request stock from inventory, then issue, receive and return parts; every change is recorded as a stock movement and logged
4. **Estimates:** optionally send a quote for the customer to approve
5. **Invoicing:** produce GST invoices with PDFs and sequential invoice numbers
6. **Delivery:** send each invoice automatically by email, SMS and WhatsApp with a secure customer link that needs no sign-in
7. **Payments and handover,** plus payment and service reminders
8. **Reports:** a dashboard, per-mechanic turnaround and labour billed

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Python, FastAPI, SQLAlchemy 2, Alembic, Pydantic, PostgreSQL |
| Frontend | React, TypeScript, Vite, Tailwind CSS, TanStack Query and Table, React Hook Form + Zod, Recharts |
| Auth | JWT access tokens, rotating refresh tokens, bcrypt |
| Integrations | SMTP email, MSG91 SMS, WhatsApp, Google Sheets |
| Testing | Pytest on a real PostgreSQL database, Vitest + Testing Library |
| Deployment | Docker Compose, Caddy (HTTPS), Oracle Cloud |

## Architecture

```mermaid
flowchart LR
    subgraph Browser
        SPA["React + TypeScript SPA"]
        PUB["Customer invoice page<br/>(signed link, no sign-in)"]
    end
    subgraph Backend["FastAPI application"]
        API["API routers"]
        SVC["Business services"]
        INT["Provider adapters"]
        WRK["Delivery worker"]
    end
    DB[("PostgreSQL")]
    EXT["Email / SMS / WhatsApp providers"]

    SPA -- "HTTPS, Bearer JWT" --> API
    PUB -- "signed token" --> API
    API --> SVC --> DB
    WRK -- "claims outbox rows<br/>FOR UPDATE SKIP LOCKED" --> DB
    WRK --> INT --> EXT
    EXT -. "HMAC-signed delivery receipts" .-> API
```

The routers stay thin: each one checks permissions, calls a service, commits and returns the response. The business rules live in services, for example the job state machine, inventory, billing and delivery. External providers sit behind one adapter interface, so development uses simulators that write messages to a local outbox instead of sending them.

## Main engineering decisions

### 1. Reliable invoice delivery with a transactional outbox
Finalising an invoice never calls an external provider. Everything happens in one database transaction: lock the invoice, check that nothing blocks billing, allocate the invoice number, issue the customer link, and add one delivery row per channel. A background worker then:

- claims due rows with `SELECT ... FOR UPDATE SKIP LOCKED`, so two workers can never send the same message,
- sends each message without holding a lock, then records the result in a separate transaction,
- retries temporary failures with exponential backoff (capped at six hours) and alerts managers after a permanent failure, and
- passes one idempotency key to the provider on every attempt, and ignores duplicate delivery-receipt webhooks.

**Known limit, documented on purpose:** if the worker crashes after a provider accepts a message but before the result is saved, the message is retried. The repeat is only suppressed if that provider honours idempotency keys, which not all SMS and SMTP providers do.

### 2. Permissions enforced at the API, not only in the UI
Permissions are defined once in code, synced into the role tables, and checked by a dependency on every endpoint. The frontend hides actions a role can't use, but the API is the authority. Every request reloads the user, so deactivating an account or changing a role takes effect immediately. Every administrator action is written to the audit log.

### 3. Secure sessions
Access tokens expire after 30 minutes and are kept in memory only. Refresh tokens are single-use, rotate on every refresh, and live in an `httpOnly`, `SameSite=Strict` cookie restricted to the auth routes. Demo accounts are refused at sign-in in production.

### 4. Fitting how the workshop already works
The parts catalogue syncs automatically from the workshop's existing Google Sheet. Staff keep editing the spreadsheet they know; the app picks up changes every 30 seconds, the import is safe to re-run, and any stock adjustment is audited.

## Testing

- **65 backend tests** against a real PostgreSQL database, with the schema built from the actual migrations, including concurrency tests for stock and invoice numbering
- **A 19-step end-to-end test** that drives a complete vehicle visit through the HTTP API
- A safety check that fails any test which tries to open a real SMTP connection or call an SMS gateway
- **Frontend** unit and component tests (Vitest + Testing Library), plus a live smoke test that renders every page for every role

## Screenshots

_Coming soon (taken with demo data only)._

---

*Priyanshu Kanaldekar: [LinkedIn](https://linkedin.com/in/priyanshu-kanaldekar-87961b294)*
