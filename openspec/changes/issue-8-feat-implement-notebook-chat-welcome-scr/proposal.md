# issue-8-feat-implement-notebook-chat-welcome-scr

Source issue: https://github.com/johnkristanf/source-book/issues/8

## Why
Source Book has no notebook chat experience: users cannot open a notebook, view its uploaded sources, or ask grounded questions against them, and there is no Welcome screen to start a new notebook. Issue #8 asks for a static (no server-side) implementation of the Notebook Chat and Welcome screens based on the Stitch design in project 17737995589551169866.

## What Changes
- Add a new `notebook-chat` capability covering the Welcome screen and the Notebook Chat screen.
- Add static, client-side UI for: the Welcome heading/subcopy, quick action cards (Upload documents, Add web URL or notes), the Welcome chat composer (textarea, Upload source, AI model selector, Start chat), starter prompt chips, the notebooks sidebar, the Notebook Chat header (notebook switcher, theme selector, Share), the sources sidebar with selection and grounding status, the scrollable conversation (notebook overview card, AI responses with citations), the sticky chat composer, and the source upload modal.
- Render all notebooks, sources, models, starter prompts, and chat content from static data; no server-side functionality (per issue: "write static data for now").
- **BREAKING**: none — this is additive new UI; no existing routes or APIs are touched.

## Capabilities
### New Capabilities
- `notebook-chat`: Welcome screen and Notebook Chat screen — start/open a notebook, view uploaded sources, and chat with AI grounded in selected sources, all backed by static data.

### Modified Capabilities
- None.

## Impact
- Client (`client/`): new React Router route(s) and components for the Welcome and Notebook Chat screens; static data files; no server-side changes.
- Server (`server/`): none — explicitly out of scope per the issue (static data only, no server-side functionality).
- Dependencies: none new; uses the existing client stack and the Stitch design tokens.
- Design reference: Stitch project "Source Book" (https://stitch.google.com/projects/17737995589551169866), screens "Source Book — Notebooks & Welcome" and "Source Book — Notebook Chat".

## Open Questions
### Q1. What is the route/URL structure for the Welcome and Notebook Chat screens?
- **Why it matters:** Determines how users reach each screen and how notebooks are addressed (e.g. by id).
- **Options considered:** A. Welcome at `/`, chat at `/notebooks/:notebookId`; B. Single page that shows the Welcome state when no notebook is selected and swaps in the chat workspace when one is.
- **Blocking:** yes
- **Answer:** TBD — awaiting human

### Q2. Should the static (mock) data persist across page reloads, or reset each session?
- **Why it matters:** Decides whether notebooks/sources created in the UI survive a refresh, which affects how "static data for now" is implemented.
- **Options considered:** A. Persist static data in localStorage so it survives reloads; B. Keep data in memory only, resetting on each page load.
- **Blocking:** yes
- **Answer:** TBD — awaiting human

### Q3. Is the AI model selector purely cosmetic static UI, or does it record a selectable model preference?
- **Why it matters:** The design lists Gemini 2.5 Pro / Flash, Claude 3.7 Sonnet, GPT-4o, but no server-side model call is in scope, so the selector's behavior must be defined.
- **Options considered:** A. Selector is cosmetic only (always shows the chosen label, no effect); B. Selector records a model preference in static state that is displayed but never used to call a model.
- **Blocking:** yes
- **Answer:** TBD — awaiting human
