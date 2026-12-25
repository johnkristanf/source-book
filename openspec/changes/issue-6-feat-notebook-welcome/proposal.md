# issue-6-feat-notebook-welcome

Source issue: https://github.com/johnkristanf/source-book/issues/6

## Why

Issue #6 asks to implement the Source Book welcome chat screen using the referenced Stitch design, but the client currently exposes only the React Router starter page and the server has no notebook or chat data surfaces. This change defines the notebook and welcome experience from the issue's Stitch reference before implementation starts.

## What Changes

- Replace the starter home view with a responsive Source Book workspace shell containing the application header, sidebar, and main content area from the Stitch reference.
- Provide a Light / Dark / System theme preference control in the workspace header, with the selected preference applied immediately and stored in browser storage.
- Add the Notebooks welcome view: sidebar with notebook search, recent notebook list, notebook/source counts, and a New notebook action; centered welcome state with quick-start cards, starter prompt chips, a fresh-chat composer, model selector, and Start chat control.
- Add the upload source dialog opened from upload actions, including its accepted file types, file-selection/drop area, dismissal controls, and screen-specific footer actions.
- Add the notebook chat view from the same Stitch project: header notebook switcher and source badge, Sources sidebar with filtering/select-all/selection state, notebook overview card with suggested prompts, conversation thread with inline citations and citation preview, and sticky chat composer.
- Translate the Stitch interactions into client-side observable behavior: notebook and source filtering, new-notebook creation/selection, starter and suggested prompt insertion, model selection, source selection/count updates, upload dialog open/close and sample/file source append, and message submission.
- Keep persistence, authentication, source ingestion/indexing, and AI generation out of the delta spec until the open questions below are answered.

## Capabilities

### New Capabilities

- `app-shell`: responsive workspace shell, shared header/sidebar layout, keyboard-accessible controls, and Light / Dark / System theme preference.
- `notebook-management`: notebook sidebar contents, search filtering, notebook creation/selection, header notebook switcher, and empty workspace behavior.
- `source-grounded-chat`: welcome entry content, starter and suggested prompts, model selector, upload source dialog, source selection and grounding indicators, conversation display with citation preview, and chat composer behavior.

### Modified Capabilities

None. No existing capabilities are defined under `openspec/specs/`.

## Impact

- **Client:** replaces template leftovers in `client/app/routes/home.tsx` and `client/app/welcome/`; adds workspace shell, header, theme control, notebook sidebar/welcome view, sources sidebar, chat thread/composer, upload dialog, and notebook switcher components; registers any new routes in `client/app/routes.ts`.
- **Client dependencies/styling:** follows existing React Router, Tailwind v4, shadcn/ui, and Lucide conventions from `client/AGENTS.md`; may add shadcn/ui primitives (button, input, textarea, checkbox, dialog, dropdown/listbox) and `lucide-react`. No AI or backend SDK is added until Q2–Q4 are answered.
- **Server/API:** no server contract is changed by this draft. If Q2–Q4 establish server persistence, ingestion, or AI generation, implementation will require new `/api/v1` endpoints, schemas, models, and an Alembic migration in the same change.
- **OpenSpec:** adds three new capability specs under `specs/`.

## Open Questions

### Q1. Does issue #6 cover both Stitch screens ("Source Book — Notebooks & Welcome" and "Source Book — Notebook Chat") or only the welcome/new-notebook screen?
- **Why it matters:** The issue title says "Notebook & Welcome" and the Stitch project contains both screens, while the body only says "Implement the welcome chat screen"; this decides which capabilities and tasks are in scope.
- **Options considered:** Both screens; welcome/new-notebook screen only
- **Blocking:** yes
- **Answer:** TBD — awaiting human

### Q2. Should notebooks, uploaded sources, chat messages, and saved notes be persisted server-side or remain client-side/mocked for this change?
- **Why it matters:** Persistence determines whether this change needs a data model, `/api/v1` API contract, database migration, and loading/error states, or only client-side UI state.
- **Options considered:** Server-persisted with new API/models/migration; client-only mocked state; browser-local storage only
- **Blocking:** yes
- **Answer:** TBD — awaiting human

### Q3. If notebook data is persisted, must notebooks, sources, and conversations be authenticated and scoped to the current user?
- **Why it matters:** Ownership and access rules change the API contract, authorization checks, and test cases.
- **Options considered:** Require authentication and scope all data to the current user; shared workspace with no per-user scoping; anonymous/local-only workspace
- **Blocking:** yes
- **Answer:** TBD — awaiting human

### Q4. Are file upload/ingestion, web URL or notes ingestion, retrieval, and AI answer generation (and which model providers) functional in this change, or UI-only with sample data?
- **Why it matters:** Real uploads, indexing, retrieval, and model calls require backend processing, storage, provider configuration, and error states that the issue does not specify.
- **Options considered:** Full ingestion/retrieval/AI generation; UI interactions with sample/mocked data; defer ingestion and AI generation to a follow-up
- **Blocking:** yes
- **Answer:** TBD — awaiting human

### Q5. Must the implementation reproduce the Stitch design's typography, color tokens, and layout closely, or adapt the design to the repository's existing shadcn/ui + Tailwind + Inter/dark-mode conventions?
- **Why it matters:** The Stitch HTML uses Material Symbols, Afacad Flux / Instrument Sans / Spline Sans Mono, and custom Material-style color tokens, while repository rules require shadcn/ui, Tailwind theme tokens, and Lucide; this decides dependencies and visual acceptance.
- **Options considered:** Reproduce Stitch tokens/fonts/layout closely; adapt layout and hierarchy to repository design system; a hybrid limited to layout only
- **Blocking:** yes
- **Answer:** TBD — awaiting human

### Q6. What behaviors should the Share, Copy, and Save note controls have in this change?
- **Why it matters:** The Stitch HTML renders these controls without defining their actions; leaving them unspecified risks dead or misleading controls.
- **Options considered:** Clipboard/local UI feedback only; persist notes and generate share links where applicable; render as out-of-scope/disabled controls for now
- **Blocking:** yes
- **Answer:** TBD — awaiting human
