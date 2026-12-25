# Tasks

## 1. Resolve open questions

- [ ] Confirm with the human whether both Stitch screens or only the welcome screen are in scope (Q1 in `proposal.md`)
- [ ] Confirm whether notebooks, sources, chat messages, and saved notes are server-persisted or client-side/mocked (Q2)
- [ ] Confirm authentication and per-user ownership requirements if data is persisted (Q3)
- [ ] Confirm whether file/URL ingestion, retrieval, and AI generation are in scope, and which providers are required (Q4)
- [ ] Confirm visual fidelity expectations and whether to use Stitch fonts/tokens or repository design tokens (Q5)
- [ ] Confirm required behavior for Share, Copy, and Save note controls (Q6)

## 2. Application shell and theming

- [ ] Initialize shadcn/ui components and Lucide icons required by the workspace UI
- [ ] Build the responsive workspace shell with sticky header, brand, workspace context, semantic landmarks, and collapsible sidebar toggle
- [ ] Implement the Light / Dark / System theme control with active `aria-pressed` state, immediate application, default Light, system preference handling, and browser-storage persistence
- [ ] Verify keyboard navigation and visible focus indicators across header, sidebar, and main controls

## 3. Welcome and notebook navigation

- [ ] Replace the starter home route with the welcome workspace view and register any new routes in `client/app/routes.ts`
- [ ] Build the Notebooks sidebar with heading, New notebook action, search input, Recent list with source counts/recency, and notebook/indexed-source footer summary
- [ ] Implement case-insensitive notebook filtering, empty search results, and empty notebook list behavior
- [ ] Implement New notebook creation from the sidebar with untitled zero-source entry, selection/highlight, and count update
- [ ] Implement notebook selection navigating to the notebook chat workspace
- [ ] Build the notebook chat header notebook switcher with active title, source badge, searchable listbox, selected check, outside-click dismissal, selection updates, and New notebook action

## 4. Source-grounded chat workspace

- [ ] Build the welcome entry content: heading, copy, sparkle badge, Upload documents and Add web URL or notes cards, fresh-chat composer, Upload source action, AI model selector, Start chat control, and starter prompt chips
- [ ] Implement starter and suggested prompt chip behavior that fills the composer and focuses the textarea
- [ ] Implement the AI model selector listbox with default "Gemini 2.5 Pro", the four reference options, selection updates, and outside-click dismissal
- [ ] Build the upload source dialog with accessible dialog attributes, accepted format/25 MB copy, file input restrictions, close/cancel dismissal, file/sample source append in notebook chat, and Open notebook action on welcome
- [ ] Build the Sources sidebar with heading, Upload source button, search filter, select-all checkbox, source entries with checkboxes/metadata, selected/total count, grounding status, composer source count, and dynamic composer placeholder including the no-sources-selected state
- [ ] Build the notebook overview card with active notebook title, uploaded-document indexing summary, summary paragraph, and suggested prompt chips
- [ ] Build the conversation thread with user messages, assistant response structure, inline citation chips, citation preview updates on click, Copy/Save note controls (per Q6), and grounding summary
- [ ] Build the sticky chat composer with textarea, Upload source action, source count, and Ask sources submission that appends non-empty user messages and ignores blank submissions

## 5. Verification

- [ ] Run `npm run typecheck` in `client/`
- [ ] Run `npm run build` in `client/`
- [ ] Manually verify desktop and mobile layouts, light/dark/system themes, notebook/source filtering, empty states, upload dialog open/close, citations, and composer behavior in the running app
- [ ] Report any unresolved or deferred behavior from Q1–Q6 explicitly
