# Design

## Context
The Source Book client (React Router + Tailwind) currently has a home route and a welcome area, but no notebook chat experience. Issue #8 requests a static, client-only implementation of the Notebook Chat and Welcome screens, using the Stitch design in project 17737995589551169866 as the visual reference. No server-side functionality is to be applied yet; all content is static data.

The design reference includes two screens:
- "Source Book — Notebooks & Welcome" (node_5207439647467131401): welcome heading, quick action cards, welcome chat composer with model selector and starter chips, notebooks sidebar.
- "Source Book — Notebook Chat" (node_481652152946521178): header with notebook switcher/theme/share, sources sidebar with selection and grounding status, scrollable conversation (notebook overview card, AI responses with citations), sticky chat composer, source upload modal.

Shared design tokens (from the returned Tailwind config): light/dark color palette (blue-500 #3B82F6, light-primary #0058BE, light-background #F9F9FF, …), border radius (sm 6px … full 9999px), spacing (gutter-xs 4px … section 48px), typography (Afacad Flux display/headline; Instrument Sans title/body/label; Spline Sans Mono mono), and responsive breakpoints sm/md/lg.

## Goals / Non-Goals
**Goals:**
- Ship static, client-side UI matching the two Stitch screens for Notebooks & Welcome and Notebook Chat.
- Support light/dark/system theme and responsive layout (desktop grid with sidebar; mobile sidebar toggle).
- Render notebooks, sources, models, starter prompts, and AI response content from static data.
- Keep all interactions client-side (source selection, composer submit, model selector, starter chips, upload modal) with no server calls.

**Non-Goals:**
- No server-side API, authentication, persistence backend, or real AI model calls.
- No actual file parsing/indexing of uploaded PDFs/DOCX/TXT/MD.
- No pixel-perfect fidelity requirement unless the issue clarifies it (see open questions).

## Decisions
### Use one capability, `notebook-chat`, for both screens
- **Rationale:** The Welcome screen is the entry/empty state of the same notebook-chat flow; a single capability owns notebooks, sources, composer, and chat behavior.
- **Alternatives considered:** Separate `welcome-screen` and `notebook-chat` capabilities (rejected — they share state: selected notebook, sources, composer; splitting duplicates requirements).

### Static data only, no server
- **Rationale:** Issue explicitly says "Don't apply any server side functionality yet, write static data for now."
- **Alternatives considered:** Stub API endpoints (rejected — out of scope and would require server work).

### Responsive split-pane layout
- **Rationale:** Matches the Stitch HTML: `lg:grid lg:grid-cols-[320px_1fr]` with a hidden-below-lg sidebar, sticky header and sticky bottom composer.
- **Alternatives considered:** Single-column stacked layout (rejected — doesn't match the reference design).

## Risks / Trade-offs
- Static data resets on reload unless persisted (open Q2); users may expect created notebooks to survive refresh.
- AI responses are canned/static; the "Ask sources" button appends a user message bubble but returns no grounded answer, which could mislead users about real capability (mitigated by marking as static/mock in the UI or docs).
- No backend means uploads cannot actually be stored or parsed; the upload modal only simulates adding a source item.

## Migration Plan
Not applicable — additive new client UI with no existing routes, APIs, or data to migrate. No breaking changes.

## Layout Reference
- Source: Stitch project "Source Book" — https://stitch.google.com/projects/17737995589551169866
- Screen: "Source Book — Notebooks & Welcome" (node_5207439647467131401)
- Screen: "Source Book — Notebook Chat" (node_481652152946521178)

### Source Book — Notebooks & Welcome
Sections/components in order:
1. Top header: brand "Source Book" (menu_book icon), "Workspace" label, theme preference selector (Light / Dark / System).
2. Left notebooks sidebar ("Notebooks"): "New notebook" button, "Search notebooks" input, notebook list (each: icon, name, source count + recency e.g. "3 sources · 2h ago"), footer "5 notebooks · 21 indexed sources".
3. Main welcome area (centered, max-w-2xl):
   - Heading "Start a new research notebook"; subcopy "Upload documents to begin a source-grounded conversation, or pick an existing notebook from the sidebar."
   - Two quick action cards: "Upload documents" (PDF, Markdown, DOCX, or plain text files) and "Add web URL or notes" (index articles, papers, or copied excerpts).
   - Fresh Welcome Chat Composer: textarea placeholder "Upload a source or ask a question to start a fresh notebook…", "Upload source" button, AI model selector (default "Gemini 2.5 Pro"; options Gemini 2.5 Pro, Gemini 2.5 Flash, Claude 3.7 Sonnet, GPT-4o), "Start chat" button.
   - Suggested starter prompt chips: "Summarize a research paper", "Compare two PDFs", "Extract key citations" (each fills the composer on click).
4. Upload Source modal: "Choose a file or drag it here" (PDF, DOCX, TXT, or Markdown up to 25 MB), "Cancel", "Open notebook" link.

Interactions and states:
- Theme toggle persists to localStorage; light/dark/system applied via `dark` class on `<html>`.
- Starter prompt chips write their label into the welcome composer textarea and focus it.
- Upload cards / composer upload button open the Upload Source modal; close/cancel dismiss it.
- New notebook adds an "Untitled Notebook N" item to the notebooks list and increments the count.

### Source Book — Notebook Chat
Sections/components in order:
1. Top header: brand "Source Book", notebook switcher combobox (active notebook title + source count badge, searchable list with "New notebook"), theme selector, "Share" button.
2. Left sources sidebar ("Uploaded sources"): "Upload source" button, "Search sources" input, select-all row ("3 / 3"), source list (each: checkbox, file icon, name, type + size/pages e.g. "PDF · 15 pages"), footer grounding status ("3 sources active for AI grounding").
3. Main chat workspace:
   - Scrollable conversation area:
     - Notebook Overview Card: notebook heading ("Transformer Architecture & RAG Review"), subcopy ("3 uploaded documents indexed · Grounded Q&A ready"), description, suggested prompt chips ("Summarize key claims", "Compare retrieval latency", …).
     - AI response message bubble with grounded answer text, citation chips ([1], [2] with citation metadata e.g. "RAG Evaluation Benchmarks 2025.pdf · Table 3 (p. 11)"), citation preview banner ("[1] Attention Is All You Need.pdf · Section 4 (p. 6)"), response footer actions (Copy, Save note), grounding line ("Grounded in 2 of 3 sources").
   - Sticky chat composer dock: textarea placeholder "Ask about your 3 selected sources…", "Upload source" button, source count ("3 sources active"), "Ask sources" submit button.
4. Upload Source modal: "Add PDFs, Markdown, or text documents to ground Source Book answers.", file drop zone (PDF, DOCX, TXT, MD up to 25 MB), "Cancel", "Add sample paper" button.

Interactions and states:
- Source checkboxes drive the active-source counter in the sidebar footer, header badge, composer, and chat input placeholder; select-all toggles all.
- Filter input hides source items that don't match.
- Citation chips update the citation preview banner on click.
- Suggested prompt chips write into the chat textarea and focus it.
- Chat submit appends a user message bubble to the thread and clears the input (no AI response generated — static only).
- Notebook switcher updates the active notebook title, overview heading, and source count across the UI.
- Theme toggle as above.

Tokens (only where present in the returned HTML/CSS):
- Colors: blue-500 #3B82F6; light-primary #0058BE / light-on-primary #FFFFFF; light-background #F9F9FF / light-on-background #191B23; light-surface #F9F9FF; light-outline-variant #C2C6D6; dark-background #10131A / dark-on-background #E1E2EC (full light/dark palette in config).
- borderRadius: sm 6px, DEFAULT 8px, md 10px, lg 12px, xl 16px, full 9999px.
- spacing: gutter-xs 4px, gutter-sm 8px, gutter-md 16px, gutter-lg 24px, gutter-xl 32px, section 48px, page-margin 24px.
- fontFamily: display/headline "Afacad Flux"; title/body/label "Instrument Sans"; mono "Spline Sans Mono".
- fontSize: display-lg 36px/44, headline-lg 24px/32, title-lg 16px/24, body-lg 15px/24, body-md 14px/22, body-sm 13px/18, label-md 12px/16, mono-sm 12px/16.
- Responsive breakpoints: sm, md, lg (e.g. `hidden sm:flex`, `lg:grid lg:grid-cols-[320px_1fr]`, `lg:px-gutter-xl`).
- Transitions: state-change 120ms ease-out; surface-enter 200ms; surface-exit 150ms.

Note: Pixel values are design tokens from the reference, not requirements unless the issue explicitly demands pixel fidelity (it does not).
