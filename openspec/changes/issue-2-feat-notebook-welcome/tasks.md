# Tasks — issue-2-feat-notebook-welcome

## 1. Resolve Open Questions

- [ ] 1.1 Confirm the concrete UI elements, copy, and interactions for the Notebook & Welcome screen (Q1)
- [ ] 1.2 Confirm route placement and whether the template home route is replaced (Q2)
- [ ] 1.3 Confirm the required design details, breakpoints, and light/dark expectations from the Stitch reference (Q3)
- [ ] 1.4 Confirm whether the work is a client-only layout or includes data/API interactions (Q4)
- [ ] 1.5 Update `proposal.md`, `specs/chat-welcome/spec.md`, `design.md`, and this file with the answers, setting each answered question's `Blocking` to `no`

## 2. Implement Chat Welcome Layout

- [ ] 2.1 Implement the chat welcome interface layout in the client using the resolved component/content decisions (Q1)
- [ ] 2.2 Based on Q2, place the layout on the confirmed route and remove the
  template leftovers (`client/app/welcome/` and default route content)
- [ ] 2.3 Match the design details confirmed from the Stitch reference, including responsive and theme expectations (Q3)
- [ ] 2.4 Initialize/use the project's Tailwind/shadcn/Lucide patterns and
  accessibility standards as required by `client/AGENTS.md`
- [ ] 2.5 Include any data or interactive behavior confirmed in Q4, or leave
  the view presentation-only if excluded

## 3. Verify

- [ ] 3.1 Compare the rendered layout against the Stitch reference at the breakpoints and themes agreed in Q3
- [ ] 3.2 Run `npm run typecheck` from `client/` and fix failures introduced by the change
- [ ] 3.3 Run `npm run build` from `client/` and fix failures introduced by the change
- [ ] 3.4 Manually check the rendered route, including mobile width and dark mode if styling changed, and report what was run
