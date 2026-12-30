<div align="center">

<img src="goblin-project-logo.svg" alt="SponsorHub project identity" width="720" />

# SponsorHub

**Sponsorship listings and business administration concept · ShineBoost repository**

<img src="goblin-studio.webp" alt="Goblin Studio" width="56" />

Built by **Goblin Studio** · From idea to production

</div>

---

## Overview

SponsorHub is the product name shown in the current application header. **ShineBoost** is the recovered repository name. The source contains a sponsorship-listing application, authenticated dashboard flows, accounting administration screens, a wallet-integration layer and Solidity contract source.

**Status:** recovered development source; not a verified operating financial service. No deployment, real transaction, payout, contract execution or security audit is claimed.

## Features visible in source

- Public landing page and sponsor listing cards with country filter and tier presentation.
- Account sign-in/sign-up and a user dashboard with sponsor forms and commission-history views.
- Admin dashboard, accounting modules (chart of accounts, journals, reporting, payroll, periods, invoices, sponsor sales), and transaction-history screens.
- Supabase authentication, data-storage and image-upload integration code.
- Web3 wallet and payment UI code; draft Solidity contract source in `contracts/`.

The last item is implementation scope, not a guarantee of payment reliability, return or entitlement. Financial actions must not be made on the basis of this recovered source.

## Technology

| Layer | Implementation |
|---|---|
| Frontend | React 18, TypeScript, Vite |
| Interface | Tailwind CSS, Radix/shadcn UI, Lucide icons |
| Routing | React Router |
| Data/Auth | Supabase, TanStack Query |
| Visual reporting | Recharts |
| Web3 integration | Wagmi and wallet connector libraries |
| Contract source | Solidity |
| Tests | Vitest; example scaffold test |

## Development setup

Prerequisites: a supported Node.js/npm toolchain compatible with Vite 5 and a **separate development/test Supabase project** whose schema and access policies match the application.

Copy the source to your working directory, install dependencies and configure local development variables in an untracked `.env.local` file:

```dotenv
VITE_SUPABASE_URL=your-development-project-url
VITE_SUPABASE_PUBLISHABLE_KEY=your-development-publishable-key
```

Do not put service-role credentials, private keys, passwords or other secrets into these browser-exposed variables.

```bash
npm install
npm run dev
```

Static checks and local build commands declared by the package:

```bash
npm run lint
npm run test
npm run build
npm run preview
```

The original source includes a lockfile and deployment configuration. This audit verified the commands are declared, not that installation or a live backend succeeds. If installation is blocked by peer dependencies, review the source's existing Vercel install configuration and align the dependency versions before using a release build.

## Available application routes

| Path | Screen |
|---|---|
| `/` | Public landing page |
| `/sponsors` | Sponsor listing |
| `/auth` | Authentication |
| `/dashboard` | User dashboard |
| `/dashboard/new`, `/dashboard/edit/:id` | Sponsor record forms |
| `/admin` | Administration |
| `/admin/accounting`, `/admin/platform-accounting` | Accounting workspaces |
| `/admin/transactions` | Transaction history |

## Repository layout

```text
.
├── contracts/                 # Solidity source (not verified deployment)
├── public/                    # Static assets and SPA routing rules
├── src/
│   ├── components/            # UI, wallet and accounting components
│   ├── hooks/                 # Authentication and interface hooks
│   ├── integrations/supabase/ # Client and generated database typing
│   ├── lib/                   # Utilities and integration configuration
│   ├── pages/                 # Route-level views
│   └── test/                  # Example test scaffold
├── package.json
├── server.js
└── DEPLOYMENT.md
```

## Deployment notes

This is a single-page application whose non-asset routes need to resolve to its built `dist/index.html`. Existing configuration files cover Vercel, compatible static-host redirects and App Engine. The supplied Express server is a separate hosting option, **not currently runnable out of the box** through a package start script: Express is not declared in `package.json`. Use the verified deployment approach after reviewing dependencies and environment settings. Production hosting has not been established in this audit.

## Safety and readiness

- Review database schema, row-level security, role authorization and storage rules; database migrations/policies are not included in this repository.
- The repository contains wallet configuration and a contract source file. No mainnet payment, payout, contract deployment or token interaction was verified. Obtain independent security, regulatory and legal review before enabling any real financial activity.
- Replace boilerplate metadata with the confirmed SponsorHub identity and reconcile the ShineBoost repository name with the owner.
- Expand test coverage beyond the existing placeholder test. Do not assume a successful frontend build verifies the backend or any money-related workflow.

## Identity

The new documentation logo uses the application's blue-and-gold palette and crown motif. The recovered existing favicon is retained separately at `existing-favicon.ico`; no application logo was replaced.

## Ownership and assets

No repository-level license was found in the recovered tree. Confirm ownership and license permissions before redistributing project source or third-party assets. The project identity above is a new, original documentation mark; it does not modify the application UI.

**Built by Goblin Studio** · From idea to production
