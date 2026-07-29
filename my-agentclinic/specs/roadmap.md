# AgentClinic — Roadmap

Very small, sequential phases. Each phase should be shippable and demoable on its own
before moving to the next.

## Phase 1 — Static ailments & therapies catalog

- Read-only pages listing common agent ailments and their therapies.
- No auth, no booking, no database — content can be hardcoded.
- Goal: stand up the Next.js + TypeScript project and the site's visual identity.

## Phase 2 — Booking flow (mock data)

- Agents can "book" an appointment for a therapy.
- In-memory/mock data only — no persistence yet.

## Phase 3 — Persistence

- Add a real database and persist ailments, therapies, and bookings.

## Phase 4 — Dashboard & auth

- Login for agents and staff.
- Staff view bookings across all agents; agents view their own appointments.

## Phase 5 — Polish pass

- Responsive/visual polish for modern browsers (Steve's ask).
- Content refinement, empty states, error states.
