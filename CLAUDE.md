# CLAUDE.md — Portfolio Working Notes

This file is the running record of our discussions about improving Luke Vang's web portfolio.
Claude Code reads it automatically at the start of each session, so decisions and ideas here carry over.

## Project overview

- Static personal portfolio hosted on **GitHub Pages** (`Luke-V-Stars.github.io`).
- Plain **HTML + CSS + a little vanilla JS** — no build step, no framework. Open `index.html` in a browser to preview.
- Files:
  - `index.html` — page content (nav, hero, about, skills, projects, contact, footer).
  - `styles.css` — all styling. Colors and fonts live in the `:root` variables at the top.
  - `script.js` — the split-flap board (`data-flap`), scroll-reveal (`class="reveal"`), and the side nav progress.
  - `favicon.svg` — the "LV" browser-tab icon (not shown on the page itself).
- Deploy = commit and push to `main`; GitHub Pages serves it.

## Design system (decided 2026-11-15)

- **Palette** (from Luke's reference image):
  - Sailor Blue `#204049` — page background
  - Mist `#becec8` — muted text
  - Driftwood `#422c1d` — text on butter, dark background glow
  - Butter `#f8e0b1` — accent: links, buttons, card titles
  - Fog `#90a6a9` and Seafoam `#c7dbc4` — background glows, skill chips
- **Dark theme** with soft blurred color blobs (`.backdrop`) in the background.
- **Glass is used sparingly:** only the project cards have `class="glass"`. Luke found glass on the nav, About and Contact panels to be too much (2026-11-15). Don't add more without asking.
- **Nav:** a fixed rail on the left edge of the screen (Luke asked for this on 2026-12-01, replacing the top-right links). One dot per section (Home, About, Projects, Contact) joined by a thin line; as you scroll the line fills with butter, passed dots fill in, and the current dot grows with a soft ring. The fill reaches a dot when that section's top crosses 30% down the screen (`ACTIVE_LINE` in `script.js`). Still plain: no bar, no background. Wide screens (1280px+): names beside the dots and the "LV" logo at the top. Medium: dots only, the name pops out on hover. Phones: a slim rail of small dots in the left margin. Sizes live in the `--rail-*` variables; `body` gets `padding-left: var(--rail-space)` so content clears the rail. Luke disliked the pill-shaped bar and the favicon shown in a circle.
- **Hero:** left-aligned split-flap board. Tiles are a soft teal (`--flap-tile: #3f5d64`, Sailor Blue blended with Fog) so they blend with the page; Luke rejected dark Driftwood tiles as too contrasting (2026-11-15). Row 1 is the name in butter letters; row 2 rotates "who I am" phrases in seafoam letters. Set through `data-flap="A|B|C"` in `index.html`; keep phrases to about 15 characters. The board always has exactly as many tiles as the current phrase (no blank padding tiles): tiles are added and removed by flipping, in the same left-to-right wave as the letters. A removed tile flips straight out (top half falls, bottom half folds up after it), with no spin to blank first; a new tile flips in blank (top swings up, bottom lands), then spins to its letter. Luke chose this over a width slide on 2026-11-23. Speed: `IN_OUT_MS` in `script.js` (same as `FLIP_MS` by default).
- **Hero photo:** `.hero-photo` frame (portrait 4:5, rounded) loads `images/profile.jpg`. Until that file exists, a dashed "Your photo here" placeholder shows (the `<img>` removes itself on error). On screens 900px and wider it sits to the right of the board; below that it sits above the name. The photo is deliberately the dominant visual (Luke: "the person behind all of the work"): up to about 400px wide on desktop, about 320px on phones, with a butter outline offset behind it. Don't shrink it. `--max-width` was raised from 960px to 1120px to make room.
- **Layout:** hero, sections and footer share one left/right edge (`--max-width` 1120px, `--gutter`). Sections are separated by a hairline and `--section-space`. About is two columns (story left, skills right), stacking on phones.
- **Headings:** Space Grotesk (Google Fonts). Body: system font.
- **Motion:** split-flap on load; everything below uses `class="reveal"`. All motion is off under `prefers-reduced-motion`.

## Conventions

- No em dashes anywhere in the site files (Luke's request, 2026-11-15). Use a comma, colon, period, or "|" instead.
- Keep it beginner-friendly: comment new CSS/HTML sections the way the existing template does.
- Change colors through the `:root` variables, not hard-coded values.
- Any JavaScript goes in `script.js`, kept small and optional (the page must still work without it).
- No React: considered on 2026-11-15 and skipped because scroll-reveal doesn't need it. Revisit only if Luke asks for the library specifically.
- Check the layout at phone width (the `@media (max-width: 600px)` block) after every visual change.

## Known issues to fix

- [x] **Add the profile photo** at `images/profile.jpg`: added 2026-12-01 (Luke at an atrium railing, 1365x2048, 153 KB). A first copy was too compressed and blurry and was swapped for this sharper one. It's still not the camera original; if Luke gets the full-size file, resize it to about 1000px wide and replace this one. The frame crops from the top, so the full width shows and the lower legs are cut off.
- [x] Project links: RFP Project links to https://onetouch.fyi (2026-11-23). NFL & NBA card links to its Vercel app https://nfl-nba-simulator.vercel.app/ with a single "View Project" button (Luke chose one button, no separate Code link, and kept the "View Project" wording to match the other cards, 2026-12-01). Metaverse Music Area card links to the repo https://github.com/Luke-V-Stars/spotify-simulation (Luke's choice, 2026-12-01). Earlier plan, if a live version is wanted later, to host the `spotify-simulation` repo on Render (it needs a Node server with WebSockets).
- [x] Contact links (Email, GitHub, LinkedIn) fixed — 2026-11-15.
- [x] Typos fixed — 2026-11-15: "involes", "others' skills", "SMP 400" → "Fortune 500" (Luke confirmed 2026-11-23; S&P 400 was a wrong guess), "Service Now" → "ServiceNow", "3d" → "3D".
- [ ] Contact blurb ends with "Please..." — replace with a real call to action.
- [ ] The About paragraph is long; split it into 2–3 shorter paragraphs or a short intro plus bullets.

## UI improvement ideas (backlog)

Ideas are ranked by impact relative to effort. Mark them `[x]` when done and note the date.

### Quick wins (CSS only)
- [x] (2026-11-15) **Stronger visual identity:** pick a distinctive color palette and a display font (e.g. Space Grotesk or Sora for headings, Inter for body text, from Google Fonts). The current mint background with a default blue accent reads as a template.
- [x] (2026-11-15) **Hero upgrade:** larger name, a gradient or animated-gradient text effect, and a subtle background (radial glow, grid, or noise texture).
- [x] (2026-11-15) **Card hover effects:** lift (`transform: translateY(-4px)`), shadow, and an accent border on hover.
- [ ] **Skill chips:** color-code them by category (technical vs. people skills), with a hover state.
- [ ] **Dark mode:** use `prefers-color-scheme` plus redefined `:root` variables.
- [x] (2026-11-15) **Smooth scrolling:** `html { scroll-behavior: smooth; }` for the nav links.
- [x] (2026-11-15) **Frosted sticky nav:** `backdrop-filter: blur()` with a semi-transparent background.

### Medium (a little JS)
- [x] (2026-11-15) **Scroll-reveal animations:** sections fade and slide in using `IntersectionObserver`.
- [ ] **Typewriter tagline:** cycles through roles ("Tech enthusiast", "AI power user", "Team leader").
- [x] (2026-12-01) **Active nav highlight:** done as the side nav rail (the current section's dot grows and the line fills with scroll progress).
- [ ] **Theme toggle button:** sun and moon icons, choice saved in `localStorage`.

### Bigger / signature features (tie into the projects)
- [ ] **Three.js hero background:** a slowly rotating particle field or starfield ("Stars" fits the username), reusing skills from the Spotify 3D project.
- [ ] **Project cards with visuals:** a screenshot or GIF for each project, tech-stack tags, and "Live demo" and "Code" buttons.
- [ ] **Interactive demo:** embed a mini version of the NFL/NBA simulator (run 1,000 sims in the browser and show a win-probability bar).
- [ ] **Case-study pages:** one page per project covering the problem, approach, result, and metrics (e.g. "70K ServiceNow tickets → X").
- [ ] **Stats strip:** animated counters such as "70K+ tickets analyzed · 50K sims per game · 3 projects".

## Discussion log

Add newest entries at the top. Format: `YYYY-MM-DD — topic — decision / next step`.

- **2026-12-08** — Replaced `resume.pdf` with "Resume v1.6 Web Page Safe" (Luke's web-safe export: no phone number or email). Scanned it, including compressed streams, for mailto/tel links, phone and email: none found. Links unchanged (still `resume.pdf`). The full v1.6 with phone and email stays offline in Luke's Downloads and must never be published. Not committed yet.
- **2026-12-01** — Added `resume.pdf` (Luke's public copy, no phone number or email; scanned for hidden mailto/tel links and metadata, none found). Linked from a third hero button "Resume" (outline style) and from the Contact list; both open in a new tab. Not added to the side nav, which lists page sections only. Checked at 1280, 390 and 320px: no horizontal scroll; on phones the Resume button wraps to its own row. Spotify card now links to the GitHub repo. Split-flap roles now lead with the resume title: IT Operator, Data Analyst, then the original four (Luke chose to add, not replace). Committed and pushed. To update the resume later, replace `resume.pdf` keeping the same name.
- **2026-12-01** — Moved the nav from the top right to a fixed rail on the left with scroll progress (Luke's request). Raised the hero's top padding (7rem desktop, 3.5rem phones) to replace the space the top nav used to take. Shrank the phone flap tiles about 5% (name 9.5vw, role 5.6vw) so "Tech Enthusiast" fits beside the rail at 320px. Verified in headless Chrome at 1440, 1280, 1279, 900, 390 and 320px: progress and active dot correct at each section, no horizontal scroll. Committed and pushed.

- **2026-11-23** — Replaced the tile slide with flip in/out (straight out, same wave as the letters, per Luke). Checked at real speed (15, 13, 11, 13, 15 tiles, no errors, at 1280 and 390px) and frame by frame on a 10x slowed copy. Committed.
- **2026-11-23** — Split-flap role row no longer pads shorter phrases with blank tiles ("AI Power User" had 2 extras, "Team Leader" 4). Tile count now follows each phrase, with tiles sliding in/out. Verified in headless Chrome at 1280 and 390px: 15 → 13 → 11 → 13 tiles, smooth resize, no layout jump, no errors. Committed and pushed.
- **2026-11-23** — Rewrote `README.md` from the generic starter template into a project README: live link, site sections, features, file table, customizing (flap phrases, photo, palette), deploy steps, repo habits, and a to-do list mirroring the known issues. No em dashes. Committed by Luke.

- **2026-11-15** — Made the hero photo the dominant visual: about 45% larger on desktop, twice as large on phones, butter outline behind it, page widened to 1120px. Verified at 1440, 1280, 900, 899, 390 and 320px. Not committed yet.
- **2026-11-15** — Split-flap tiles changed from Driftwood to soft teal. Added a hero photo area with a placeholder (waiting on Luke's photo at `images/profile.jpg`); name tiles shrink slightly on wide screens to make room. Verified at 1280, 900, 899, 390 and 320px. Not committed yet.
- **2026-11-15** — Second design pass after Luke's feedback: removed the glass nav bar and circled favicon, cut glass back to the project cards only, added the split-flap hero (name plus rotating roles: Tech Enthusiast, AI Power User, Team Leader, Web Developer; Claude picked these from the About text, Luke to confirm), and rebuilt spacing on one shared grid. Also fixed typos and removed em dashes from site files. Verified in a real-time headless browser run at 1280px, 390px and 320px. Not committed yet.
- **2026-11-15** — Redesign pass. Luke supplied a six-color palette and asked for a glass effect, an LV favicon, working contact links, and scroll-in animations. Done: dark Sailor Blue theme with glass panels, `favicon.svg`, `script.js` scroll reveal, contact links fixed. Checked in a headless browser at desktop and 390px phone width. Not committed yet. Still open: project links, typos, the "Please..." blurb.
- **2026-11-15** — Created this file. Reviewed `index.html` and `styles.css`, logged the known issues, and brainstormed the UI backlog above. Next step: Luke picks a direction (palette, fonts, and which signature feature to build first).
