# Mneti

Billing, customer management and network automation for Wi-Fi and internet providers in Kenya, built as a multi-tenant SaaS.

This repository is a public overview. The source code is in a private repository.

![Packages page in the tenant dashboard](screenshots/packages.png)

## The problem

Small ISPs, hotspot operators, hotels, schools and apartment blocks sell internet access every day. Most of them track customers in spreadsheets, collect M-Pesa payments by hand and log into the router to switch people on and off. Mneti gives each of these businesses its own workspace that does that work for them.

## What it does

- **Customers and packages.** Customer records with account numbers and M-Pesa phone numbers, CSV import and export. Hotspot time passes and monthly PPPoE plans with price, duration, speed and data cap.
- **Vouchers.** Printable batches of hotspot codes, loaded straight onto the router, with uptime and data limits.
- **Invoices and payments.** Invoices, a payments ledger with a strict state machine, oldest-first settlement, credit, reversal and customer statements.
- **Billing automation.** Every 15 minutes a scheduler creates renewal invoices, cuts off customers after a grace period, reconnects them when they pay and sends reminders.
- **MikroTik integration.** An adapter built on its own RouterOS API client pushes speed profiles, PPPoE logins and hotspot users to the router. It supports API-SSL with certificate pinning, and failed changes are recorded and retried instead of being lost.
- **M-Pesa.** Customers buy hotspot time by STK push on a branded portal page. The money goes straight to the business's own till or paybill, using its own Daraja keys. Payments are confirmed on the server, never trusted from the browser.
- **Staff and security.** Role-based permissions, an audit log of every change, encrypted router passwords, and a Super Admin area for approving businesses.

![Customers page](screenshots/customers.png)

## How it is built

A modular monolith sized for one inexpensive server.

```mermaid
flowchart LR
    B[Browser] --> N[Nginx]
    N -->|/api/*| A[FastAPI API]
    N -->|everything else| W[Next.js web app]
    A --> P[(PostgreSQL<br/>row-level security)]
    A --> R[(Redis)]
    C[Celery worker and scheduler] --> P
    C --> R
    A --> M[MikroTik routers]
    A --> D[M-Pesa Daraja]
```

| Layer | Technology |
|---|---|
| API | Python 3.12, FastAPI, async SQLAlchemy 2, Alembic, Pydantic v2 |
| Database | PostgreSQL 17, one database, tenants isolated by row-level security |
| Jobs | Celery worker and beat, Redis 7 |
| Web | Next.js 16, TypeScript, Tailwind CSS v4, shadcn/ui, TanStack Query |
| Delivery | Docker Compose, Nginx |

A few decisions worth noting:

- **Tenant isolation in the database.** Every tenant table has a row-level security policy, and the app connects as a non-owner role, so PostgreSQL filters rows by tenant even if application code forgets a `WHERE tenant_id = ...`.
- **Routers only through adapters.** Router changes go through an adapter interface that takes structured values, never raw commands. A clearly labelled simulated router is used in development and tests.
- **Honest testing status.** The project keeps a record of what has been verified and how, and what has not.

## Testing

- About 230 backend tests run against a real PostgreSQL database, plus frontend unit tests and Playwright end-to-end tests on desktop and mobile.
- The MikroTik adapter is tested against a fake RouterOS API server, and by hand on RouterOS 7.24.6 and 6.49.19 virtual routers (CHR) with real PPPoE and hotspot clients.

## Status

Work in progress, not yet in production.

| Area | State |
|---|---|
| Accounts, tenants, roles, audit, Super Admin, marketing site | Built and tested |
| Customers, packages, vouchers, invoices, payments, billing automation | Built and tested |
| MikroTik RouterOS adapter | Built; tested on virtual routers. No physical router yet |
| M-Pesa STK push and hotspot portal | Built; tested against a fake Daraja only, not the Daraja sandbox or a real payment |
| TP-Link Omada, SNMP monitoring, SMS, service marketplace, SaaS billing | Planned |

## Author

Bakari Salim Mahaba · [Portfolio](https://mahaba254002.github.io/portfolio/)
