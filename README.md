# Portfolio

The portfolio of **Hemang Wason**, a product, visual and motion designer
(currently at Zepto, ex-Zomato, building Sidetake).

Every project sits as a tile on a 3D globe. Drag or scroll to turn it, then
click a tile. The camera dives onto that tile and cuts into a vertical reel of
all the work, each piece with its film and write-up.

**Live:** https://portfolio-eight-rho-w5zhf56bz3.vercel.app

## Stack

- Next.js 16 (App Router, Turbopack), React 19, TypeScript
- Tailwind CSS v4 (tokens live in `app/globals.css`; there is no `tailwind.config`)
- three.js for the globe, loaded dynamically on the client
- posthog-js for analytics (does nothing unless the env keys are set)

## Run it

```bash
npm install
npm run dev
```

Open http://localhost:3000.

```bash
npm run build && npm run start
```

To type-check: `npx tsc --noEmit`.

### Environment variables (optional)

Copy `.env.example` to `.env.local`. Analytics stays off until
`NEXT_PUBLIC_POSTHOG_KEY` is set. See `docs/analytics.md` for setup and
ready-made queries.

## Routes

| Path | What it shows |
| --- | --- |
| `/` | The globe |
| `/about` | Globe with the About panel open |
| `/contact` | Globe with the Contact panel open |
| `/projects/<id>` | Deep link straight into one project in the reel |

`/ground` and `/play` are older routes; they redirect to `/`.

## Where things live

| Path | Contents |
| --- | --- |
| `app/data/projects.ts` | All content: every project, the globe order (`SHOWCASE_IDS`), and media sizes |
| `app/components/experience/` | The globe (`globeScene.ts`), the reel (`ProjectReel.tsx`), headers, panels, loader |
| `app/components/experience/links.ts` | Email, LinkedIn, X, CV and ticker copy |
| `public/projects/` | Films (`<id>.mp4`), hover loops (`thumbs/`), stills (`stills/`) |
| `PROJECT_TEMPLATE.md` | How to brief and add a new project |
| `CLAUDE.md` | Full handoff notes: decisions, rules, history, open issues |

## Performance rules

The site has to open fast on slow mobile connections:

- Tiles use stills. A hover loop plays only on hover.
- Films load lazily.
- Optional video is skipped on Data Saver or connections of 3G and slower.
- Everything under `/projects/*` is cached as `immutable`. When a file there
  changes, bump the version query string so browsers fetch the new one.
