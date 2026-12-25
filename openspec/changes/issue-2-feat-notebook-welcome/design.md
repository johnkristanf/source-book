# Design — issue-2-feat-notebook-welcome

## Context

Issue #2 requests implementing the "chat welcome chat interface layout" and
names the change "Notebook & Welcome". The only design input is an external
Stitch project link. The repository has no existing specs, and the client is a
React Router app whose current home route is still template content. The issue
does not specify concrete UI elements, copy, route placement, interactions, or
data needs; those are tracked as open questions in `proposal.md`.

## Goals / Non-Goals

### Goals

- Deliver a client-side chat welcome interface layout that follows the linked
  Stitch design reference, as requested by issue #2.

### Non-Goals

- Server API, persistence, or authentication changes are not specified by the
  issue and remain out of scope until Q4 is answered.
- Concrete component, route, and visual-detail decisions are deferred until
  Q1–Q3 are answered.

## Decisions

### D1. Implement the layout in the client application

Treat the deliverable as presentation work in the existing React Router client.

- **Alternatives considered:** Full-stack feature spanning client and server;
  server-rendered layout only.
- **Rationale:** Issue #2 explicitly asks for an interface layout. Whether any
  data-backed behavior is required depends on Q4.

### D2. Reuse the existing client UI stack

Build the interface with Tailwind CSS v4 (already configured in
`client/app/app.css`) and follow the project's required shadcn/ui and Lucide
standards from `client/AGENTS.md`. Because shadcn/ui is not initialized yet,
that initialization is part of the UI work, not a new design direction.

- **Alternatives considered:** Introduce a new styling or component system; add
  custom CSS outside the existing theme.
- **Rationale:** The repository's frontend standard requires these tools and
  does not call for a different stack.
- **Consequences:** `components.json`, `app/components/ui/`, and any required
  npm packages (shadcn/ui, `lucide-react`) may be added during implementation.

### D3. Defer layout and route specifics to the open questions

Do not lock in component composition, route paths, or exact design tokens until
Q1–Q3 are resolved.

- **Alternatives considered:** Assume the Stitch screen contents; assume the
  existing home route is replaced without confirmation.
- **Rationale:** The issue provides only a link and a short prompt; guessing
  would create unverifiable requirements.

## Risks / Trade-offs

- The linked Stitch project is the sole design source and is not transcribed in
  the issue; acceptance criteria may be subjective until Q3 is answered.
- Assuming a static layout could conflict with expectations for interactive
  notebook/chat behavior if Q4 is answered differently.
- Keeping template leftovers reachable in the client would expose dead UI;
  `client/AGENTS.md` requires removing them, while the home route choice is
  tracked in Q2.

## Migration Plan

No data migration or server deployment changes are planned. After the open
questions are answered and the layout is implemented, deploy the updated client
build; rollback is reverting the client route and component changes. Template
leftovers under `client/app/welcome/` are removed; whether the home route
content is replaced depends on Q2.
