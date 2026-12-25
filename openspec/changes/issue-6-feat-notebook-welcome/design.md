# Design

## Context

Issue #6 requests implementation of the welcome chat screen and points to the public Stitch project "Source Book" (`https://stitch.google.com/projects/17737995589551169866`). The project contains two desktop design screens:

- "Source Book — Notebooks & Welcome" (`projects/17737995589551169866/screens/node_5207439647467131401`)
- "Source Book — Notebook Chat" (`projects/17737995589551169866/screens/node_481652152946521178`)

The current client is still the React Router starter (`client/app/routes/home.tsx` + `client/app/welcome/`), and the server exposes only health/auth scaffolding with no notebook, source, or chat APIs. The Stitch HTML/JS describes rich client-side interactions, but the issue does not define persistence, authentication scope for notebooks, ingestion/indexing, AI provider integration, or the behavior of Share/Copy/Save note.

## Goals / Non-Goals

**Goals**
- Define observable behavior for the workspace shell, notebook management, and welcome/notebook chat UI described by issue #6 and its Stitch reference.
- Preserve responsive behavior, keyboard accessibility, and light/dark theming required by the repository.
- Cover the empty/edge states implied by the design: no notebooks, no matching notebook/source searches, no selected sources, whitespace-only message submission, and dismissible dialogs/menus.

**Non-Goals**
- Server-side persistence, API contracts, data models, and migrations for notebooks/sources/messages/notes (blocked by Q2/Q3).
- Real file ingestion, web URL/notes ingestion, retrieval, and AI answer generation or provider selection implementation (blocked by Q4).
- Exact pixel fidelity or adoption of the Stitch design system's fonts/color tokens (blocked by Q5).
- Final behavior of Share, Copy, and Save note controls (blocked by Q6).
- Confirming whether the Notebook Chat screen is in scope alongside Welcome (blocked by Q1).

## Decisions

### Decision: Draft both Stitch screens as capabilities pending Q1
The delta specs cover the shared shell, notebook sidebar/switcher, welcome view, and notebook chat view because the issue title is "Notebook & Welcome" and the referenced project contains both screens. Alternative considered: draft only the welcome/new-notebook screen because the issue body says "Implement the welcome chat screen." Q1 makes the scope choice explicit for the human reviewer.

### Decision: Express the Stitch HTML as observable behavior, not markup
Requirements describe visible sections, copy, interaction state, and edge cases rather than reproducing the Stitch HTML, inline Tailwind classes, Material Symbols, or static `localStorage` script. Alternative considered: porting the Stitch HTML/CSS verbatim; that conflicts with the repository's React Router, shadcn/ui, Tailwind theme-token, and Lucide rules.

### Decision: Keep backend and AI integration unspecified
No `/api/v1` notebook/source/chat contract or AI provider integration is invented. The delta covers the client-side interactions present in the Stitch HTML (counts, filters, selection, modal, prompt insertion, citation preview, user-message append) and leaves persistence, authentication scoping, ingestion, and model execution to Q2–Q4. Alternative considered: design a notebook API/data model preemptively; rejected because the issue gives no data shape, ownership, or provider requirements.

### Decision: Include Light / Dark / System theme control in the shell
Both Stitch screens expose the same theme segmented control and persist the selection (`source-book-theme` in `localStorage`, default `light`, with `system` matching `prefers-color-scheme`). Alternative considered: defer theming to a separate issue; rejected because the control is present on both referenced screens and is part of the visible shell.

### Decision: Follow repository UI conventions for implementation
Implementation should use React Router route registration in `client/app/routes.ts`, shadcn/ui primitives on Tailwind v4, Lucide icons, and existing token/dark-mode conventions rather than copying Stitch's font stack and Material Symbols. Alternative considered: copy Stitch's `tailwind.config` tokens and Google Fonts; held until Q5 decides fidelity expectations.

## Risks / Trade-offs

- **Scope ambiguity:** The issue title and body disagree about whether Notebook Chat is included; drafting both expands the change if Q1 selects welcome-only.
- **UI-only promises:** Labels such as "Grounded Q&A ready", "3 sources active for AI grounding", model names, and citation data may imply working backend/AI behavior that is not specified. The spec confines them to UI state until Q2–Q4 are answered.
- **Design/repo styling mismatch:** Stitch uses Material Symbols, Afacad Flux/Instrument Sans/Spline Sans Mono, and a custom Material color palette; adapting to shadcn/Tailwind/Inter avoids new design-system drift but changes visual fidelity from the reference.
- **Accessibility gaps in reference:** The Stitch modal has `aria-modal` attributes but its script does not implement Escape handling or focus trapping; the implementation should not copy those gaps. The spec requires accessible landmarks, focus indicators, and keyboard-operable controls.
- **Inconsistent copy in reference:** The welcome sidebar creates "Untitled Notebook <n>" while the chat switcher creates "Untitled Research Notebook <n>"; the spec deliberately says "untitled notebook" so implementation can align copy once reviewed.

## Migration Plan

No data migration is required for the client-only UI portion. When implementing, remove the starter template leftovers (`client/app/welcome/` and the default `routes/home.tsx` content) and register the new workspace route(s) in `client/app/routes.ts`. If Q2/Q3 select server persistence, add the `/api/v1` schemas, models, and Alembic migration in the implementation change before wiring persistence; if Q4 selects real ingestion/AI, add provider/processing configuration via server settings only. Rollback is a client change back to the previous route surface; no persisted data exists unless Q2/Q3 add it.

## Layout Reference

Screens were read through the Stitch MCP tools from the project above. Both returned HTML, Tailwind config, and inline JavaScript; screenshot fields were empty, so details below come from the returned HTML/CSS/JS and the reported desktop canvas sizes (1280 × 1081 for both screens).

### Shared layout and tokens

- **Header (sticky, border-b):** compact sidebar toggle on `<lg`; brand icon `menu_book` + "Source Book"; context separator and "Workspace" on welcome or notebook switcher + `"3 sources"` badge on chat; right side has theme segmented control (Light / Dark / System) and, on chat at `sm+`, a "Share" button.
- **Layout:** split pane with sidebar and content; Tailwind `lg:` breakpoint switches from stacked/collapsible to `lg:grid-cols-[320px_1fr]`. Other responsive classes use `sm:` and `md:` breakpoints (Tailwind defaults 640 / 768 / 1024 px). Sidebars are hidden below `lg` and toggled by the header button.
- **Tokens from Stitch Tailwind config:**
  - Colors: light primary `#0058BE`, primary container `#2170E4`, `blue-500` `#3B82F6`, `blue-50-tint` `#EDF0FF`, `blue-100-tint` `#D8E2FF`, light surface `#F9F9FF`, light surface containers `#FFFFFF` / `#F2F3FD` / `#ECEDF7` / `#E6E7F2` / `#E1E2EC`, on-surface `#191B23`, surface-variant `#DEE2F2`, on-surface-variant `#424754`, outline `#727785`, outline-variant `#C2C6D6`, error `#BA1A1A`; dark primary `#ADC6FF`, primary container `#4D8EFF`, dark surface `#10131A`, lowest `#0B0E15`, low `#191B23`, container `#1D2027`, high `#272A31`, highest `#32353C`, on-surface `#E1E2EC`, on-surface-variant `#C2C6D6`, outline `#8C909F`, outline-variant `#424754`. `darkMode: 'class'`.
  - Fonts: display/headline `Afacad Flux` (600), title/body/label `Instrument Sans` (400/500/600), mono `Spline Sans Mono` (500).
  - Type scale: display-lg 36/44 -0.5px 600; display-lg-mobile 28/34 -0.25px 600; headline-lg 24/32 600; headline-md 20/28 600; title-lg 16/24 600; title-md 14/20 600; body-lg 15/24 400; body-md 14/22 400; body-sm 13/18 400; label-lg 14/20 500; label-md 12/16 500; label-sm 12/14 500; mono-sm 12/16 500.
  - Spacing: gutter-xs 4px, sm 8px, md 16px, lg 24px, xl 32px, section 48px, page-margin 24px.
  - Radii: sm 6px, DEFAULT 8px, md 10px, lg 12px, xl 16px, full 9999px.
  - Motion: state-change 120ms ease-out, surface-enter 200ms cubic-bezier(0.2,0,0,1), surface-exit 150ms cubic-bezier(0.3,0,1,1); controls use `focus-visible:ring-2` with `blue-500`.
- **Shared theme interaction:** theme buttons update `aria-pressed`, apply the `dark` class to `<html>`, and persist to `localStorage` under `source-book-theme`; default is `light`.

### Screen: Source Book — Notebooks & Welcome

Sections in order:

1. **Header:** brand, "Workspace" context, theme selector.
2. **Notebooks sidebar:** heading "Notebooks" + "New notebook" button with plus icon; search field ("Search notebooks..."); "Recent" label with count (sample: 5); five sample notebook entries with book/icon badge, name, source count, and recency (e.g. "Transformer Architecture & RAG Review" / "3 sources · 2h ago", "Q4 Enterprise Retention Study" / "5 sources · Yesterday", "Distributed Systems Reading Group" / "4 sources · Dec 20", "Clinical Trial Methodology Notes" / "7 sources · Dec 14", "Compiler Optimization Papers" / "2 sources · Dec 9"); footer status dot and "5 notebooks · 21 indexed sources".
3. **Welcome main:** centered sparkle badge; heading "Start a new research notebook"; copy "Upload documents to begin a source-grounded conversation, or pick an existing notebook from the sidebar."; two quick-action cards — "Upload documents" / "PDF, Markdown, DOCX, or plain text files" and "Add web URL or notes" / "Index articles, papers, or copied excerpts"; composer with placeholder "Upload a source or ask a question to start a fresh notebook...", footer actions "Upload source", AI model selector (default "Gemini 2.5 Pro"), and "Start chat" button with arrow; starter prompt chips "Summarize a research paper", "Compare two PDFs", "Extract key citations".
4. **Model menu (popover above selector):** label "AI Model"; options "Gemini 2.5 Pro" / "Deep synthesis & multi-doc reasoning", "Gemini 2.5 Flash" / "Fast answers & quick summaries", "Claude 3.7 Sonnet" / "Structured writing & code analysis", "GPT-4o" / "Balanced general research"; selected option highlighted with check.
5. **Upload source modal:** title "Upload source", description "Create a new notebook grounded in your uploaded PDFs, Markdown, or text files.", close button; dashed drop zone with cloud icon, "Choose a file or drag it here", "PDF, DOCX, TXT, or Markdown up to 25 MB", hidden file input accepting `.pdf,.txt,.md,.docx`; footer "Cancel" and "Open notebook" (link to notebook chat).

Interactions/states in returned JS: theme switching/persistence; mobile sidebar toggle; notebook search filters list items; "New notebook" prepends a highlighted "Untitled Notebook <n>" entry with "0 sources · Just now" and updates count; starter chips copy their label into the textarea and focus it; both quick-action cards and composer upload action open the modal; close/cancel dismiss it; model selector opens/closes on outside click, updates label/selection on option click.

### Screen: Source Book — Notebook Chat

Sections in order:

1. **Header:** mobile sidebar toggle; brand; notebook switcher button showing active title "Transformer Architecture & RAG Review" and "3 sources" badge; switcher popover with "Search notebooks...", three sample options (title, source count, check on active), and "New notebook" action; theme selector; "Share" button.
2. **Sources sidebar:** heading "Sources" + "Upload source" button; search field ("Search sources..."); "Select all sources" checkbox row with `3 / 3` count; three source entries with checkbox, file-type icon, name, metadata (e.g. "Attention Is All You Need.pdf" / "PDF · 15 pages", "RAG Evaluation Benchmarks 2025.pdf" / "PDF · 22 pages", "Enterprise Retrieval Notes.md" / "MD · 12 KB"); footer status dot and "3 sources active for AI grounding".
3. **Notebook overview card:** heading "Transformer Architecture & RAG Review"; subtitle "3 uploaded documents indexed · Grounded Q&A ready"; summary paragraph; suggested prompt chips "Summarize key claims", "Compare retrieval latency", "List open limitations"; compact-layout "Upload" button on the card.
4. **Conversation thread:** right-aligned user bubble with sample question; assistant response card with Source Book avatar/label, "2 sources cited", body paragraph and bullet list with inline citation chips `1` and `2`, citation preview banner showing "[1] Attention Is All You Need.pdf · Section 4 (p. 6)", footer actions "Copy" and "Save note" plus "Grounded in 2 of 3 sources".
5. **Sticky composer dock:** textarea placeholder "Ask about your 3 selected sources..."; footer actions "Upload source", "3 sources active", submit "Ask sources" with arrow.
6. **Upload source modal:** title "Upload source", description "Add PDFs, Markdown, or text documents to ground Source Book answers.", same file drop zone/copy, footer "Cancel" and "Add sample paper".

Interactions/states in returned JS: theme switching/persistence; mobile sidebar toggle; source selection updates header badge (total), selected count, grounding status, composer source count/placeholder; select-all toggles all; source search filters entries; citation chips update the preview banner text; suggested prompt chips fill the chat textarea and focus it; upload modal opens from sidebar/composer/mobile controls and closes from close/cancel; choosing a file appends a selected source with `FILE · <kb> KB` metadata; "Add sample paper" appends "Scaling_Laws_for_Neural_LM.pdf" / "PDF · 30 pages" and closes modal; notebook switcher filters options, selects an option updating active title/overview heading/header badge, closes on outside click; "New notebook" in switcher appends "Untitled Research Notebook <n>" with 0 sources and selects it; chat form submission appends a right-aligned user bubble and clears the textarea (blank submission is ignored); no assistant-response generation is implemented in the Stitch JS.
