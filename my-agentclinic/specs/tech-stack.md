# AgentClinic — Tech Stack

## Language

TypeScript everywhere — frontend, backend, and shared types — for reliability and
maintainability (per Mary's request for a reliable, popular stack).

## Framework: Next.js

**Recommendation: Next.js (React), using server-side rendering and API routes.**

Why:

- Most popular full-stack TypeScript framework today — large ecosystem, easy to hire
  for, easy to demo (fits Mary's "popular stack" ask).
- First-class **server-side TypeScript** support (SSR / server components, plus API
  routes) rather than a client-only SPA — one full-stack codebase instead of a separate
  frontend and backend.
- Good defaults for an attractive, responsive UI that works well across modern browsers
  (Steve's ask).
- Scales cleanly from a static catalog (Phase 1) up through booking, auth, and a
  dashboard (later phases) without a framework change.

Structure:

- Pages/routes for the ailments & therapies catalog, booking flow, and the agent/staff
  dashboard.
- Next.js API routes for backend logic (bookings, agent/staff data).

## Styling / UI

Not yet decided — to be chosen when Phase 1 (static catalog) begins.

## Data storage

Not yet decided.

## Hosting / deployment

Not yet decided.
