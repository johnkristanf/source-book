# issue-2-feat-notebook-welcome

Source issue: [#2 — feat: Notebook & Welcome](https://github.com/johnkristanf/source-book/issues/2)

## Why

The application currently exposes only its template screen, and issue #2 asks
for the first chat welcome experience. Implementing this layout establishes the
visual entry point for the product and aligns it with the linked Stitch design
reference.

## What Changes

- Add a chat welcome interface layout in the client application, using the
  Stitch design reference linked in issue #2.
- Remove template leftovers (`client/app/welcome/` and template content in the
  home route) as part of implementing the feature, per `client/AGENTS.md`.

## Capabilities

### New Capabilities

- `chat-welcome`: the initial chat welcome interface layout.

### Modified Capabilities

None.

## Impact

- **Client UI and routing:** the React Router home route and related UI
  components in `client/app/`; template files under `client/app/welcome/` are
  removed as part of the feature.
- **Styling:** existing Tailwind CSS v4 setup in `client/app/app.css`, using
  the project's shadcn/ui and Lucide standards. shadcn/ui is not initialized
  yet (`components.json` and `app/components/ui/` do not exist), so UI work may
  add shadcn/ui components and `lucide-react` per `client/AGENTS.md`.
- **Server/API:** no API, schema, or data-model changes are specified by the
  issue; whether any are needed is tracked in Q4.
- **Dependencies:** none specified by the issue; any dependency addition
  needed to meet `client/AGENTS.md` (e.g. `shadcn` initialization) must follow
  the client's npm-only rule and be justified in implementation.

## Open Questions

### Q1. What concrete UI elements, copy, and interactions make up the "Notebook & Welcome" screen?

- **Why it matters:** The issue names the screen and links a design reference
  but does not list components, text, or behaviors, so acceptance criteria and
  implementation tasks cannot be finalized.
- **Options considered:** Static welcome layout only; welcome screen plus
  notebook sidebar; full interactive notebook and chat experience
- **Blocking:** yes
- **Answer:** TBD — awaiting human

### Q2. Which route should host the chat welcome layout, and should the current home route be replaced?

- **Why it matters:** This determines route registration in `app/routes.ts`
  and whether the current home route content is replaced. `client/AGENTS.md`
  requires removing template leftovers, but the issue does not name a route
  or URL.
- **Options considered:** Replace the current `/` home route with the layout;
  add a new dedicated route alongside the current home view
- **Blocking:** yes
- **Answer:** TBD — awaiting human

### Q3. What design details from the linked Stitch project are required for acceptance?

- **Why it matters:** The design reference is not transcribed in the issue, so
  exact layout, typography, copy, light/dark behavior, and responsive
  breakpoints needed for acceptance are unspecified.
- **Options considered:** Match the Stitch design exactly at agreed breakpoints;
  implement a simplified layout based on the reference
- **Blocking:** yes
- **Answer:** TBD — awaiting human

### Q4. Is this limited to a client-side visual layout, or does it include real notebook/conversation data and interactive actions?

- **Why it matters:** This determines whether API/schema changes, loaders, and
  state management are in scope or should be excluded.
- **Options considered:** Client-only static layout; client layout with local
  placeholder state; full data-backed functionality including server API
- **Blocking:** yes
- **Answer:** TBD — awaiting human
