# AGENTS.md — client/

Frontend rules. Applies to everything under `client/`. Inherits the root
`AGENTS.md` (secrets, git, scope, verification); where this file is more
specific, this file wins.

## Stack (do not change without being asked)

- **React Router framework mode** (`react-router` v8, `ssr: true` in
  `react-router.config.ts`) on **Vite 8**, **React 19**, **TypeScript strict**.
- **Tailwind CSS v4** via `@tailwindcss/vite` (`app/app.css` uses
  `@import "tailwindcss"` + `@theme`). No Tailwind v3 config file, no CSS
  framework switch, no second styling system.
- **shadcn/ui is the component/styling standard** (see §Styling) on top of
  Tailwind. **Lucide** for icons.
- Path alias: `~/*` → `app/*` (defined in `tsconfig.json`; Vite resolves via
  `tsconfigPaths: true`). Always import through `~/...`, never `../../..`
  chains across folders or absolute filesystem paths.
- Package manager: **npm only** (`package-lock.json`). Never add
  pnpm/yarn/bun lockfiles. Install with `npm install`, add deps with
  `npm install <pkg>` / `npm install -D <pkg>` so the lockfile stays in sync.

## Commands (run from `client/`)

```bash
npm install        # install deps
npm run dev        # dev server with HMR → http://localhost:5173
npm run typecheck  # react-router typegen && tsc
npm run build      # production build → build/client + build/server
npm run start      # serve the production build
```

There is currently no lint/test script — don't invent one, and don't claim
lint/tests passed. `typecheck` + `build` are the required gates.

## Structure

- Register routes **only** in `app/routes.ts`. Never hardcode route tables
  elsewhere or use `<a href>` for internal navigation — use React Router
  `<Link>` / `useNavigate` / `clientAction`/`loader` idioms.
- Follow React Router framework-mode conventions: prefer `loader`/`action`
  for data where the route needs it; put server-only code in `.server`
  modules and browser-only code in `.client` modules — never import
  server-only code into client bundles (it leaks env/secrets and breaks
  the build).
- Generated types: import `Route` types from `./+types/...`; regenerate via
  `npm run typecheck`. Never hand-edit `.react-router/types/`.
- Keep `root.tsx`'s `Layout`/`ErrorBoundary` role intact; extend, don't fork
  a second document shell.

## Styling Rules — shadcn/ui First

1. **Use shadcn/ui components before building anything custom.** Check the
   shadcn component library/docs first; add components with
   `npx shadcn@latest add <component>` (creates `components.json` +
   `app/components/ui/` if not yet initialized — if `components.json` is
   missing, that init is the first step of any UI work, not a reason to
   hand-roll buttons/inputs/dialogs).
2. Compose with Tailwind utilities + shadcn theme tokens (`bg-background`,
   `text-muted-foreground`, `border-input`, etc. defined in `@theme`/CSS
   variables). **Never hardcode hex colors** for themeable surfaces, and
   never use inline `style=` for layout/color that tokens/utilities express.
3. Don't hand-roll primitives Radix/shadcn already provides (dialog, select,
   dropdown, tabs, toast, accordion, …) — accessibility (focus trap, escape,
   ARIA wiring) comes for free and must not be re-invented.
4. Generated shadcn files under `components/ui/` are **owned by the project**
   after generation: edit them sparingly and compatibly (variants via
   `class-variance-authority`, keep the public API). Prefer wrapping/composing
   in your own feature components over forking `ui/` primitives.
5. Merge conditional classes with the project's `cn()` utility (clsx +
   tailwind-merge) — never string-concatenate class names.
6. Icons: **Lucide only** (`lucide-react`), sized via classes
   (`size-4` etc.), `aria-hidden` when decorative. No emoji icons, no
   hand-inlined SVG icon packs, no images for icons.
7. No global CSS beyond `app.css` theme/base. No CSS modules/styled-components
   alongside Tailwind. Component-scoped overrides go in utilities/variants,
   not new `.css` files, unless the user asks.
8. Dark mode: design for both — use CSS-variable tokens, never fixed
   `bg-white`/`text-black` on surfaces, verify contrast in both schemes.
9. Responsive first: mobile layout must work; use Tailwind breakpoints,
   test mentally at `sm`/`md`/`lg`. Keep interactive targets ≥ 40px.
10. No decorative linear gradients (especially purple/blue), no glassmorphism
    defaults, no gratuitous animation. Motion: `motion`/`tailwindcss-animate`
    conventions already in the project only; respect `prefers-reduced-motion`.

## TypeScript Rules

- `strict: true` and `verbatimModuleSyntax: true` are on: use `import type`
  for type-only imports; **never `any`** — type the API response or use
  `unknown` + narrowing. No `@ts-ignore`/`@ts-expect-error` without a comment.
- Props are typed (`interface`/`type` exported from the component file);
  event handlers and refs fully typed. No implicit `any` from destructuring.
- API calls: centralize base URL from env (`VITE_API_URL` or the configured
  equivalent — `VITE_`-prefixed only, never a secret, see root §3) in one
  module; components never hardcode `http://localhost:8000/...`. Type every
  request/response against the server's schema (§Monorepo contract, root §5);
  a shape change means updating server schema + client types together.
- Forms: use shadcn `Form` + a schema validator (zod) at the boundary;
  validate client-side for UX, but the server re-validates — never rely on
  client validation for correctness or security.
- Accessibility in code: `<button>` for actions, `<a>`/`<Link>` for navigation,
  associated `<label>`s, `aria-invalid`/`aria-describedby` wired to errors,
  visible focus rings (don't `outline-none` without a replacement).

## Do Not Touch / Generated

- Never edit or commit: `node_modules/`, `build/`, `.react-router/`,
  `package-lock.json` (by hand), `.env` (any env file with real values —
  root §3; only `.env.example` may be created/edited, with placeholders).
- Template leftovers (`app/welcome/`, default `routes/home.tsx` content,
  README template text): replace/remove as part of real feature work, don't
  build on top of them or leave dead template UI reachable.

## Verification (required before calling client work done)

```bash
npm run typecheck   # must pass
npm run build       # must pass
```

Plus: start `npm run dev`, open the changed route(s), exercise the happy
path and one error/empty state, check mobile width and dark mode if styling
changed. Report exactly what you ran; if `typecheck`/`build` fail on
pre-existing issues, show that they pre-date your change.
