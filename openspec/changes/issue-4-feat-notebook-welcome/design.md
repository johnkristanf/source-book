## Context

Issue #4 asks to implement the welcome screen layout using the Google Stitch project at `https://stitch.google.com/projects/17737995589551169866` as the design reference. The repository currently has no existing specs under `openspec/specs/`, and the client app is a React Router + Tailwind v4 scaffold with template welcome content under `client/app/welcome/` and a single index route in `client/app/routes.ts`.

A Stitch MCP request for the project's screens failed with HTTP 401 ("Request is missing required authentication credential"), so the design could not be read. This draft therefore records the capability at the level supported by the issue text and treats the inaccessible layout and unresolved scope as blocking open questions instead of inventing design details.

## Goals / Non-Goals

### Goals

- Define the `welcome-screen` capability and baseline acceptance behavior from issue #4.
- Preserve the requirement that the implemented screen match the referenced Stitch design.
- Surface every material unknown as an open question.

### Non-Goals

- Specifying sections, copy, tokens, interactions, or pixel values that were not available from the unreadable Stitch design.
- Assuming notebook functionality is included based only on the issue title.
- Making server API, data model, or persistence changes, none of which are requested in the issue body.

## Decisions

### Decision: Model the work as a new `welcome-screen` capability

Create `specs/welcome-screen/spec.md` as a new capability because no existing specs exist and the issue describes a distinct welcome screen behavior.

- **Alternatives considered:** Adding requirements to an existing capability (none exist); folding the screen into a `notebook` capability (notebook scope is unconfirmed in the issue body).

### Decision: Omit concrete layout facts until the Stitch reference is accessible

Keep the delta spec at reference-level fidelity ("layout, sections, visible copy, and visual states match the referenced Stitch screen") and leave concrete sections, copy, and behavior to be added after Q1 is answered.

- **Alternatives considered:** Inventing a plausible welcome layout from the project link (rejected: violates the no-invention rule); refusing to draft anything until access is restored (rejected: the issue text still supports a baseline capability draft).

### Decision: Implement within the existing client UI stack

Any implementation will use the existing React Router client app, Tailwind/shadcn conventions, and Lucide icons, replacing the scaffold template welcome content rather than adding a parallel styling or routing system.

- **Alternatives considered:** Introducing a new UI/styling stack (rejected: no need and conflicts with existing client conventions); keeping template content alongside the new screen (rejected: leaves dead scaffold UI reachable).

## Risks / Trade-offs

- **Blocking auth dependency:** Without the Stitch reference, layout and copy remain unknown and implementation may need substantial rework after Q1 is resolved.
- **Title/body scope mismatch:** "Notebook & Welcome" in the title versus welcome-only body text risks under-scoping or leaking unrelated work into this change; Q2 gates capability scope.
- **Fidelity ambiguity:** Pixel-perfect expectations versus token/component-based fidelity are unclear (Q4); choosing the wrong level could fail visual review.
- **Route uncertainty:** Without Q3, the welcome screen's route and relationship to the current index route cannot be finalized.

## Migration Plan

No persisted data, database, or API migration is needed. The change replaces template welcome UI in the client app with the new welcome screen once requirements are resolved. Route migration behavior remains dependent on Q3. Rollback is limited to reverting the client UI and route registration changes.

## Layout Reference

- **Screen name / id:** Unknown — the issue provides only the Stitch project link, not a screen name or id.
- **Source link:** `https://stitch.google.com/projects/17737995589551169866`
- **Status:** Inaccessible during drafting. The Stitch MCP `list_screens` call for project `17737995589551169866` returned HTTP 401 ("Request is missing required authentication credential").
- **Extracted layout:** None. Screen details, HTML/CSS, screenshot, visible copy, interactions/states, responsive breakpoints, and color/typography/spacing tokens could not be retrieved and are intentionally not invented. See blocking Q1 in `proposal.md`.
