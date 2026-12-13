@AGENTS.md

# Hemang Wason — Portfolio (handoff notes for Claude)

This file is the full context for any Claude picking up this project. Read it
before touching code. Last updated: 2026-12-13 (moved to `hemang-designs/Portfolio`).

## 1. What this is

A personal portfolio site for **Hemang Wason**, a product, visual and motion
designer (ex-Zomato, currently at Zepto, also runs his own products like
Sidetake). The site is a single immersive experience: **every project sits as a
tile on a 3D globe** (Three.js). You scroll/drag to turn the globe, click a tile,
and the camera dives onto it and "match-cuts" into a vertical scroll reel of all
projects with their videos and write-ups.

- Live (Vercel): https://portfolio-eight-rho-w5zhf56bz3.vercel.app
- Vercel project name: `portfolio` (linked via `.vercel/`, not committed)
- **This repo: `hemang-designs/Portfolio`** — the current home of the code,
  carrying the full commit history.
- Earlier copies: `Hemangwason/Portfolio` (original) and
  `Hemangwason/hemang-portfolio-private` (handoff snapshot). Both stop at
  commit 1c3910c; new work goes here.

### Goals
1. Show the work (mostly campaign/illustration/motion, plus product work) in a
   memorable, non-template way. Visual direction references: **Griflan**
   (globe of tiles, grid spacing, header morph) and **errormade** (entrance).
2. **Must open fast on bad connections** (recruiters/clients in India, on
   mobile). This is a hard constraint — see section 5.
3. Smooth, calm motion. No scroll-jacking.
4. Recruiter-friendly: CV, LinkedIn, email always one click away.

## 2. Stack

- **Next.js 16.2.4** (App Router, Turbopack) — NOTE: this version has breaking
  changes vs. older Next. Read `node_modules/next/dist/docs/` before writing
  Next-specific code (see AGENTS.md). Route `params` are Promises.
- React 19.2, TypeScript 5, **Tailwind CSS v4** (via `@tailwindcss/postcss`,
  config lives in `app/globals.css` with `@theme inline`; no tailwind.config).
- **three** 0.187 for the globe (dynamically imported on the client).
- **posthog-js** for analytics (no-ops without env keys).
- Font: Hanken Grotesk via `next/font/google`.
- No test suite, no ESLint config. Type check: `npx tsc --noEmit` (passes).

### Commands
```bash
npm install
npm run dev      # dev server
npm run build    # production build
npm run start
```
`.claude/launch.json` defines preview configs: `playground` (dev, port 3005)
and `prod` (`next start -p 3006`).

### Env vars (optional) — see `.env.example` and `docs/analytics.md`
`NEXT_PUBLIC_POSTHOG_KEY`, `NEXT_PUBLIC_POSTHOG_HOST`,
`POSTHOG_PERSONAL_API_KEY` (server-only), `POSTHOG_PROJECT_ID`.
No `.env.local` is committed. `docs/analytics.md` has ready-made HogQL queries
for answering "what's happening on the site?".

## 3. Code map

```
app/
  layout.tsx                 root layout, metadata, font, <Analytics/>
  page.tsx                   "/"            -> <Experience/>
  about/page.tsx             "/about"       -> <Experience initialView="about"/>
  contact/page.tsx           "/contact"     -> <Experience initialView="contact"/>
  projects/[id]/page.tsx     "/projects/:id" -> deep link into a project (SSG for every showcase id)
  ground/page.tsx, play/page.tsx   redirect("/") — old split, retired
  globals.css                design tokens, atmosphere bg, glass, header grid, animations
  data/projects.ts           ALL content: Project type, projects[], SHOWCASE_IDS order,
                             stills/films sizes + still timestamps, helpers
  components/Analytics.tsx   PostHog init (gated on env)
  components/experience/
    Experience.tsx           the whole app shell: view state (board/about/contact/project),
                             URL sync (pushState/popstate), loader, fly-in/out orchestration,
                             QuickView bubble, WebGL-failure fallback grid, sr-only project nav
    globeScene.ts            Three.js globe: tile layout on sphere, camera, wheel/drag/touch,
                             hover loops, flyIn (dive + morph tile flat = match cut), flyOut, enter
    globeSurface.ts          sphere constants (R, grid cell sizes), pearl material, grid lines
    globeSheen.ts            scroll-driven sheen sweep on the globe
    globeAutopilot.ts        idle auto-rotation (drifts after 2.6s idle, hands control back on input)
    ProjectReel.tsx          vertical scroll of all projects after a tile is opened: tilt-in media,
                             lazy video sources, play-from-still, text reveal
    Headers.tsx              BoardHeader (Griflan-style grid header: Home/About/Work/X/Link/Say hello,
                             wordmark w/ colour sweep) + PillHeader (compact header inside the reel)
    Panels.tsx               About (left) and Contact (right) slide-in glass panels
    Loader.tsx, GradientOrb.tsx, Ticker.tsx   boot screen, iridescent orb, bottom ticker capsule
    links.ts                 EMAIL, LINKEDIN_URL, X_URL, CV_URL, INSTAGRAM_URL (empty), LIVE_SITES,
                             BOARD_TICKER lines
    network.ts               isConstrainedNetwork(): Data Saver / ≤3G => skip optional video
public/
  hemang-wason-cv.pdf, favicons, site.webmanifest
  projects/<id>.mp4           full-length film per project (shown in the reel)
  projects/thumbs/            short hover loops for globe tiles
  projects/stills/<id>.jpg    one hand-picked 960px frame per project (tiles + posters)
  projects/sidetake-screens/, *-process.webp   extra material for product projects
PROJECT_TEMPLATE.md           brief template Hemang fills to add a project (globe + reel,
                             media specs, 17-slot note, wiring steps for Claude)
docs/analytics.md             PostHog setup + HogQL query cookbook
```

### How a project flows through the system
1. Entry in `projects[]` in `app/data/projects.ts` (id, title, kind
   `"play"` = visual/motion or `"ground"` = product, year, tags, blurb,
   writeup[], thumbnail loop, masthead film, optional screens/process/gallery,
   role/team/client/link).
2. Its id must be in `SHOWCASE_IDS` — **that order is the globe's slot
   priority** (first ids land in the centre, product work at the row ends) and
   also the reel/QuickView order.
3. Add sizes to `STILL_SIZES`, `FILM_SIZES`, and the cut point to `STILL_AT`
   (fraction of the film duration where the still was taken — the reel starts
   playback from there so the cut is seamless). Bump `STILL_VERSION` when
   stills change (cache-busting; `/projects/*` is served `immutable`).
4. The globe layout is 4 rows of 4·4·5·4 = **17 slots** (`ROWS` in
   `globeScene.ts`). There are 17 projects now. Adding an 18th needs a row
   count change (and likely re-tuning of `REFERENCE_*`/tilt limits).

### Current showcase (17, in globe priority order)
zepto-club, healthy-high-five, asia-cup-2025, independence-day-banner,
halloween-zomato, goat-offers-bumrah, durga-puja-pandal, diya-rush,
street-football, raksha-bandhan, zomato-plus-identity, onam, zepto-turns-5,
then product: jexlin, sidetalk, sidetake, sid-voice-host.
(Removed earlier: Boomerang, Crater.)

## 4. History / evolution (Apr 22 → Dec 2026)

1. **v1 (Apr)** — "hemang's playground": card grid home, project modal with
   video masthead + long write-up, `/ground` (product) and `/play` (visual)
   split pages, a cursor-following ghost ("Boo"), "Live in the wild" section,
   pinned horizontal showcase. Heavy perf passes (video compression 61→29 MB,
   poster-first cards, deferred video mount).
2. **Mid** — dark "dimension" for /ground and /play with portal transition,
   brucira-style case-study grid, PostHog analytics, Sidetake screens + design
   board flow viewer, Zepto campaigns added (Street Football, Zepto Turns 5),
   hero switched to "currently Zepto, ex-Zomato".
3. **Revamp (Nov)** — scrapped the grid: tech-forward design console → light
   globe with errormade entrance → **Griflan-style board** → final **white
   iridescent globe** with gradient grid, scroll sheen, header morph, logo
   sweep, true match cut from tile into the reel, idle auto-rotation, cursor
   light, even tile spacing, "Work" tab in the top bar. `/ground` and `/play`
   now just redirect to `/`.
4. **Dec** — moved to `hemang-designs/Portfolio`: real README, project template
   rewritten for the globe/reel pipeline, unused assets removed.

## 5. Decisions & standing rules (from Hemang — follow these)

- **Performance budget is non-negotiable.** Prefer stills over video for
  thumbnails; hover loops short (3–8 s), silent, H.264, < ~3 MB; full films
  cap ~6 MB. Lazy-load everything below the fold; never eagerly load every
  project's media. Keep `isConstrainedNetwork()` gating and lazy `data-src`
  video pattern in ProjectReel. Don't add heavy deps for small wins. Three.js
  is dynamically imported — keep it that way.
- **No scroll hijacking.** Never `preventDefault` a wheel event for page
  scroll or call `window.scrollBy` inside wheel/scroll handlers. For any
  pinned/horizontal section use sticky-pin (tall wrapper, `position: sticky`
  stage, transform derived from `getBoundingClientRect` in rAF) and
  `overflow-x: clip` not `hidden`. (The globe canvas itself owns wheel input
  because the page is a fixed, non-scrolling shell — that's intentional.)
- **Motion is deliberately calm** (constants at top of `globeScene.ts`).
  Respect `prefers-reduced-motion` (autopilot and sheen already do).
- **Product ("ground") projects:** `client` defaults to the same as `title`
  unless Hemang names a parent company.
- **Canonical descriptions:**
  - *Jexlin Designs* (jexlindesigns.com) = streetwear label / D2C store.
    Never "interior studio".
  - *Sidetake* (sidetake.com) = a focus/attention instrument for creative
    people (iOS): 5-stage creative-process taxonomy (Referencing, Ideation,
    Execution, Editing, Drift), a 20-state Gem system instead of streaks,
    blocks drift apps via FamilyControls; "a camera app for your attention".
    Not a productivity/task app, not a voice-memo AI tool, not an edtech or
    mentorship platform (mentors are secondary "instruments" inside it).
- Footer/role wording: "Product Builder" / "product, visual and motion
  designer". About copy cites: Street Football 940K players, Zepto Turns 5
  reached 1.81M, featured by LottieFiles and Adobe.
- Light theme only (warm off-white `#f6f4f2`, iridescent blush/peach/periwinkle/
  lilac fields, near-black ink `#17151b`, accent `#6d55f0`). Design tokens are
  CSS variables in `globals.css` — use them, don't hardcode.
- Commits: conventional style (`feat:`, `fix:`, `perf:`, `chore:`), short
  plain-English subjects.

## 6. Current state

- Type check and production build pass. Vercel still deploys from the
  original repo; point the `portfolio` Vercel project at
  `hemang-designs/Portfolio` (Settings → Git) to deploy from here.
- Package renamed `hemang-playground` → `portfolio`.
- Routes working: `/`, `/about`, `/contact`, `/projects/<id>` (deep links fly
  straight into that project), browser back/forward and Esc handled.
- WebGL failure falls back to a flat grid of stills.
- Accessibility: sr-only nav listing every project; canvas has aria-label;
  panels use `inert` when closed.

## 7. Open issues / loose ends

- `INSTAGRAM_URL` in `links.ts` is empty — header shows X as fallback. Needs
  Hemang's Instagram URL.
- Root-level `public/projects/<id>-poster.jpg` files are only referenced by
  `masthead.poster` in the data; the reel uses `stills/` instead. Probably
  removable, but check first.
- `tags`, `accent`, `emoji`, `screens`, `explorations` and `process` on
  `Project` are not rendered by the current UI (left over from the card grid).
- Globe is hard-capped at 17 slots; adding/removing projects needs `ROWS`
  re-balanced.
- `app/data/projects.ts` is ~780 lines — could be split (content vs. media
  metadata) if it grows.
- No automated tests (visual regression / e2e) yet.
- Loose raw recordings at repo root (`Comp 1_1.mp4`, `Demo walkthrough (1).mp4`)
  are gitignored on purpose.

## 8. Suggested next steps

1. Get Hemang's Instagram URL into `links.ts`.
2. Real-device QA pass on low-end Android + slow 3G (Lighthouse; CWV targets
   LCP < 2.5 s, CLS < 0.1, INP < 200 ms). Check loader → globe arrival timing.
3. Add OG image / per-project social cards (project pages already set
   `openGraph.images` to the still; consider a branded home OG image).
4. Point Vercel at this repo.
5. Decide on a custom domain (currently the default vercel.app URL).
6. Optional: Playwright smoke test (home loads, tile click opens reel, deep
   link `/projects/zepto-club` works, Esc closes).

## 9. Working with Hemang

- He's a designer first: explain changes in plain visual terms; show
  screenshots of the result rather than describing it.
- He references other sites by name (Griflan, errormade, brucira) as visual
  direction — look them up rather than guessing.
- Verify visually in the browser (desktop + 375px mobile) before saying done.
