---
name: freek-mencke-web
description:
  This repo's specifics on top of angular-conventions for freek-mencke-web, the personal site at freekmencke.com: where
  it differs from the house rules, the design system, pre-rendering, local runs, the browser check,
  deploy and commit rules. Use when writing or reviewing code in this repo, redesigning the site, running it locally,
  checking it in the browser, or deploying, committing, pushing or releasing it.
---

# freek-mencke-web

Detailed guide; the always-on summary, commands and hard rules are in `CLAUDE.md` and aren't repeated here. The
`conventions-reviewer` agent reviews diffs against this file, `angular-conventions` and `CLAUDE.md`, and
`browser-checker` follows `## Browser check` and `## Design`, both at runtime: keep rules here, not in the agents.

General Angular rules are in the `angular-conventions` skill, on top of Angular's `angular-developer`: load both. This
skill holds this repo's specifics and wins where they differ. Without `angular-conventions` (cloud sessions don't load
personal skills), say so instead of guessing its rules. `~/repos/osrs-tracker-web` follows the same rules on a bigger
app: look there for a pattern this repo doesn't have yet.

## The app

- One page, `home/`, inside `common/root-layout/` (the sticky bar: wordmark, Projects, Cluster and the theme toggle). In
  order: `hero/` (the green field, `#top`), `projects/` (`#projects`: `osrs-tracker/`) and `fremen-server/` (`#cluster`:
  the cluster map and the table of what runs on it) in `<main>`, and `about/` (`#about`, the green footer). The bar's
  links are fragments of `/`, scrolled to by `withInMemoryScrolling`; every other path redirects to `/`
  (`app.routes.ts`, a 302 from the server).
- **Cluster map**: `fremen-server/cluster-parts.ts` is written by hand from the private `fremen-cluster` repo, the apps'
  manifests and `osrs-tracker-aws`; a part's `pods` is its workload's `replicas`, not a live count. The cluster's repo
  is private, so add nothing else from it to a page. `cluster-edges.ts` draws the lines from where the boxes ended up,
  so the page has none until it runs in the browser. The table's rows are anchored by workload name (`#part-<name>`),
  and `osrs-stack.component.ts` links to three of them by hand, so renaming a workload changes it too.
- **State**: `common/theme/ThemeStore` (light or dark, kept in `localStorage` under `theme`) and
  `common/root-layout/BarStore` (whether the hero is under the bar, which the hero sets with an `IntersectionObserver`).
- **Theme**: the inline script in `src/index.html` sets `.dark` on `<html>` and the `theme-color` meta before the first
  paint, from the stored choice or the system's. `ThemeStore` reads the class after render and toggles both. The ground
  colours have five copies, as they must exist before the CSS loads: the script's two in `src/index.html` (the
  `theme-color` meta and the script), `ThemeStore`'s (`theme-store.ts`), `theme.css`'s `ground` (light) and `base.css`'s
  `.dark` `ground` (dark); change them together.
- **Page meta**: `PageMetaStrategy` (`common/seo/page-meta.strategy.ts`) sets the title from the route's `title`, and
  the description, canonical link and `og:`/`twitter:` tags from the deepest route's `data['meta']` (a `PageMeta`). A
  new page's lazy route gets both; `src/index.html` holds no meta.
- `public/`: images per project (`projects/<project>/`, WebP), the font, the light and dark favicons, `robots.txt`,
  `.well-known/security.txt` (renewed as `README.md` says) and a hand-written `sitemap.xml`: bump its `<lastmod>` when
  the page's content changes, and add a page.
- **CSP** (`src/server.ts`, helmet): scripts run only with the response's nonce. `ngCspNonce` on `<app-root>` gives
  every inline script and style the placeholder at build and pre-render, and each response swaps in its own nonce, so
  the page has no ETag (a 304 would revive an old nonce). Everything loads from the site itself: a resource from another
  host needs its directive first. The dev server leaves out `'strict-dynamic'`, as Vite's client script has no nonce.

## Where this repo differs from `angular-conventions`

Decided after a review of the whole codebase against both skills (2026-10-14):

- The build pre-renders the page in Node: browser-only APIs (`window`, `IntersectionObserver`, layout reads) run in
  `afterNextRender` or an event handler, never in a constructor or field initialiser (`hero.component.ts`).
- Imports use the `@app/…` alias across `common/` and `home/`, relative within them. ESLint's
  `import-x/no-restricted-paths` keeps `common/` from importing `home/`, and app code from importing `src/server.ts`.

## Design

Designed on the canvas https://claude.ai/artifact/DP3jSVavjuymjpv5zc4oBS (direction "Colour field"): look there before
changing the page's look, and keep the two in step. Its shared boards match the code: `Theme` is `theme.css` and
`base.css` (tokens, font, links), `Bar` is `common/root-layout/`, `Cluster map` is `home/fremen-server/cluster-map`,
`Deck` is `home/projects/osrs-tracker/deck/`, and `Main` imports all four. Change a piece in its own board, not in
`Main`.

- **Idea**: one bold thing, a deep green field, opens the page (the hero), carries the cluster map and closes the page
  (the footer). Everything between is quiet: the light ground, thin type, centred project heads.
- **Colours**: semantic tokens only (`theme.css`, the light values; `.dark` in `base.css` swaps them; the stock palette
  is cleared). `ground` the page, `line` hairlines, `ink` text, `muted` secondary text, `accent` links' hover and the
  website years, `on-accent` text on a solid accent, `paper` a surface one step above the ground, `edge` the hairline
  around screenshots, `shade` their shadow; `field` the green, `on-field`, `field-muted`, `field-accent` and
  `field-line` (hairlines) on it, `field-deep` a plate set into it. Dark is a near-black in the field's own green
  (`#0b1613`), not OSRS Tracker's navy: navy clashes with the green. A tint is
  `color-mix(in oklch, <token> N%, transparent)`.
- **Type**: SOLIX 4.0.1, cut to weights 100–700 from the release (osrs-tracker-web's skill has the commands; this repo
  cuts `wght=100:700`, for MENCKE's 100), preloaded in `index.html` and declared in `base.css`, both with `?v=`. OSRS
  Tracker's heading `text-display`, weight 300; body `text-lg/7.5`; meta `text-sm/5` in `muted`; the footer's first line
  `text-statement`; the cluster's heading `text-headline`, its intro `text-lead`, the card's heading `text-subhead`.
  Component CSS sets small type with `var()` on `text-tag`, `text-note`, `text-body` and `text-title` (12, 14, 16 and
  18px, `theme.css`), each with a whole-pixel line height, or a tighter `leading-tight-note`/`leading-tight-body`: no
  size off that scale, no line height that lands on a fraction. The wordmark: FREEK 600, MENCKE 100, wide tracking,
  uppercase; on phones stacked at 20vw, FREEK at 1.36em and weight 400 so both lines are as wide (re-derive it, as
  `hero.component.css` says, when a font update changes widths). Monospace only for the tagline.
- **Layout**: `px-page` (the gutter plus the side safe areas), `max-w-page` sections, `max-w-152` text columns centred.
  Space between big parts is `section`/`section-sm`; the bar is `bar` tall (`bar-phone` below `sm`), and the hero and
  footer slide under it. `scroll-pt-bar` on `<html>` keeps focused elements out from under it; the router's anchor
  scrolling ignores it, so the sections' own top padding clears the bar, and a table row's anchor sits above the row
  (`.anchor` in `fremen-server.component.css`). `viewport-fit=cover`, as in osrs-tracker-web: the bar's `sa-t` covers
  the top safe area (the `bar` tokens include it, and `root-layout` offsets anchor scrolling by it) and the footer's
  `sa-b` the bottom one, so the green or the bar fills them, never a strip of ground.
- **Widths**: the canvas's artboards and a `ui-review` run use 1440 (the widest layout: `max-w-page`, and every clamp
  peaks by 1280), 1100 (the same layout at its tightest), 820 (from `sm` to about 960px: the desktop hero), 390 (below
  `sm`) and 320 (below `xs`: the bar's wordmark stacks). The cluster map has three drawings of its own, by its
  container's width (`cluster-map.component.css`): wide at 1440, mid at 1100 and 820, tall at 390 and 320. A change to
  the map also needs 1255 (wide at its tightest) and 780 (mid at its tightest). OSRS Tracker's deck has two sizes, by
  its own width (`deck.component.css`, `--fit`): below 42.5rem it starts on the phone screens. The browser check uses
  1440, 390 and 320.
- **Motion**: the hero's typed tagline (CSS, resting on the finished text), off under reduced motion; the cluster map's
  tracing on hover or focus, and its replay of the last deploy, which jumps to the end under reduced motion. OSRS
  Tracker's deck (`deck/deck-motion.ts`) runs on springs, because a flick has to keep its speed and a card has to be
  catchable mid-flight, which an ease can't do; `spring.ts` says why no library. Cards stay flat and on one line: the
  top card slides over the fan and past its far edge, changes layer once nothing overlaps it, and comes back under; the
  previous button is that path in reverse. Only the Desktop/Phone switch turns cards, and only the first sight of the
  deck moves by itself, once. Under reduced motion nothing travels: the new top card fades in. The bar fades from
  see-through to frosted glass when the hero leaves it: the ground in light, the field's green in dark (a dark ground
  over the light screenshots reads as a black band). Its comment says how thin the glass can go.
- **Depth**: a shadow only where something lies over something else, and a soft one: the cards in OSRS Tracker's deck
  lie on each other, so they get `--shadow-screen` on top of the `edge` hairline every screenshot has (an `outline`, not
  a `box-shadow` ring), and a lifted one fades in a stronger shadow drawn once (`--shadow-lifted`, on `.lifted`). The
  card of what runs on the cluster lies across the field's edge, so it gets one too (`--shadow-card`), on an `edge`
  outline. The deck switch's thumb lies on its track, so it gets a small one (`--shadow-thumb`). Nothing else casts one:
  the map's boxes are flat (their lit and played rings are borders on `::before`), the glass bar has a hairline (`line`
  in light, `field-line` in dark), and hover never adds a shadow. Forced colours drop every shadow and paint every
  background Canvas, so nothing may depend on either to be seen: the screenshots' and the card's `outline` are repainted
  there, the map's lines and pods and the timeline's dots and line are set to `CanvasText`, and the bar gets a border
  only there (`@media (forced-colors: active)`). Check a change to edges, shadows or backgrounds in Playwright with
  `forcedColors: 'active'`. They're the only shadow tokens (`theme.css`, all in `shade`; the stock ones are cleared),
  and component CSS reads them with `var()`, as it does the radius, duration and fluid-spacing tokens beside them.
- **Icons**: Lucide's, through `@lucide/angular`, as in osrs-tracker-web: import the icon's component (`LucideSun`) and
  write `<svg lucideSun class="size-4.5" />`; pick from https://lucide.dev/icons, never hand-draw one or take it from
  another set. Weight with `strokeWidth` (a `stroke-width` attribute is overwritten): 2 by default. Changing classes go
  in one `[class]="…"` binding, never `[class.x]`: the component rewrites its `class` attribute on creation and drops
  one that's already true. They're `aria-hidden`: label the control around them.
- **Images**: WebP in `public/`. OSRS Tracker's screens are in `public/projects/osrs-tracker/deck/`: every page at both
  sizes (`<page>.webp` 2160x1350, `phone-<page>.webp` 780x1688) in both of its themes (`-dark`). The page always shows
  the opposite theme of its own, which is what makes the deck stand out on both, with the light screens dimmed to 90% on
  a dark page. They're plain lazy `<img>`s, with the reason in `deck-side.component.ts`, so only the theme and size
  showing load. They show live data (a price, a player), so retake them now and then, all in one go: Playwright at
  1440x900 at 1.5x and 390x844 at 2x, in both colour schemes, without the cookie banner and with the pointer moved off
  the page first, or the row under the banner's button keeps its hover style. A new page is an entry in
  `deck.component.ts`'s `PAGES` and its four files.

| Piece                              | Where                                                              |
| ---------------------------------- | ------------------------------------------------------------------ |
| Sticky bar, nav, theme toggle      | `common/root-layout/`, `common/theme/theme-toggle.component.ts`    |
| Social links (hero and footer)     | `common/social-links/`                                             |
| Green field background, link style | `.field`, `.link` in `components.css`                              |
| Hero: wordmark, typed tagline, bio | `home/hero/`                                                       |
| OSRS Tracker: heading, timeline    | `home/projects/osrs-tracker/`                                      |
| Its deck of screens                | `home/projects/osrs-tracker/deck/`, moved by `deck-motion.ts`      |
| Its stack, a piece of the map      | `home/projects/osrs-tracker/osrs-stack.component.ts`               |
| The cluster section and its table  | `home/fremen-server/fremen-server.component.ts`                    |
| The map: lines, hover, replay      | `home/fremen-server/cluster-map.component.ts`, `cluster-edges.ts`  |
| The map's boxes and what they say  | `home/fremen-server/cluster-part.component.ts`, `cluster-parts.ts` |
| The last deploy and its button     | `home/fremen-server/deploy-plate.component.ts`, `last-deploy.ts`   |
| Footer bio                         | `home/about/`                                                      |

## Tests

- Specs only for logic that's complex or important. Important includes the server's behaviour (`src/server.ts`: headers,
  caching, status codes, errors; `src/server.spec.ts` runs the real Express app around a mocked engine and a temporary
  `browser/` folder) and any branch that honours an accessibility setting (reduced motion).
  `common/seo/page-meta.strategy.spec.ts` shows the component-side pattern (`TestBed` with `provideRouter`, then assert
  on the document). Break the code once to see a new spec fail.
- `ng test` fails with no spec at all, so don't delete the last one without a replacement.

## Running locally

- Worktrees in `.claude/worktrees/` use the main checkout's `node_modules`, which match its lockfile: if
  `diff -q package-lock.json ../../../package-lock.json` reports a difference, run `npm ci` in the worktree.
- The dev server (`CLAUDE.md`): check `ss -ltn | grep :4300` first, and stop it when done.
- `src/server.ts` needs the production build: `npm run build` (about 5 s; it pre-renders `/` and deletes the browser
  build's `index.csr.html`, which `npx ng build` keeps), then
  `PORT=4301 METRICS_PORT=9301 npm run serve:ssr:freek-mencke-web` (the defaults, 8080 and 9090, are often taken). Smoke
  test with `curl -s -D - http://localhost:4301/<path>`: `/` is 200 with `Cache-Control: no-cache`, no ETag and a CSP
  whose nonce is on every script and style in the page, `/.well-known/security.txt` 200, an unknown path a 302 to `/`, a
  missing file (`/x.js`) a 404, `/healthy` 200 on both ports, `/metrics` on 9301. Stop it with
  `lsof -ti:4301 -sTCP:LISTEN | xargs -r kill`.
- The image as the cluster runs it (read-only, uid 1000, no capabilities): CI doesn't build it (CD does, after the
  merge), so run it yourself after changing the `Dockerfile`, `.dockerignore` or how `src/server.ts` starts. Build it
  with `npm run docker:build`, start it with the command below, run the smoke test above once `/healthy` answers, and
  stop it with `docker stop fmw`:

  ```bash
  docker run -d --rm --name fmw --read-only --user 1000:1000 --cap-drop ALL -p 4301:8080 -p 9301:9090 freekmencke/freek-mencke-web
  ```

## Browser check

For visible changes, check the page in the browser locally, and on https://freekmencke.com after the deploy (curl only
sees the server's HTML). If Playwright is unavailable, say so rather than falling back to curl silently.

1. Start the server yourself (see Running locally); for production, wait for the deploy.
2. Scan the page with axe yourself, as the agent has no Bash: `npm run a11y -- <url>...` (`scripts/a11y/a11y-scan.mjs`)
   prints one line per WCAG 2.2 AA violation (theme, width, rule, impact, selectors) and each scan's `incomplete` count,
   in both themes at 1440, 390 and 320px, and exits 1 on violations, 2 when it can't scan. `--click=<selector>`
   (repeatable, in order) opens a state first. Once per machine: `npx playwright install --only-shell chromium`. Fix a
   finding, or turn its rule off as the script's header says, never with `exclude()`. It doesn't see the glass bar (the
   page loads at the top): `browser-checker`'s contrast script measures that. No Playwright Test suite: the browser
   check already visits the page.
3. Delegate every round to the `browser-checker` agent (without a `model`), with the URLs, what changed (colours, the
   state to show, the changed elements) and the scan's lines, so its screenshots stay out of the main session. It starts
   its own headless, isolated browser.
4. Pass on the scan's violations, its `VERDICT:`, contrast failures, keyboard issues, failed requests, console errors
   and its "Not checked" list, and send its screenshots with `SendUserFile` without `Read`ing them: it has looked. Then
   delete them and `.playwright-mcp/`, and stop the server.

The rules it follows (it reads them here):

- Desktop (1440px), phone (390px) and the smallest phone (320px), each in light and dark (emulate
  `prefers-color-scheme`, or click the toggle): the wordmark, the tagline, the deck and the timeline change layout below
  `sm`, the cluster map is its tall drawing there, and below `xs` the bar's wordmark stacks.
- Measure the contrast of changed text and icons, and which tokens their colours are, in the page: a screenshot can't
  settle a ratio or a colour.
- Click the bar's links and the theme toggle from snapshot refs, never by guessing. After a toggle, reload: the page
  must open in the chosen theme without a flash of the other.
- Scroll past the hero: the bar turns to glass (light ground, or green in dark) and shows the wordmark. Its text stays
  readable with the field and a light screenshot under it.
- OSRS Tracker's deck: drag or flick the top card and it goes under the pile; a short drag springs back. The arrows and
  the left and right keys go through it, an edge pulls its card to the top, and the switch turns every card over with
  the page still on top. The theme toggle swaps the screens to the page's opposite. The bar stays over it with a card in
  the air, and a stack box lands on its row in the table.
- The cluster map: hovering or focusing a box lights its lines and neighbours and dims the rest. The replay button
  ignores a second click while it runs and ends with focus still on it. A numbered box jumps to its row, which lands
  below the bar with a tint, and Back returns to the map.
- A screenshot per URL, width and theme, plus failed requests (an image under `/projects/`) and console errors.
- Walk changed focusable parts by keyboard: Tab order, focus visible and not under the sticky bar (WCAG 2.4.11), Enter
  and Space, and once per width a Tab onto an element scrolled under the bar.
- Under reduced motion, no infinite animation runs (the tagline's caret).
- A clean scan and walk don't make the page accessible: list what wasn't checked (alt text and label meaning, reading
  order, screen-reader output, zoom and reflow).
- Close the browser as soon as the round of checks is done.

## Deploy

The flow and the rollback are in `README.md`. For a session:

- Merging to `main` is the deploy, and the end of the job: don't wait for or watch the `CD` run unless the user asks. A
  failure shows as a failed `CD` run titled after the change.
- CD skips a commit that changes only files outside the image: `NOT_IN_IMAGE` in `.github/workflows/deploy.yml` (the
  manifest, `.claude/`, `.github/`, `.vscode/`, `README.md`, `CLAUDE.md`, `.mcp.json`, `.gitignore`, `knip.jsonc`,
  `.jscpd.json`, the ESLint, Prettier, EditorConfig and spec configs, the specs, `scripts/`, `LICENSE`). A new file that
  isn't part of the build goes in that list and in `.dockerignore`, or every change to it redeploys.
- `freek-mencke-web.yaml` reaches the cluster through Flux without a new image, and CI ignores pushes that change only
  it.
- CD's plan step (`deploy-plan.sh`) writes the commit it builds into `home/fremen-server/last-deploy.json`, in the build
  context only and never committed, so the map's last deploy is the image's own. The checked-in value only shows in
  local and CI builds.

## Commit and push

- `npx knip` (in the verify list) reports unused files, exports and dependencies. An export only its own file uses loses
  its `export`; a false positive goes in `knip.jsonc` with a comment saying why.
- `npx jscpd` (in the verify list) fails when more than 1% of `src/`'s lines (TypeScript, templates and CSS, the specs
  left out; `.jscpd.json`) are copies: move the copy into one place, never raise the threshold to pass. Lint's
  `import-x/no-cycle` fails on a circular import.
- Dependabot opens one grouped npm PR a month for minor and patch updates (`.github/dependabot.yml`, 7-day cooldown);
  majors stay by hand (`npx ng update` for Angular's). `allowScripts` in `package.json` pins each approved install
  script to a version: when an update moves one (`npm install-scripts ls` lists it), re-approve it in the same PR with
  `npm install-scripts approve <pkg>@<version>`, never by bare name.
- Conventional commits (`feat(scope): …`, `chore(deps): …`); `chore(deploy)` is reserved for CD's digest commits. No
  changelog.
- What goes straight to `main` and what needs a PR: `CLAUDE.md`. `main`'s ruleset requires a PR and the `lint`, `build`,
  `test` and `zizmor` checks; the admin account bypasses it for direct pushes, and CD's digest commits use the
  `DEPLOY_KEY` deploy key. A direct push is a deploy once CI passes.
- PRs: branch `<type>/<short-name>` (in a worktree, `git switch -c` from the `claude/…` branch), push,
  `gh pr create --base main`. Review with two subagents in parallel, without `model`: `conventions-reviewer`, and a
  `general-purpose` agent that runs `/code-review high <n>` and returns only its findings. Check each finding against
  the code before fixing it. Then `gh pr checks <n> --watch` as a background command, and `gh pr merge <n> --squash`
  once they pass (the repo squash-merges: titles end in `(#n)`).

## Security rules

The slips coding agents make most (see
[Veracode's 2025 test of 100+ LLMs](https://www.veracode.com/press-release/ai-generated-code-poses-major-security-risks-in-nearly-half-of-all-development-tasks-veracode-research-reveals/)).
`/security-review` skips hardening, so these get reviewed only because they're stated here.

- No `bypassSecurityTrust*`, and no markup written through the DOM (`nativeElement.innerHTML`), to make markup Angular
  strips render: it strips it on purpose. Put the markup in the template.
- Never loosen the CSP to silence a console error (`'unsafe-inline'`, `'unsafe-eval'`, a wildcard, a host the page
  doesn't mean to load from): give the code the nonce or remove the inline code. `style-src`'s `'unsafe-inline'` is the
  existing exception, for Angular's inline styles.
- No token, `Authorization` header or whole request body in a log line or an error message: pass the request's details
  as separate arguments, as the error handler in `src/server.ts` does.
- No hard-coded secret as a fallback (`process.env.X || '…'`): fail when it's missing.

## Review rules

What `conventions-reviewer` checks beyond the rules above. It reads this section; keep repo rules here, not in the
agent.

- The differences from `angular-conventions` above are the repo's rules: don't flag them. **violates**: a palette colour
  or a `dark:` colour pair instead of a token from `## Design`, an arbitrary value (`w-[13px]`), and
  `@angular/animations` (removed in v23; CSS or `animate.enter`/`animate.leave` instead), an inline `<svg>` icon instead
  of a Lucide component.
- Rules that span files, checked against the whole diff: a new page and its route `title`, `data['meta']` and
  `sitemap.xml` entry; a new file outside the build and `NOT_IN_IMAGE` plus `.dockerignore`.
- **breaks** here also covers: a browser-only API outside `afterNextRender` or an event handler (the pre-render fails or
  renders differently from the browser).
