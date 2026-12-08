# CuraNet — AI-Powered Essential Resource Sharing Platform

CuraNet is a demo-first healthcare resource-sharing and coordination platform for Mumbai and Thane. It helps people understand fictional essential-equipment examples, discover public NGO and CSR references, submit a clearly labelled Demo or Live enquiry, and gives verified coordinators a protected workspace for reviewing Live enquiries.

> **Important:** Demo catalogue records are fictional and informational. CuraNet is not a marketplace, allocator, referral service, medical-advice service, live-inventory system, or guarantee of eligibility, availability, partnership, funding, delivery, or allocation.

## What is in this repository

This repository contains the complete CuraNet application source and supporting project documentation:

- **Public React application** with the home experience, catalogue, product details, comparison, favourites, request workflow, NGO/CSR directory, accessibility controls, Demo/Live explanation, and not-found handling.
- **Demo catalogue data** containing exactly 30 fictional healthcare-equipment records for Mumbai and Thane, with categories, descriptions, illustrative images, specifications, features, locality, availability, inspection status, provider IDs, and model information.
- **Public directory data** containing 12 researched NGO and CSR references with official websites, source URLs, areas, activities, verification dates, and cautions. The directory does not claim partnership or current service availability.
- **Live enquiry workflow** for explicitly scoped Mumbai/Thane enquiries, including bounded validation, server-side persistence, rate limiting, post-commit coordinator notification, and safe confirmation messaging.
- **Protected coordinator dashboard** at `/admin/live` for verified coordinators and administrators, with permitted-region filtering, status updates, refresh, CSV export, and PDF export.
- **Authentication and authorization foundation** using the existing Manus OAuth/session integration, verified coordinator/admin roles, and partner-region authorization.
- **Database schema and migrations** using Drizzle ORM and MySQL-compatible SQL for users and Live enquiries.
- **Server runtime** using Express and tRPC, including auth, database, storage, notifications, LLM, map, image, voice, and platform helper modules inherited from the application foundation.
- **Design system and assets** including the CuraNet logo, responsive styles, medical category icons, illustrative product and reference images, accessibility states, and UI primitives based on Radix UI.
- **Testing and quality configuration** for TypeScript checking, Vitest tests, Prettier formatting, Vite builds, and the server bundle.
- **Deployment configuration** for a server-capable container and static Netlify publishing, with clear separation between public frontend configuration and protected server secrets.
- **Project research and delivery notes** in `plan.md`, `TODO.md`, `DIRECTORY_SOURCES.md`, `IMAGE_SOURCES.md`, and `MOBILE_AUDIT.md`.

## Product capabilities

### Public Demo experience

- Editorial civic-service interface designed for calm scanning and clear caveats.
- Senior-friendly controls for larger text and higher contrast; preferences persist locally in the browser.
- Catalogue browsing with search, category and location context, record detail views, comparison, and browser-local favourites.
- A request form that validates name, locality, region, phone, email, planning timeframe, preferred contact method, and context.
- Demo requests remain in the client experience and do not contact a real organisation, reserve equipment, or create an allocation.
- Public NGO/CSR directory with keyword search, organisation type and area filters, source links, official links, CSV download, and an NGO inquiry flow.

### Restricted Live experience

- Live mode starts with blank verified records and is distinct from the fictional Demo catalogue.
- Public users can submit a non-sensitive enquiry for Mumbai or Thane after client and server validation.
- Verified coordinators can see only enquiries in their permitted partner regions.
- Administrators can review all regions or a selected region.
- Enquiries can be filtered by region and status and moved through `new`, `reviewing`, `referred`, and `closed` states.
- Authorized users can download filtered CSV and PDF reports.
- Coordinator notification emails are sent only after a successful database insert and only when protected SMTP configuration and a secure dashboard URL are present.

## Routes

| Route | Purpose |
| --- | --- |
| `/` | Public CuraNet landing page and process explanation |
| `/browse` | Fictional Demo equipment catalogue |
| `/product/:id` | Fictional equipment record details |
| `/compare` | Compare selected Demo records |
| `/favourites` | Browser-local saved Demo records |
| `/request` | Demo or Live enquiry entry point |
| `/directory` | Public NGO and CSR reference directory |
| `/admin/live` | Protected Live coordinator dashboard |
| `*` | Accessible not-found page |

The crawler-visible route declarations are maintained in `client/public/manus-routes.json`.

## Technology stack

- **Frontend:** React 19, TypeScript, Vite, Wouter, TanStack React Query, tRPC client, React Hook Form, Radix UI, Lucide React, Framer Motion, Recharts, Tailwind CSS utilities, and custom CSS.
- **Backend:** Node.js, Express, tRPC, Zod validation, Manus OAuth/session helpers, Nodemailer, and server-side platform integrations.
- **Persistence:** Drizzle ORM with MySQL-compatible storage; schema definitions live in `drizzle/schema.ts` and migrations live in `drizzle/`.
- **Testing and tooling:** Vitest, TypeScript, Prettier, esbuild, Drizzle Kit, pnpm, and Docker.
- **Deployment:** `Dockerfile` for the server-capable runtime and `netlify.toml` for the public static shell.

## Repository structure

```text
.
├── client/
│   ├── index.html                 # Browser entry document
│   ├── public/                    # Static assets, logo, icons, images, CSV, route manifest
│   └── src/
│       ├── App.tsx                # Top-level route registration
│       ├── components/            # App shell, catalogue UI, request and inquiry modals, UI primitives
│       ├── data/                  # 30 Demo products and 12 directory records
│       ├── hooks/                 # Reusable client hooks
│       ├── lib/                   # tRPC client, utilities, export helpers and tests
│       ├── pages/                 # Home, LiveAdminPage, and NotFound views
│       ├── contexts/              # Theme and accessibility preference context
│       ├── _core/                 # Auth hook and platform client helpers
│       ├── const.ts               # Client constants
│       ├── index.css              # Responsive visual system and component styles
│       └── main.tsx               # React bootstrap
├── server/
│   ├── _core/                     # Express startup, OAuth, cookies, tRPC, platform helpers, integrations
│   ├── db.ts                      # Database access and authorization-scoped queries
│   ├── liveNotifications.ts       # Post-commit coordinator notification routing
│   ├── routers.ts                 # Public, auth, system, and Live tRPC procedures
│   ├── storage.ts                 # Storage helpers
│   └── *.test.ts                  # Auth, Live workflow, and platform tests
├── shared/
│   ├── const.ts                   # Shared constants
│   └── types.ts                   # Shared application types
├── drizzle/
│   ├── schema.ts                  # Users and Live enquiry schema
│   ├── relations.ts               # Drizzle relations
│   ├── 0000_initial_users.sql     # Initial migration
│   ├── 0001_live_coordinators.sql # Additive Live workflow migration
│   └── meta/                      # Drizzle migration journal metadata
├── scripts/
│   └── export-directory-csv.ts    # Directory CSV export utility
├── patches/                       # Package patches, including the wouter patch
├── package.json                   # Scripts and dependencies
├── pnpm-lock.yaml                 # Locked dependency graph
├── pnpm-workspace.yaml            # Workspace configuration
├── tsconfig.json                  # TypeScript configuration
├── vite.config.ts                 # Vite configuration
├── vitest.config.ts               # Vitest configuration
├── components.json                # UI component configuration
├── app.config.ts                  # App configuration
├── drizzle.config.ts              # Drizzle configuration
├── Dockerfile                     # Production container definition
├── netlify.toml                   # Static deployment configuration
├── logo.svg                       # Source logo asset
├── DIRECTORY_SOURCES.md           # Public directory research record
├── IMAGE_SOURCES.md               # Image attribution and source record
├── MOBILE_AUDIT.md                # Mobile/responsive audit notes
├── plan.md                        # Product, design, architecture, and Live extension plan
├── TODO.md                        # Completed and remaining operational acceptance items
├── template.json                  # Project template metadata
├── .prettierrc                    # Formatting rules
├── .prettierignore                # Formatting exclusions
├── .gitignore                     # Dependencies, builds, secrets, databases, and tooling exclusions
└── .dockerignore                  # Docker build exclusions
```

## Local development

Requirements: Node.js, pnpm 10, and a MySQL-compatible database only when exercising the server-backed Live workflow.

```bash
pnpm install
pnpm dev
```

The development server runs on port `3000` by default. Set `PORT` to use another port.

Useful commands:

```bash
pnpm check                # TypeScript validation without emitting files
pnpm test                 # Run the Vitest suite
pnpm format               # Format supported project files
pnpm build                # Build the Vite client and server bundle
pnpm start                # Start the production server bundle
pnpm dev:static           # Serve the frontend shell only
pnpm build:static         # Build the static frontend shell only
pnpm db:migrate           # Apply checked-in Drizzle migrations
pnpm db:push              # Generate and apply schema changes
pnpm export:directory-csv # Export directory data to CSV
```

## Runtime configuration

Do not commit secrets. The repository intentionally does not contain a database URL, SMTP credential, OAuth secret, production API origin, or other production credential. Environment files are ignored by `.gitignore`.

For Live operations, the server reads the following protected runtime values:

- `DATABASE_URL` — managed MySQL-compatible database connection.
- `SMTP_HOST` — SMTP server hostname.
- `SMTP_PORT` — SMTP port; defaults to `587`.
- `SMTP_SECURE` — `true` for implicit TLS, otherwise STARTTLS behavior.
- `SMTP_USER` and `SMTP_PASSWORD` — protected SMTP credentials.
- `SMTP_FROM` — sender address.
- `LIVE_COORDINATOR_DASHBOARD_URL` or `PUBLIC_APP_URL` — HTTPS dashboard URL used in coordinator notifications.

Before production use, configure the API origin, OAuth callback, CORS and cookie policy, database, and SMTP provider on a server-capable host. The static Netlify shell alone cannot run Live tRPC procedures, OAuth callbacks, database access, or SMTP delivery.

## Data and safety boundaries

- All 30 catalogue records are explicitly fictional demonstration records.
- Public directory pages are research references only; visitors must confirm current eligibility, geography, services, and availability with each organisation directly.
- No organisation phone numbers or email addresses are embedded in the directory.
- Users should not submit medical records or sensitive health information through the forms.
- A submitted Live enquiry is a workflow record for coordinator review, not an allocation, eligibility decision, response guarantee, or proof of partnership.
- Server-side authorization scopes Live reads and status updates to verified coordinators' permitted regions or administrator access.
- Notification delivery occurs only after persistence succeeds.

## Current status

Completed in the source:

- Demo catalogue, public directory, accessibility controls, responsive UI, and route manifest.
- Live coordinator dashboard, verified role/region authorization, additive migration, enquiry validation and rate limiting.
- Post-commit notification routing and protected CSV/PDF exports.
- Automated tests for auth, Live workflow authorization, validation, rate limiting, and platform helper behavior.
- Public accessibility audit evidence recorded in the project documentation.

Still required before claiming production Live readiness:

1. Attach a server-capable production host.
2. Configure the production API origin, OAuth callback, CORS, and cookie policy.
3. Provide a protected managed `DATABASE_URL` and inspect the existing schema before applying migrations.
4. Provide protected SMTP settings and verify acceptance of a real non-sensitive test message.
5. Complete an authenticated coordinator acceptance test covering regional visibility, status updates, and CSV/PDF exports.
6. Apply an explicit safe test-data policy for any operational test record.

## Source and attribution notes

- `DIRECTORY_SOURCES.md` records the last public-source review and the caveats for each NGO/CSR reference.
- `IMAGE_SOURCES.md` records image sources and attribution notes for the catalogue imagery.
- `MOBILE_AUDIT.md` records mobile/responsive review findings.
- `plan.md` records the product scope, information architecture, visual direction, and Live extension design.
- The public directory source review date is recorded in the source documentation and can become stale; public websites and programme details may change.

## License

The project package declares the MIT license in `package.json`. Review third-party package licenses and the image/source attribution notes before redistributing deployed or derivative builds.
