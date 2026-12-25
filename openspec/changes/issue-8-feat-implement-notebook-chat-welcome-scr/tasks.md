# Tasks

## 1. Resolve open questions in proposal.md
- [ ] 1.1 Decide route/URL structure for Welcome and Notebook Chat screens (Q1)
- [ ] 1.2 Decide whether static data persists across reloads (Q2)
- [ ] 1.3 Decide whether the AI model selector is cosmetic or records a preference (Q3)

## 2. Implement Welcome screen (notebooks & welcome)
- [ ] 2.1 Create Welcome route/page with header (brand, Workspace label, theme selector)
- [ ] 2.2 Implement notebooks sidebar (new notebook, search, notebook list, footer summary)
- [ ] 2.3 Implement welcome main area (heading, subcopy, quick action cards)
- [ ] 2.4 Implement welcome chat composer (textarea, upload source, model selector, Start chat)
- [ ] 2.5 Implement suggested starter prompt chips
- [ ] 2.6 Implement Upload Source modal (file accept, cancel, Open notebook)

## 3. Implement Notebook Chat screen
- [ ] 3.1 Create Notebook Chat route/page with header (brand, notebook switcher, theme, share)
- [ ] 3.2 Implement sources sidebar (upload, search, select-all, source list, grounding footer)
- [ ] 3.3 Implement scrollable conversation area (notebook overview card, AI response with citations, citation preview banner, footer actions)
- [ ] 3.4 Implement sticky chat composer dock (textarea, upload source, source count, Ask sources)
- [ ] 3.5 Implement Upload Source modal (file accept up to 25 MB, cancel, Add sample paper)

## 4. Static data and client-side interactions
- [ ] 4.1 Add static data for notebooks, sources, models, starter prompts, and canned AI responses
- [ ] 4.2 Wire source selection counters and grounding status across UI
- [ ] 4.3 Wire filter inputs, select-all, citation preview, starter chips, chat submit
- [ ] 4.4 Wire theme selector (light/dark/system, persist to localStorage)
- [ ] 4.5 Review against Stitch layout reference and fix visual gaps

## 5. Verification
- [ ] 5.1 Run `openspec validate issue-8-feat-implement-notebook-chat-welcome-scr --strict --no-interactive`
- [ ] 5.2 Smoke-test static pages render welcome and chat screens without server calls
