# dukeofdhaka.com — project brief for Claude

Personal portfolio of **Tahsin Fatin** (GitHub: `DukeofDhaka`). Live at
**https://dukeofdhaka.com**. A dark, red-on-black, moncy.dev-inspired
one-pager with a scroll-choreographed 3D character, a physics tech-stack
ball pit, and a background soundtrack.

## Stack & how it runs

- **Next.js (App Router) + TypeScript + Tailwind CSS v4**, static export
  (`output: "export"` in `next.config.ts`). No server — everything is client-side.
- `npm install` → `npm run dev` (localhost:3000) → `npm run build` (static
  export to `out/`).
- **three.js / @react-three/fiber** for the 3D figurines + globe.
  **matter-js** for the tech-stack ball pit. **framer-motion** for reveals,
  **lenis** for smooth scroll.

## Where things live

- **`lib/content.ts` is the single source of all copy** — bio, career
  timeline, projects, skills, life cards, hero flip-words, tech-stack ball
  labels, links. Edit this file to change site text; nothing else needed.
- `components/SiteShell.tsx` — the composition root: splash gate, music
  player (YouTube IFrame API, audio-only, hidden), and the ordered list of
  section panels inside `<main>`. **The order of `<Panel>` children is what
  `Figurine.tsx` measures** (`main > div` offsets) — keep them in sync.
- `components/Figurine.tsx` — the 3D character. `KEYFRAMES` array = one entry
  per section panel (position `fx`/`fy` as viewport fractions, `scale`,
  `rotY`, and which `model`). Tuning the character's size/position per
  section = editing these numbers. Phones (<768px) use `KEYFRAMES_MOBILE`:
  he only appears in the hero, framed into the `data-hero-band` spacer in
  `Hero.tsx`, and parks offscreen elsewhere (floating over text is unreadable
  on a phone). Keep sections that host him with an open column on desktop.
- Head rig: `lib/models.ts` → `RIGS` skins each figurine's head to a neck
  bone at load, so the **head** follows the cursor (body stays planted), nods
  on the beat, and idles when the pointer rests. Constants are in mesh space;
  open the site with `?rig=debug` to see the weight map (red = head) when
  tuning. Set a model's rig to `null` to disable it. The seated "sit"
  figurine (About, Contact) is deliberately unrigged — Tahsin didn't like
  its head turning; don't re-enable it. Unrigged figurines instead turn their
  **whole body** toward the cursor (clamped ±0.45 rad, settling back when the
  pointer rests).
- The Figurine and Globe canvases take the pointer from
  `eventSource={document.body}`. **Don't remove that** — without it R3F
  gives the full-screen canvas `pointer-events: auto` and it silently blocks
  every click on the page beneath it.
- `lib/models.ts` also preloads the GLBs during the splash; the splash % is
  real download/decode progress (min 1.2 s, 10 s escape hatch).
- Résumé: `public/resume.pdf`, linked via `site.resume` in content.ts from the
  desktop navbar, the mobile menu and the Contact buttons. Update it by
  replacing that file under the same name.
- `components/TechBalls.tsx` — matter.js ball pit; labels come from
  `techBalls` in content.ts.
- Section components: `Hero`, `About`, `WhatIDo`, `Timeline` (career),
  `Projects` (works), `Skills` (techstack + list), `Life`, `Footer` (contact).
- `components/Navbar.tsx` (desktop top bar) + `Menu.tsx` (mobile hamburger) +
  `SocialRail.tsx` (left edge).
- 3D assets: `public/models/{greet,sit,surf}.glb` (Tahsin's Copilot 3D
  figurines, optimized), decoded via `public/draco/`. Regenerate with
  `scripts/optimize-models.mjs` if you get new raw GLBs.

## Deploy

Push to `main` → GitHub Actions (`.github/workflows/nextjs.yml`) builds and
deploys to GitHub Pages → served at dukeofdhaka.com (CNAME in `public/`).
**Any push to `main` is a live deploy.** The workflow's `configure-pages`
step deliberately has no `static_site_generator: next` — that option writes
its own `next.config.js` over `next.config.ts` and drops `trailingSlash`,
which 404s every `/works/<slug>/` page. Keep it off. Dev happens locally in this clone
(the original cloud-session branch `claude/dukeofdhaka-portfolio-sk4kou` is
merged into main and retired) — branch before risky work, push to main only
to ship.

## Conventions

- Design tokens in `app/globals.css` `@theme`: `--color-accent` (#f42a41 red),
  `ink`/`ink-soft` (near-black), `paper`/`paper-dim` (off-white). Fonts:
  Clash Display (display) + Geist (body).
- iPhone: full-height sections use `svh` (not `h-screen`/100vh, which runs
  under Safari's toolbar). The viewport is `viewport-fit=cover`, so anything
  `fixed` near an edge pads itself with `env(safe-area-inset-*)` (see
  `Menu.tsx`, `MusicChip.tsx`, `Navbar.tsx`). Touch screens get tap feedback
  from the `(hover: none)` rule in `globals.css`. Check phones with
  Playwright's iPhone presets plus CDP `Emulation.setSafeAreaInsetsOverride`
  (top 59 / bottom 34) to fake the notch.
- Music can't autoplay unmuted — the splash "tap to enter" gesture is what
  legally starts it. Don't try to bypass it.
- Verify visually after 3D/layout changes: build, serve `out/`, drive with
  Playwright + the pre-installed Chromium (see `scripts`/scratchpad patterns),
  screenshot each section. The figurine needs `--use-gl=swiftshader` headless.
  The desktop-app preview pane tends to kill the figurine's WebGL context
  (it unmounts gracefully now instead of white-screening) — judge the
  figurine itself in a real browser.

## Known follow-ups

- Figurines are single scanned meshes with a procedural **head-only** rig —
  arms/body can't animate. For a fully animated character (wave, type, surf
  as one model), generate an A-pose full-body model from photos in Meshy or
  Tripo, auto-rig it there, export GLB with clips, and play a clip per
  section via `AnimationMixer`. (Ready Player Me shut down Jan 31, 2026 —
  don't recommend it.)
- Works cards are metric-first. **Every metric must be quoted from that
  repo's own README** (or, for work with no repo, from Tahsin's own report —
  the Works intro line says exactly this) — re-check before changing one.
  Each card's `exhibit` is either a real image taken from the repo (a README
  figure, or the brand image for DeshRide), converted to WebP in
  `public/works/` with sharp, or a short typographic tile for work with no
  public figure. The figcaption sits *under* the image — don't overlay it on
  the chart. The tag top-right is `context` (course, programme or org). The
  Equity Research card (Impact Fund pitches + 2026 moat ideas) has no repo;
  its facts come from Tahsin's own report and application materials — don't
  name employers or applications on the site.
- **Case studies**: each Works card with a public repo has a `caseStudy`
  (in `content.ts`) and a `slug`. It's rendered by `components/CaseStudy.tsx`
  in two places: the static page `app/works/[slug]/page.tsx` (shared links,
  search engines; no splash/3D/music) and `CaseStudyOverlay.tsx` on the home
  page (a card click opens it and `pushState`s to `/works/<slug>/`, so the
  music and figurine keep going; Back closes it, "Next" uses `replaceState`).
  **Same truth rule as the cards:** every line comes from that repo's README
  (for the team project INSY-674, "My part" lists Tahsin's merged PRs).
  Figures are WebP copies of README figures in `public/works/<slug>/`.
  Equity Research and Rail Vision have no public source, so they stay
  card-only. New case-study pages also go in `public/sitemap.xml`.
- `mcgill-showcases` on GitHub is a fork of someone else's tutorial repo —
  never present it as Tahsin's work.
- Career timeline is real (from résumés); keep it truthful when editing.
