## 1. Resolve Open Questions

- [ ] Q1: Obtain an accessible Stitch reference for project `17737995589551169866` (authenticated MCP access, exported HTML/CSS + screenshot, or written layout/copy) and record the answer in `proposal.md`.
- [ ] Q2: Confirm whether notebook functionality is in scope for issue #4 or if this change is welcome-screen only.
- [ ] Q3: Confirm the welcome screen route, when it is shown, and destination(s) for any calls to action.
- [ ] Q4: Confirm the required visual fidelity level and target breakpoints.

## 2. Capture Layout Reference and Refine Spec

- [ ] Re-run the Stitch MCP tools against the resolved project to list screens and fetch the welcome screen's details, HTML/CSS, and screenshot.
- [ ] Add the screen name/source link, ordered sections/components, visible copy, interactions and states, responsive breakpoints, and available design tokens to `design.md` under `## Layout Reference`.
- [ ] Fold answers and extracted layout facts into `specs/welcome-screen/spec.md` as concrete observable requirements and scenarios, and update question entries in `proposal.md` (`Blocking: no`, preserved answers).

## 3. Implement Welcome Screen

- [ ] Replace the scaffold template welcome content with welcome screen components matching the resolved design.
- [ ] Update route registration in `client/app/routes.ts` according to the Q3 answer.
- [ ] Compose the UI using existing Tailwind/shadcn theme tokens and Lucide icons, with no leftover template welcome UI reachable.
- [ ] Implement the responsive, interaction, and visual states defined by the resolved design and client conventions.

## 4. Verification

- [ ] Run `npm run typecheck` in `client/` and resolve any failures introduced by the change.
- [ ] Run `npm run build` in `client/` and resolve any failures introduced by the change.
- [ ] Run the client dev server and verify the welcome screen at the resolved route(s), including mobile width, dark mode, and interactive states.
- [ ] Run `openspec validate issue-4-feat-notebook-welcome --strict --no-interactive` and fix any validation errors.
