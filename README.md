# Mustard Breed — Studio Booking Platform (Frontend)

> Case study: the frontend for a studio booking platform with a wallet system — booking flows, wallet dashboards, and role-based interfaces built against a separate backend team.
> Live at [mustardbreed.com](https://www.mustardbreed.com).
> **Code is proprietary; this repo documents the build.** Scope note: this was a **frontend-only** engagement — the Laravel backend was built by a separate team, so API contract clarity was as important as the UI.

---

## Context

| | |
|---|---|
| **Client** | Mustard Breed (studio booking / mentorship platform) |
| **Role** | Frontend developer |
| **Timeline** | 2024 — present (pro-bono, ongoing) |

## Problem

Mustard Breed needed a complete web frontend for a multi-sided platform: clients booking studio time, a wallet system holding balances and transaction history, mentorship session booking, a blog, newsletter signup, and an admin dashboard — all rendered from a backend another team owned. The frontend had to be robust against an API that was evolving in parallel.

## Architecture

```
┌──────────────────────────────────────────┐
│  React 19 SPA (Vite 7, TypeScript 5.9)   │
│                                          │
│  Radix UI primitives + Tailwind          │
│  React Router 7 routing                  │
│  React Hook Form + Zod validation        │
│  Recharts (analytics) · TanStack Table   │
└──────────────────┬───────────────────────┘
                   │ REST API contract
                   ▼
        ┌──────────────────────┐
        │  Laravel backend     │
        │  (separate team)     │
        └──────────────────────┘
```

### Stack

| Layer | Technology |
|---|---|
| Framework | React 19.2, Vite 7.2, TypeScript 5.9 |
| UI primitives | Radix UI (accessible, unstyled headless components) |
| Styling | Tailwind CSS 3.4 |
| Forms | React Hook Form 7 + Zod 4 validation |
| Routing | React Router 7.13 |
| Data display | Recharts 2.15 (analytics charts), TanStack Table 8.21 (data tables) |
| Motion | Framer Motion 12 |

## What Was Built (Frontend)

- **Studio booking interface** — date/time selection and studio availability display
- **Wallet dashboard** — balance display and transaction history UI
- **Payment UI** — payment form integration against the backend's payment API
- **Mentorship interface** — session booking forms and click-tracking UI
- **Blog frontend and newsletter signup** — content display and subscription forms
- **Admin dashboard UI** — analytics display and management interfaces
- **Role-based UI adaptations** — client vs admin interface variants driven by the authenticated role

## Key Technical Decisions

| Decision | Rationale | Trade-off |
|---|---|---|
| Radix UI primitives | Accessibility (keyboard nav, focus management, ARIA) handled by the primitive layer | Composition effort vs a pre-styled component library |
| Zod schemas as the API contract boundary | Shared validation schemas for forms and API responses catch contract drift between two teams | Schemas must be maintained as the backend evolves |
| React Router 7 over a framework | Client-side SPA fit the backend-rendered-API architecture | No SSR — a deliberate trade for a gated app where SEO doesn't matter |
| React Hook Form + Zod | Complex multi-field booking and payment forms with cheap re-renders | Learning curve on resolver wiring, negligible after setup |

## What I'd Do Differently

- **Contract tests earlier.** With two teams on either side of an API, response-format assumptions broke more than once — generated types or contract tests from week one would have paid for themselves.
- **Storybook (or equivalent) for the component library.** Much of the UI was built ahead of stable API access; isolated component states would have decoupled UI progress from backend bandwidth.
- **Formal API-contract document.** Coordination happened ad hoc; a versioned OpenAPI spec would have made the cross-team boundary explicit.

## Evidence

- **Live site:** [mustardbreed.com](https://www.mustardbreed.com)
- **Screenshots:** available on request.

---

*Case study by David Aloba. [mistertaavetti.davidaloba.com](https://mistertaavetti.davidaloba.com) · [LinkedIn](https://linkedin.com/in/mistertaavetti)*
