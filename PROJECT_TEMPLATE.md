# How to brief a project

Fill out one brief per project using the block at the bottom. Then send a
folder (zip or Drive link) named after the project's `id`, with the files
listed below. Claude wires it up.

Every project becomes one **tile on the globe** and one **section in the
reel**, the vertical scroll that opens when someone clicks a tile.

---

## Files you send per project

Put everything in a folder named after the `id` (for example `diwali-2026/`).

**Required**
- `film.mp4`: the full piece. It plays in the reel when the project is open.
- `writeup.md`: the story, 2–3 paragraphs.

**Optional but recommended**
- `loop.mp4`: a short clip that plays on the globe tile on hover. If you
  skip it, Claude cuts one from the film.
- `still.jpg`: the frame you want on the tile. If you skip it, Claude picks
  a frame from the film. Tell us roughly where (for example "the moment the
  logo lands").
- `01.jpg`, `02.jpg`, …: key frames shown under the film in the reel.

---

## Specs

| File | Format | Size / length | Notes |
|---|---|---|---|
| `film.mp4` | H.264 mp4, silent | under ~6 MB, ~1280 px on the long edge | Any aspect ratio works. The reel frames it at its own shape. |
| `loop.mp4` | H.264 mp4, silent | 3–8 s, under ~3 MB | Must loop cleanly. Same framing as the film. |
| `still.jpg` | JPG | 960 px on the long edge | Must be an exact frame of the film, same aspect. The reel starts the film from this frame, so the cut from tile to film is seamless. |
| key frames | JPG / PNG | 2000 px on the long edge | Optional. |

Export everything in **sRGB**. Use lowercase filenames with hyphens instead
of spaces.

These limits exist because the site has to open fast on slow mobile
connections. A larger file will be compressed before it ships.

---

## What each field controls

| Field | Where it shows |
|---|---|
| `id` | URL (`/projects/<id>`) and filename prefix. Lowercase with hyphens, and unique. |
| `title` | Project heading in the reel, the hover bubble on the globe, and the browser tab. 1–3 words is best. |
| `tagline` | Short line under the title in the reel. One sentence, under 60 characters. |
| `kind` | `play` = visual / motion work. `ground` = product work. Product work sits at the ends of the globe's rows. |
| `year` | Shown next to the title in the reel. |
| `tags` | 2–4 keywords. Kept with the project for reference; the current design doesn't display them. |
| `blurb` | The 1–2 sentence hook in the reel. It's also the description when the project link is shared. Lead with what shipped or the number you're proud of. |
| `role` | Your role, e.g. "Visual + motion designer". |
| `team` | Optional, e.g. "with Nishant". |
| `client` | Company name. For your own product, leave it blank and it defaults to the project title. |
| `link` | Optional live link, e.g. `Visit Sidetake → https://sidetake.com`. |
| `writeup` | The story in the reel. Write 2–3 paragraphs, each 60–120 words: (1) the brief or problem, (2) the idea and the decisions you made, (3) what shipped and how it did. |

---

## Copy-paste block (fill one per project)

```
─────────────────────────────────
PROJECT BRIEF

id:        (lowercase-with-hyphens, e.g. diwali-2026)
title:     (1–3 words)
tagline:   (one sentence, <60 chars)
kind:      (play | ground)
year:      (e.g. 2026)
tags:      (2–4, comma-separated, e.g. Motion, Banner, Lottie)

blurb:     (1–2 sentences: lead with what shipped or the outcome)

role:      (e.g. Visual + motion designer)
team:      (optional, e.g. with Nishant)
client:    (e.g. Zepto; leave blank for your own product)
link:      (optional: label + URL)

writeup:
  ¶1 — the brief / the problem
  ¶2 — the idea and the decisions you made
  ¶3 — what shipped and the outcome (numbers if you have them)

files (in a folder named <id>/):
  film:       film.mp4
  loop:       (optional) loop.mp4
  still:      (optional) still.jpg, or "use the frame where …"
  key frames: (optional) 01.jpg, 02.jpg, …

globe position: (optional — "near the centre", "anywhere", or
                 "replace <existing id>")
─────────────────────────────────
```

---

## One thing to know: the globe has 17 slots

The globe is laid out as four rows (4 · 4 · 5 · 4) and all 17 slots are
full today. To add a project, either:

- **swap** it in for an existing one (quickest; nothing else changes), or
- **grow** the globe, which means re-balancing the rows and re-tuning the
  camera, so allow time for a visual check.

Say which you want in the brief under "globe position".

---

## For Claude: wiring it up

1. Compress the media to the specs above. Save the film to
   `public/projects/<id>.mp4`, the loop to `public/projects/thumbs/<id>.mp4`
   (with a `<id>-poster.jpg` beside it), and the still to
   `public/projects/stills/<id>.jpg`.
2. Add the entry to `projects[]` in `app/data/projects.ts`.
3. Add the `id` to `SHOWCASE_IDS`. Its position there is its globe priority:
   earlier ids sit nearer the centre.
4. Add the film's size to `FILM_SIZES`, the still's size to `STILL_SIZES`,
   and the cut point to `STILL_AT` (the fraction of the film's duration
   where the still was taken). If a still changed, bump `STILL_VERSION`.
5. If the globe grows beyond 17 slots, update `ROWS` in
   `app/components/experience/globeScene.ts`.
6. Run `npx tsc --noEmit` and `npm run build`. Then check the globe and the
   reel in a browser at desktop width and at 375 px.
