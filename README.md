# Nocfinity Frontend — Next.js Storefront & Admin Panel

A Next.js 16 (App Router) TypeScript application providing both the customer-facing fashion storefront and the permission-aware admin panel, communicating exclusively with the Laravel `/api/v1` REST API.

For full local setup, Stripe test cards, and architecture notes, see the root [README.md](../README.md) and [Architecture & Business Rules](../docs/architecture-and-business-rules.md).

## Tech Stack

- **Framework:** Next.js 16.4 (App Router, React 19, TypeScript)
- **Styling & UI:** Tailwind CSS v4 + shadcn/ui (`components/ui/`) + `lucide-react`
- **Data & State:** TanStack Query v5, Zustand v5 (`stores/`), React Hook Form + Zod
- **Payments:** `@stripe/react-stripe-js` & `@stripe/stripe-js`
- **Testing:** Vitest 5 (`npm run test`)

## Folder Structure

```
frontend/
├── app/                # App Router routes ((auth), (storefront), account, admin)
├── components/         # Shared components and shadcn/ui primitives (components/ui/)
├── features/           # Domain modules (api, components, hooks, schemas, types)
├── hooks/              # Shared React hooks (e.g., useMounted)
├── lib/                # API fetch clients, Stripe loader, formatting & auth cookie helpers
├── stores/             # Zustand client stores (auth, admin-auth, guest cart)
├── middleware.ts       # Next.js route guards for customer & admin paths
├── next.config.ts      # Image remotePatterns & HTTP security headers
└── tests/              # Vitest unit & domain validation suites
```

## Quick Start

```bash
cd frontend
npm install
cp .env.example .env.local
# Configure NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1
npm run dev
```

## Verification Commands

```bash
npm run test
npm run typecheck
npm run lint
npm run build
```
