# issue-4-feat-notebook-welcome

Source issue: [johnkristanf/source-book#4](https://github.com/johnkristanf/source-book/issues/4)

## Why

Issue #4 requests implementing a welcome screen layout using a Google Stitch design reference, replacing the scaffold template with a real app screen. The design reference could not be accessed during drafting, so the concrete layout, copy, and interactions must be confirmed before implementation.

## What Changes

- Add a dedicated welcome screen to the client application based on the Google Stitch project `17737995589551169866`.
- Replace the default template welcome content with the new welcome screen.
- Keep the scope aligned with the issue body's welcome screen request; notebook functionality mentioned only in the title is unresolved.

## Capabilities

### New Capabilities

- `welcome-screen`: dedicated welcome screen layout, content, and visual states derived from the referenced Stitch design.

### Modified Capabilities

- None.

## Impact

- Client app UI (`client/`): welcome screen component(s), route registration in `client/app/routes.ts`, and removal/replacement of the template `client/app/welcome/` content from reachable UI.
- No server API, data model, or dependency changes are identified from the issue text.
- Detailed layout, copy, route, and interaction impact cannot be finalized until the Stitch reference is accessible and scope questions are answered.

## Open Questions

### Q1. The Stitch design reference is inaccessible; what is the authoritative welcome screen design?

The issue links `https://stitch.google.com/projects/17737995589551169866`, but the Stitch MCP `list_screens` call for project `17737995589551169866` failed with HTTP 401 ("Request is missing required authentication credential"). No project screens, HTML/CSS, screenshot, copy, or tokens could be retrieved.

- **Why it matters:** The issue only says to implement the welcome screen layout from this reference. Without access, the required sections, visible copy, controls, states, breakpoints, and tokens cannot be specified or verified.
- **Options considered:** Provide an authenticated/accessible Stitch project or export the screen HTML/CSS/screenshot into the issue; describe the intended layout and copy in the issue; specify an alternative design reference.
- **Blocking:** yes
- **Answer:** TBD — awaiting human

### Q2. Is notebook functionality in scope for issue #4?

The issue title is "feat: Notebook & Welcome", but the issue body only asks to implement the welcome screen layout.

- **Why it matters:** Determines whether this change should define only `welcome-screen` requirements or also a notebook capability and related data/API behavior.
- **Options considered:** Welcome screen only; both notebook and welcome screen in this change; split notebook work into a separate issue and keep this change welcome-only.
- **Blocking:** yes
- **Answer:** TBD — awaiting human

### Q3. What route and entry behavior should the welcome screen have?

The issue does not state where the welcome screen lives, when it is shown, or where any calls to action lead.

- **Why it matters:** Blocks route registration, navigation requirements, acceptance scenarios, and whether the template home route is replaced or reused.
- **Options considered:** Render the welcome screen at the application root route `/`; add a dedicated `/welcome` route reachable from another entry point; show it as a first-visit flow with a specific destination afterward.
- **Blocking:** yes
- **Answer:** TBD — awaiting human

### Q4. What level of visual fidelity is expected to the Stitch design?

The issue says "Implement the welcome screen layout" without stating whether pixel-level matching is required.

- **Why it matters:** Determines whether exact pixel values and breakpoints become normative requirements or whether structural/component-based fidelity using Tailwind/shadcn tokens is acceptable.
- **Options considered:** Pixel-faithful implementation at the design's breakpoints; structural and content fidelity using existing design tokens/components; desktop-only fidelity versus desktop and mobile fidelity.
- **Blocking:** yes
- **Answer:** TBD — awaiting human
