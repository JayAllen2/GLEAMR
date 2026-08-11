# Gleamr

A multi-tenant SaaS for cleaning businesses: each company gets its own
branded booking portal for customers, plus an internal dashboard for
scheduling, CRM, and invoicing.

**Stack**: Next.js 16 (App Router) + React 19 + TypeScript, Prisma +
PostgreSQL, Auth.js (credentials), Tailwind CSS + Radix UI.

## How it's organized

- **`/portal/[tenantId]`** — the public-facing side. Customers pick a service
  and book a time slot for a specific cleaning company's tenant.
- **`/app/[tenantId]`** — the operator side: dashboard, schedule, CRM, and
  invoices for that company's staff.
- **`/admin`** — cross-tenant administration.
- **`(marketing)`** — the public marketing site.

## Data model

`Tenant` (a cleaning company, with its own branding/logo/color) owns
`Service`s, `User`s (OWNER/ADMIN/CLIENT roles), `Booking`s, and `Invoice`s.
A booking ties a client to a service and a time slot; an invoice is generated
against a booking with its own status lifecycle (draft → sent → paid → void).
Every query is scoped by `tenantId`, so one deployment serves any number of
independent cleaning businesses without cross-tenant leakage.

## Setup

```bash
npm install
# set DATABASE_URL (Postgres) and Auth.js env vars, then:
npx prisma migrate dev
npm run dev
```

## TODO

- [ ] Payment processing on the invoice flow (currently status-only)
- [ ] Recurring/repeat bookings
- [ ] Tenant-level branding applied to the portal theme at runtime
