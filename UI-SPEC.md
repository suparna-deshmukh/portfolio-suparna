# Suparna Deshmukh · Portfolio — UI Specification (end to end)

Complete, file-accurate description of every screen, component, animation and state on the site.
Source of truth: the code in this repo (Next.js 16 App Router, TypeScript, hand-rolled CSS).
If code and this doc disagree, the code wins — update the doc.

---

## 0. Overview

A single-page portfolio built like a **working PM's bench**: paper sheets, rubber stamps,
ledger rules, file tabs and an ink-pressed stamp language. It is deliberately *not*
a resume — every section is a physical object that animates its own proof.

| # | Section | id | One-line concept |
|---|---------|----|------------------|
| 1 | Hero | `#hero` | Name plate (title block) + annotated exhibit of her life, pinned on a cross-grid |
| 2 | Experience | `#experience` | "The route so far" — sticky route manifest on a dashed road with a driven trail |
| 3 | Projects | `#projects` | Two stacked case-study cards, each with a self-animating "evidence" illustration |
| 4 | Corporate Projects | `#corporate` | Three 180DC-style engagement files, each with a self-stamping mini paper |
| 5 | Data Projects | `#data` | Four ruled ledger cards with one infographic each |
| 6 | About | `#about` | Magazine spread: quote/bio/education left, positions + honors right (25/75) |
| 7 | Contact | `#contact` | "After hours" night desk: warm black, orange threads, form on a light sheet |
| 8 | End | — | Page-corner curl on scroll-out + `p99` load-timing easter egg |

Page order (`app/page.tsx`): Hero → Experience → Projects → Corporate → DataLedger →
About → Contact(+Footer) → PageMotion → EndPull.

Stack: Next.js 16.4.5 (Turbopack), React 19, TypeScript, no UI framework, no CSS framework.
All motion is CSS + a few rAF/timeout loops, gated by `html.motion-ok` and
`prefers-reduced-motion: reduce` (no-JS and reduced-motion always show final states).

Local only — **no git remote exists; never push.** Dev server: port **3210**
(`python3 dev-daemon.py`), verified with `npx tsc --noEmit` + headless screenshots.

---

## 1. File map

```
app/
  layout.tsx                 fonts, metadata, Header, FloatNav, P99Panel, ViewTransitionResolver,
                             noscript fallbacks (exhibit fit + JS-only controls)
  page.tsx                   home section order
  globals.css                tokens, chrome, bands, section header, cases, report/board, ledgers
  hero-left.css              hero title block (name plate + rows)
  hero-right.css             exhibit: objects, notes, callouts
  route.css                  experience: manifest, road, stations
  corporate.css              corporate files + mini-doc + emblems
  about.css                  about spread, panels, honors
  contact.css                contact night desk + form
  endpull.css                page curl
  topnav.css                 float nav pill
  typography.css             P3-1: balance/pretty/hanging-punctuation/tabular-nums
  micro-interactions.css     P3-2: press, underline draw, chip ink-sweep, toast offset, focus ring
  print.css                  P3-4: full-site print stylesheet (chrome off, one column, disclosures open)
  lib/
    site.ts                  ALL home data: EXPERIENCE, CORPORATE, POSITIONS, ACHIEVEMENTS,
                             EDUCATION, NAV_SECTIONS, SOCIALS, LOG, EMAIL/PHONE, URLs,
                             DATA_LEDGERS (data projects), HERO_LINE, CORPORATE_LEDE,
                             METHOD_STEPS, ATTRIBUTION_LEGEND; link() render guard,
                             assertNoDeadLinks() + assertSections() dev assertions
    metrics.ts               METRICS registry: every printed number, once, with source + asOf;
                             m(id) lookup, assertMetrics() dev-time rate check
    timeline.ts              useTimeline: declarative steps, finished first frame,
                             visibility/tab pause, loop?: false (play-once), tl.replay()
    resume.ts                RESUME copy — only home for /resume and the PDF; assertResume()
                             house-style lint (125-char lines, banned symbols, **bold**)
    content.ts               PROJECTS (full case bodies, stats ids), NOW
    posts.ts                 case/post helpers, readMinutes, dev-only assertExcerpts
    hooks.ts                 usePrefersReducedMotion, useVisibleLoop, useInViewOnce,
                             useSectionArrival, useBandPause, istTime, SECTION_EVENT
  components/
    Header.tsx  FloatNav.tsx  PageMotion.tsx  SectionHeader.tsx  SecRef.tsx  CountUp.tsx  MetricTip.tsx
    Proof.tsx  Attribution.tsx  Disclosure.tsx  ProvenanceChip.tsx  Stamp.tsx
    Hero.tsx  HeroLetterhead.tsx  HeroExhibit.tsx  AskCartPhone.tsx
    Experience.tsx
    Projects.tsx  VisibleCard.tsx  ProjectSignatures.tsx
    AskCartReport.tsx  InsightFlow.tsx  ResearchBoard.tsx  FitStage.tsx
    CorporateFiles.tsx
    DataLedger.tsx
    About.tsx  AboutExtras.tsx (CurrentlyTicker)
    Contact.tsx  ContactThreads.tsx  SocialCards.tsx  GitHubGraph.tsx  useContributions.ts
    Signature.tsx  Footer.tsx  P99Hint.tsx  P99Panel.tsx
    EndPull.tsx
    Article.tsx  ReplyCard.tsx  PilePage.tsx  Toc.tsx  ViewTransitionLink.tsx  MarkOnRead.tsx
  projects/[slug]/page.tsx   case-study article route (static)
  resume/
    page.tsx                 /resume — one A4 sheet, print-first
  resume.css                 resume sheet type scale + @page A4 print rules
api/
  contact/route.ts           POST /api/contact (mailer)
  github/route.ts            GET /api/github (contribution data for the contact social card)
public/images/…              hero portrait, campus sketch, project covers
```

---

## 2. Design tokens (`app/globals.css`)

### 2.1 Typography

| Token | Font | Notes |
|---|---|---|
| `--fd` (display) | **Fraunces** (self-hosted variable woff2, weights 100–900 declared, `--font-display-var`; no italic — none is used) | section titles, big numbers, name, quotes |
| `--fb` (body) | **Satoshi** (local woff2: 400/500/700) | all body copy, buttons |
| `--fm` (mono) | **DM Mono** (400/500) | labels, metrics, chips, meta, clocks |

* All faces load via `next/font` with `display: swap`; the two local faces use
  `adjustFontFallback` (measured against Arial) so swap causes no layout shift.
  `font-optical-sizing: auto` on `:root` drives Fraunces' opsz axis.
* Licensing: see `LICENSES.md` (all three are OFL 1.1). The static
  `Fraunces-Latin-600*.ttf` / `Satoshi-*.ttf` instances exist only for
  `next/og` (see §19).

Type roles: `--t-xl: clamp(40px,4.8vw,64px)`, `--t-l: clamp(30px,3.2vw,42px)`,
`--t-m: 28px`, `--t-s: 22px`, `--t-lead: 17px`, `--t-body: 16.5px` (body line-height 1.6),
`--t-meta: 12.5px`.

### 2.2 Colors

Light (`:root,[data-theme="light"]`)

| token | value | token | value |
|---|---|---|---|
| `--bg` | `#F1F4EF` | `--line` | `rgba(21,33,26,.09)` |
| `--surf` | `#FAFCF8` | `--lineS` | `rgba(21,33,26,.16)` |
| `--surf2` | `#E3EAE0` | `--lineF` | `rgba(21,33,26,.04)` |
| `--fg` | `#15211A` | `--tint` | `rgba(21,33,26,.05)` |
| `--dim` | `rgba(21,33,26,.72)` | `--press` | `rgba(21,33,26,.10)` |
| `--dimmer` | `rgba(21,33,26,.70)` | `--acc` | `#177E5B` (pine green) |
| | | `--accInk` | `#F4FAF7` | `--accText` | `#146248` |
| `--err` | `#B3261E` | `--focus` | `#146248` |

Dark (`[data-theme="dark"]`)

| token | value | token | value |
|---|---|---|---|
| `--bg` | `#0E1512` | `--line` | `rgba(236,243,238,.08)` |
| `--surf` | `#161F1A` | `--lineS` | `rgba(236,243,238,.15)` |
| `--surf2` | `#1F2B24` | `--tint` | `rgba(236,243,238,.07)` |
| `--fg` | `#ECF3EE` | `--acc` | `#4FD3A0` (mint) |
| `--dim` | `rgba(236,243,238,.78)` | `--accText` | `#4FD3A0` |
| `--dimmer` | `#9FB2A6` | `--err` | `#FF8A6B` |

Per-band palettes (override tokens on the band element):

* **Projects band** — light: `--bg:#E4EBE2` (bone/clay), dark: `--bg:#0F1713`.
  The band background crossfades between three tints as the stacked cards change
  (`@property --pjbg/--pjacc`, transition .6s): `tm` and `fl` both ride the green
  family — `tm` `#177E5B` / `#146248`, `fl` `--pa-fl` (light `#2E8562` / text
  `#1E6B4C`, dark `#55D6A5`; punch pass: the Research Agent card moved from
  blue-grey to the AskCart extractor's green), `vx` sage `#E0EBE4` / `#5FA98C`.
* **Corporate band** — `.band-sand`: `--bg: var(--surf2)` (one step darker than the page).
* **Contact band** — `.band-night`, fixed in both themes: bg `#0D1411` (dark theme `#0A0F0C`),
  `--surf:#1C1712`, `--fg:#F4EFE7`, **`--acc:#FF8533`** (after-hours orange). The form card
  inside re-scopes to light tokens (a light sheet on the dark desk).
* **GitHub graph** (contact social card): contribution greens `--gh0…--gh4`
  light `#E1E8DF → #1F8460`; dark = accent-alpha ramp.

Shared: `--accSoft` (acc 10%), `--accB` (acc 30%), `--glow` (two soft accent shadows)
defined on `*` for cheap reuse. Selection = accent bg / `--accInk` text.
Scrollbar: 10px, thumb `--lineS` with 3px `--bg` border.

### 2.3 Space, radius, motion

| token | value |
|---|---|
| `--pad` | `clamp(20px,5vw,64px)` (page inline padding; `.wrap` max-width 1440px) |
| `--sec` | `clamp(80px,10vw,128px)` |
| `--s-sec` | `clamp(64px,7vw,96px)` (section bottom) |
| `--s-head` | `clamp(20px,2vw,28px)` |
| `--r` / `--rS` | 14px / 8px |
| `--ease` | `cubic-bezier(.16,1,.3,1)` (fast-out slow-in) |
| `--settle` | `linear(0,.34 8%,.76 16%,.97 26%,1.035 35%,1.01 47%,1)` — springy overshoot; used for **every stamp slam and verdict** (global; previously broken when scoped to `.case` only) |

`html{scroll-behavior:smooth;scroll-padding-top:64px}` (56px ≤760px; smooth off under
prefers-reduced-motion). `:focus-visible{outline:2px solid var(--focus);offset 3px}`.

### 2.4 Themes

* Preference: **system** (default), light, dark — stored in `localStorage.theme`,
  resolved to `html[data-theme="light"|"dark"]` by an inline pre-paint script in
  `<head>` (no flash; the static `data-theme="light"` attribute is the no-JS
  fallback). The script also sets `style.colorScheme`. `suppressHydrationWarning`
  on `<html>`. Broadcast via `themechange` event.
* `DEFAULT_THEME`, `NEXT_THEME`, `THEME_COLORS`, `resolveTheme` live in `site.ts`.
* Toggle: cycles system → light → dark (half-filled circle / sun / moon icon).
  Accessible name states the current mode and the next one. While the preference
  is system, a `prefers-color-scheme` change listener re-resolves live. On every
  apply, the `meta[name="theme-color"]` tags (light/dark media variants from
  `viewport`) are updated to `THEME_COLORS`. Uses
  `document.startViewTransition` with a **circle wipe from the click point**
  (550ms, `cubic-bezier(.65,0,.35,1)`,
  `pseudoElement:'::view-transition-new(root)'`); falls back to instant apply when
  unsupported or reduced motion.

---

## 3. Global chrome

### 3.1 Skip link & scrollbar
`.skip` off-screen until focused ("Skip to content").

### 3.2 Header (`Header.tsx`)
Fixed top bar; transparent until 80px scroll (a 1px sentinel + IntersectionObserver —
no scroll listener) → `.scrolled` (bg `--navBg`, blur, `--navShadow`, border).

* Left: wordmark — full "Suparna Deshmukh" (Fraunces) on wide screens, "SD" monogram
  below. Links to `/`.
* Right cluster:
  * **Location pill**: `Bengaluru · --:-- IST` — live IST clock (30s tick,
    `suppressHydrationWarning`), pulsing presence dot, mono digits.
  * **Resume ↗** — `RESUME_URL` (currently `#` — TODO).
  * **Let's talk** — pill button → `#contact` (or `/#contact` on other routes).
  * **Theme toggle** (above).

### 3.3 FloatNav (`FloatNav.tsx`, `topnav.css`)
Fixed bottom-center pill, home route only.

* One line-icon per section, drawn from the site's own objects: experience = route
  manifest card, projects = shipped box, corporate = ring binder, data = database
  cylinder, about = ID badge, contact = paper plane.
* Sliding indicator: a fixed-width pill moved with `translateX + scaleX` (transform
  only, no reflow), opacity fade when no active section.
* Thin per-section **reading progress** line across the pill (rAF-throttled).
* Active section comes from the shared `sectionchange` event (see §4.4).
* Phones (≤640px): auto-hides on scroll down, reappears on scroll up or section change
  (stays visible 1200ms after a change). Phones in landscape (viewport height ≤500px):
  hidden entirely.

### 3.4 Footer (`Footer.tsx`)
`© 2026 Suparna Deshmukh` + **P99Hint**: `p 9 9` keycaps — "see how fast this page
loaded" — opens `P99Panel` (same as pressing `p99` on the keyboard: load/perf readout).

---

## 4. Motion system (how all animation is governed)

1. **`html.motion-ok`** — added by the inline pre-paint script (layout.tsx) when JS is
   on, the user hasn't requested reduced motion, and the user's Motion control is on.
   Every entrance *pre-state* (hidden/offset) is scoped under `html.motion-ok …`, so
   no-JS, reduced-motion and old browsers always show the final composition.
2. **`useVisibleLoop(ref, start, stop, enabled)`** — starts/stops a JS loop as the
   element crosses the viewport (IO threshold .05) and as the tab hides; also toggles
   `.paused` on the host, which pauses the associated CSS loops.
3. **`useInViewOnce(ref, threshold)`** — one-shot reveal flag (booleans → classes).
4. **`useSectionArrival`** — (a) marks each `main section[id]` `data-arrived` when its
   top is 15% inside the viewport (section headers draw in exactly then); (b) broadcasts
   `sectionchange` for the section crossing the reading line (rootMargin −40%/−55%) —
   drives FloatNav + the experience manifest's active row.
5. **`useBandPause`** — `.paused` on `main > section.band` while off-screen
   (`animation-play-state:paused` for all band background loops).
6. **`CountUp`** — numbers count up on first in-view (tabular-nums; the 96.5 gauge uses
   registered `@property --tra/--trb` counters instead).
7. **View transitions** — theme circle wipe (§2.4) and case-card title/media
   (`view-transition-name: case-title-*` / `case-media-*` via `ViewTransitionLink`).
8. **`prefers-reduced-motion: reduce`** — smooth scroll off, all loops disabled, every
   animated figure has an explicit static fallback (stamps visible, verdicts shown,
   gauges full, marquee static).
9. **Motion: On/Off (user control, P1-5)** — `app/lib/motion.ts`:
   * `localStorage.motion` (`'on'|'off'`, default on). The pre-paint script adds
     `html.motion-off` for a stored `'off'` and *never* sets `motion-ok`.
   * `html.motion-off` CSS (globals.css): every animation collapses to one instant
     iteration (`duration:1ms, delay:-1ms, iteration-count:1`) and every transition to
     `1ms`, so all loops land on a finished frame and one-shots complete instantly —
     WCAG 2.2.2. JS-driven loops keep running their timers but each step is visually
     finished.
   * Controls: a wave icon button in the header (next to the theme toggle) and a
     "Motion: on/off" pill in the footer; both share `useMotionPref()` (subscribes to
     the `motionchange` event), so they always agree.
10. **Lite (adaptive degrade, P1-5)** — `html.lite` is set (a) pre-paint when
    `hardwareConcurrency ≤ 4 || deviceMemory ≤ 4 || connection.saveData`, or (b) by
    `PageMotion` on coarse pointers after 3 long tasks (>50 ms) within the first 5 s.
    Lite hides the hero blobs/grid/grain and freezes the band auras and marquees;
    stamps and entrance transitions are kept.

---

## 5. Section header system (`SectionHeader.tsx`)

Shared by all sections: a 1px rule that **draws left→right** on arrival, a heading, and
a right-aligned fact column.

* Variants: `xl` (700, `--t-xl`, line-height .95), `serif` (Fraunces 600,
  clamp 32–46px), `md` (`--t-l`, max 16ch), `sm` (clamp 26–32px).
* Optional `pre` kicker line above (body font, .36em).
* Heading words **rise from a clip** (`.m > .w`), 60ms stagger, capped at the first 4
  words — only when `motion-ok` and not yet `data-arrived`.
* Right column: default `meta` = `[bold fact, context line]` in mono uppercase; or an
  `aside` node (currently: corporate aggregates, projects pip, About's currently-ticker).
* **SecRef chip** — `#section-id` + link icon, straddling the top rule
  (`translateY(-50%)`, bg `--bg` to break the line). Click: copies
  `origin/#id` to clipboard, updates the hash, shows toast "Link to X copied"
  (+ `aria-live` sr-only twin).

Current labels: Experience · **Projects** · **Corporate Projects** · **Data Projects** ·
About · Contact (nav + headers + toasts all share these strings from `NAV_SECTIONS`).

---

## 6. Hero (`#hero`)

Grid: left letterhead (`.hd-left`), right exhibit (`.hd-right`).
`.hd-in` pads `108px` top / `104px` bottom; below 760px viewport height (desktop
widths) it pins `align-items:start` so the letterhead keeps ≥44px of air under the
fixed header instead of crowding it.

### 6.1 Background (`.hbg`)
Three drifting glow shapes (52/44/30vw, accent/sage/fg tints) — `radial-gradient`
backgrounds, **no `filter: blur()`** (P1-6, §16.1). A 56px engineering grid
(radial-masked, slow 52s pan), and a pre-baked **noise tile**
`/images/noise-128.webp` (5.3 KB seamless, multiply; dark: screen + invert).
All paused off-screen. (The old flowing "roadmap" curves were removed — the
notes float on their own.)

### 6.2 Letterhead (`HeroLetterhead.tsx`, `hero-left.css`)
* **Name row**: `Suparna Deshmukh` (Fraunces 600, `clamp(40px,4.4vw,52px)`, "Suparna"
  set distinct) + a circular **seal** (52px — both stepped down from 56/60 so the
  rotated seal clears the nameplate): two concentric rings, circular text
  `SUPARNA DESHMUKH · PRODUCT · CLASS OF 27 ·` on a text path, "SD" at center.
* **Positioning line** (`.tb-line`, P2-1): `HERO_LINE` from `site.ts` —
  "I build AI products for messy, high-stakes workflows, and measure what
  changes." (Fraunces 500 17px; 15px ≤520; base padding `14px 26px 2px`,
  `11px 20px 2px` ≤520 — the line never sits on the card edge). Static on first
  paint.
* **Three ruled rows** (`.tb-row`, grid 84px | value | detail; dashed separators):
  | label | value | detail |
  |---|---|---|
  | Currently | **Associate Product Manager Intern at RISA Labs** | AI workflows, US healthcare |
  | Building | **AskCart** | guided AI search, personal build |
  | Placements | **Placement Coordinator at BITS Goa** | Selected 1 of 8 of 1,000+ students (`pc-select` / `pc-pool`) |
  No "live" highlight styling on any row (removed on request).
* **Foot**: primary btn "See the builds ↓" (`#projects`) + ghost "Let's talk"
  (`#contact`); link line: LinkedIn ↗ · (X hidden until handle added) ·
  GitHub ↗. (The hero phone was removed in P0-4; the number is
  tap-to-reveal on Contact only.)

### 6.3 Exhibit (`HeroExhibit.tsx`, `hero-right.css`)
A 660×610 stage (`.ex-wrap`, aspect-locked) scaled by `--s = min(width/660, 1.15)`.
**No pointer parallax** (reviewer round): the exhibit objects hold their grid
positions while the cursor moves; hover lifts `translate:0 -3px`; each object
"settles" in (`exIn`, staggered under `motion-ok`).

Objects (all links):

| object | pos (x/y) | size | rot | content → target |
|---|---|---|---|---|
| ID badge | 0/20 | 172w | −5° | real portrait `suparna-portrait-f1628725.webp` (content-hashed filename — busts browser and optimizer caches when the photo is swapped) (1254×1254 full-res source, q90; `next/image` quality 90, sizes 300px; CSS cover-crops to 144/136), name, "Associate Product Manager", "RISA Labs · Bengaluru" → `#about` |
| AskCart phone | 400/16 | 248×474 | 2.5° | dark phone frame + island; **live loop** `AskCartPhone`: status bar, app header, typing caret in the search field, a guided-question card ("What's your budget?" chips — 11px mono, `white-space:nowrap`, wrap only at chip boundaries: "Under ₹3K" + "₹3K–5K" row 1, "₹5K–8K" row 2; label and app-header sub also nowrap) then a result list — "12 matches" / "0 dead ends" as a 11px flex space-between line — where the old "no results" becomes a guided re-run → `/projects/askcart` |
| RISA stat card | 206/36 | 168w | 3° | accent top bar, "RISA Labs / APM intern · now", **250 hrs/wk** big figure, "saved across 200 users · Status Tracking 0→1" subline, then a **2×3 op-metric grid** (`.ex-risa-grid`, 6 cells, one-line labels, each value a `MetricTip`): 400 docs/day · cron pipeline · 92% Vapi calls · 2x QC speed · 87% auto-RCA · 60% portal TAT · $10K/yr Doc Studio (ids `risa-docs`/`risa-vapi`/`risa-qc`/`risa-pulse`/`risa-tat`/`risa-studio`) → `#experience-risa` |
| Campus card | 2/393 | 216w | −2° | **real campus photo** `bits-goa-5cd7ed84.webp` (content-hashed filename) (800×306 original paste, re-encoded q90 — the photo lives only on this card, never on the notes; cover-cropped to 188/113 by CSS), "BITS Pilani, Goa", `EDUCATION.branch` ("Electronics and Communication Engineering"), "Finance minor · Class of 2027" → `#about` |

**Pinned notes** (`.ex-note`, taped `::before` tape tab, same hover/settle as
objects — deliberately *not* static):

| note | pos | rot | num | label |
|---|---|---|---|---|
| n1 | 246/232 | −2° | **Top 8** | of 9,000+ · Accenture Strategy '25 |
| n2 | 246/314 | 1.6° | **Placement Coordinator** | BITS Goa · 2026 batch |
| n3 | 396/500 | −1.2° | **$2.5M** | Series A · 180DC, Everyday Diamonds |

**L-shape (reviewer round).** n1 sits under the RISA card, n2 under n1, and n3
branches right and drops below the phone (y500, phone ends y490) — the column
plus the offset third card read as an L. Every pair keeps ≥10px of clear gap
(phone x400+, campus card x218−, stage 660×610).

**Bubble sway (reviewer round).** Under `html.motion-ok` each note also rides
`exSway` — a slow ±5° oscillation on the independent `rotate` property
(7s ease-in-out infinite alternate, negative delays −1.2s/−3.8s/−6.1s desync the
three so they never swing in unison). It composes with the base `--rot` rotation
and the `exIn` settle (which uses `translate`). Reduced motion,
Motion Off and no-JS: static, on the base `--rot` only.

**Callouts** (SVG, dimension-drawing style, `viewBox 0 0 660 610`; the g2 leader re-anchored to the campus card at y=393): `01 · THE PERSON`,
`02 · BITS PILANI, GOA`, `03 · RISA LABS`, `04 · ASKCart` — leader line + endpoint
dot to each object.

**Spacing rule (visual QA pass):** every card pair keeps ≥14px of clear gap in the
finished (static) frame — badge→campus, RISA→phone, RISA→n1, note→note — with the
badge's rotated corner allowed to sit over the campus card top (pinned-loose
aesthetic).

**Mobile desk (P1-1, ≤640).** The exhibit stops scaling (`transform:none`) and
becomes a flex column: badge + RISA card side by side (equal height), the phone
at native 248×474 centered, the three notes in `.ex-notes` — a horizontal
scroll-snap strip (`scroll-snap-type:x mandatory`, 158px cards, next card
peeks) — then the campus card full width. Callouts are off;
`display:contents` on `.ex-notes` keeps the desktop layout untouched.

`useVisibleLoop` on the hero pauses the phone loop + background off-screen.

---

## 7. Experience — "The route so far" (`Experience.tsx`, `route.css`)

Band background: **ledger paper** — horizontal rule every 28px + a double vertical rule
at 72% width. Header: `xl`, title "The route so far.", meta `5 stops · 5 sectors ·
2024 to now` / "Two product teams, then internships across energy, gaming VC and
wealth".

Layout `.rt`: `grid: [minmax(270,340)px | 1fr]`, gap clamp(24,3vw,48).

### 7.1 Route manifest (left, sticky `top:96px`)
Paper card (border, soft shadow; dark: 1px ring). Header: compass icon, "ROUTE
MANIFEST", "5 stops". Body: group divider rows — **Product** / **Industry** (small caps
+ trailing hairline) — then one row per company (`<a href="#experience-{id}">`, grid
`auto | 1fr | auto` × 2 rows, `align-items:center`):

* **S# / NOW** chip (mono, border; `NOW` for the current role),
* **name** (14px semibold) spanning both rows, with the **sector chip on its own
  line** inside the name cell (11px mono, dashed border, `width:100%` wrap — this is
  the fix that stopped the metric from overlapping the sector on RISA Labs /
  PrimeWealth),
* **metric** (mono 12.5px, tabular, right, row 1) over **caption + years**
  (dim mono 11px, right, row 2, `max-width:26ch`): "{metricCaption} · {years}" —
  the caption and the years merged into one right-aligned line directly under
  the metric (reviewer: the caption on its own full-width row 3 read as
  unconnected from the number), hidden ≤640.

Active row (station crossing the reading line) gets `.on` (accent tint). Hovering a row
shows the **flight card** (`.float`, z-8): summary / big metric / caption, follows the
pointer, clamped to the manifest width, mouse-only (`hover:hover`).

### 7.2 The road (right)
`.rt-stops`, `padding-left:74px`; dashed vertical spine at x=23px.
* **`.rt-trail`** — accent gradient line, `scaleY` from scroll progress
  (transform-origin top). Geometry is **cached** (measured once + on resize, height
  clamped ≤4000px) and the per-frame handler only writes transforms — this is the
  fix for the scroll glitch (1.1MP page bloat from ResizeObserver feedback).
* **`.rt-train`** — glowing dot riding the trail tip (2.4s pulse ring).

### 7.3 Stations
One per company, newest first (RISA = `NOW`). Entrance: staggered rise
(90ms apart); `.in` (reading line) reveals the rest.

* **Node** (48px circle on the spine, `z-index:4` so the trail never paints over the
  circles): `S1…S4` or `NOW`; inner dashed ring; the `NOW` node gets a pulsing outer
  ring (`rtNow` 2.2s).
* **Card** (paper, hover lifts 3px):
  * head: h3 (26px Fraunces) + right-aligned uppercase summary; dashed rule below.
  * body: 2-col `[1.25fr | 1fr]`. Left: dates (mono caps), role h4 (18px),
    **`.rt-big`** — the role's hero number (46px, accent, tabular) with an underline
    that draws on `.in`, label under, then a `how` paragraph. Right: **`.rt-out`** —
    2–4 result rows (104px bold number + label, ruled).
  * foot: `<details>` "All N results" (chevron rotates) → bullets
    (`strong` lead + rest).
Data (`site.ts EXPERIENCE`, source = the Nov 2026 resume): RISA Labs (Healthcare AI,
product; 250 hrs/wk hero) — a **standard card** since the punch pass (the featured
treatment was retired): 8 punchy result rows (400 docs/day, 92% Vapi, 2x QC, 92
SUS QC UI, 87% auto-RCA used by 8 PMs, 60% portal TAT, $10K/yr Doc Studio, 10%
time-per-order; the hero 250 lives only in the hero figure, never duplicated in the
rows) plus the always-present "All 8 results" dropdown, InvestMates (FinTech·Wealth,
product; 25% CTR; sessions 10%; 5 activation drop-off cohorts), Suzlon Group
(Renewable Energy; 66% reporting cut; 2.3M beneficiaries), Chimera VC (Venture
Capital; $4M pipeline — corrected from $5M), PrimeWealth (Wealth Management; 16%).

---

## 8. Projects — "What I've built." (`Projects.tsx`)

Band with its **own palette** that crossfades with the card in front
(`data-current="tm|fl|vx|cm"` set by `VisibleCard`; `@property` color transitions, .6s).
Background: 96px vertical hairlines fading out by 60% height; a 220px **scan line**
sweeps the top edge (6s loop, compositor-only transform); a 120%×70% radial glow in
the front card's accent drifts ±12%. Header `md`: "What I've built." + fact column
("4 personal case studies" / "Review mining, guided search, agentic
outreach") + 4-dot pip. The old "Corporate projects right below" pointer line is gone.

### 8.1 Case cards (`.case case-tm | case-fl | case-cm | case-vx`, stacked via `VisibleCard`)
Four full cards in display order: **AskCart** (`tm`, index 0), **Insight
Extractor** (`fl`, index 1 — the review-mining extractor that fed AskCart; it is
*not* the n8n Research Agent, which stays a separate case), **CampusMail AI**
(`cm`, index 2, jade `--pa-cm` — the placement-cycle outreach CRM; all four
cards share the same jade-family scheme, the band crossfades between the four
steps of the ramp) and **Research Agent** (`vx`, index 3, sage `--pa-vx` —
green is taken twice). `Case` takes
`variant: 'tm' | 'fl' | 'vx' | 'cm'`.
Each card:

* h3: project name (links to `/projects/{slug}`, view-transition named) + optional tag
  chip + small subtitle.
* **Stats** (CountUp; `hot` stat in accent):
  * AskCart — "From the MVP": **8%** null results (down from 27.3%, n=150) · **96.5%**
    RAG eval pass (n=113) · **78.7%** resolved within 2 follow-ups (hot).
  * Insight — "One run": **8** live platforms mined per run (hot,
    `ie-platforms`) · **82%** rerun stability on the same brief (`ie-stability`)
    · **98%** run success under the 3-call cap (`ie-success`).
  * CampusMail — "Placement cycle": **3,700** emails sent across all campaigns
    (hot, `pc-crm-emails`) · **4** campaigns in one placement cycle
    (`pc-crm-campaigns`) · **15** team members it runs for (`pc-crm-team`).
  * Research — "One run": **500+** pain points (hot) · **28** nodes · **70%**
    research-to-spec cut.
* Summary paragraph, stack line, then foot: **"Read the case study →"** (btn,
  ViewTransitionLink), live host (when set — CampusMail shows
  **aicampusmail.pythonanywhere.com ↗**), and `case-link` chips (per-project
  **Source on GitHub ↗**).
* `.media` — the animated evidence illustration (below). `.shade` gradient at the base.
* Research card carries a `SortingDots` signature (the dots that sort themselves);
  CampusMail carries a `MailDots` signature (16 mail chips settling into four
  campaign rows).
* `tm-field` on AskCart: two animated field lines.

### 8.2 AskCartReport (560×440 `FitStage`) — the benchmark animation
An ink-pressed **search quality report**. First frame = finished report; a declarative
`useTimeline` (P2-6, §16.3) replays it from the first failure while in view. Stamp and
verdict ink edges come from the shared baked masks in `stamp.css` — no live filters.

* Header: "AskCart / Search quality report · MVP evals" + "eval suite · n=113 / every
  mode caught".
* Three failure-mode rows (132px chip | tool/agent lines | verdict stamp):
  | mode | tool | agent | verdict |
  |---|---|---|---|
  | `vague_intent` | results: 0 | asks 1 follow-up question | CAUGHT |
  | `hinglish_query` | "sneekrs red" | embedding fallback · top-3 hit | CAUGHT |
  | `missing_context` | filters: none | guided narrowing → 12 SKUs | CAUGHT |
* Gauge row: "Eval pass rate **96.5** GREEN" — counter via registered
  `--tra/--trb` (96|5); a 420px track in three zones (red 0–40 · amber 40–75 via
  `--warn` · green 75–100), the surface cover wipes away and a 3px **mark slides to
  96.5%**.
* Round double-ring `<Stamp shape="round" tone="ok">` "**96.5 GREEN**" (mix-blend
  multiply, baked rough-ink mask) **slams in** (`stampSlam` .5s, `--settle`) + paper
  **shake** (.55s) while the cycle runs.
* Timing (timeline steps): rows at 300/1250/2200ms (inject → +520ms agent line →
  +1040ms verdict), gauge 3200, stamp 4000, **loop 7000ms**, `initialHoldMs: 0`
  (the punch pass made it start on scroll-in with no hover; the QA-12 round
  compressed the first run further so the report lands in ~4s; the loop keeps
  running while in view and pauses off-screen).
* Interaction: hover tilts the paper 3D (perspective 900, ±3°); hovering a row
  **replays just that row**.

### 8.3 ResearchBoard (`FitStage`)
A **Filtr-style board**: dotted paper, six sticky notes from real threads (source
icons: call/phone, slack/grid, jira/check-square; tags Reddit / HN / Reddit #182;
texts: "battery dies after a year", "still no fast charging", "replaced the pack
twice", "subscription charged twice", "auto-renew trap, again", "size chart is wrong").

Cycle (timeline steps): **thread** (scattered, rotated positions) → **sorted** at
2100ms (notes slide into three theme piles; right side ranks themes with bars, count-up
"**7 mentions**", **FIX FIRST** stamp at +1100ms) → **loop 6800ms**, first hold 0ms
(`FIRST_HOLD_MS = 0`, punch pass — loops on scroll-in, pauses off-screen); count-up
600ms. The card rides the sage `--pa-vx` band palette (§2.2). Hover overrides the
display to the scattered state while the loop keeps its schedule in the background;
leaving restores the current cycle phase.

### 8.4 InsightFlow (`InsightFlow.tsx`, `FitStage` 560×440) — QA-12
The extractor's real mechanism, in the family of the AskCart report and the
ResearchBoard (paper, ink, DM Mono labels, the card's `--pa` tint): raw review
text → agentic extractor → 6-stage SQL pipeline → four root causes.

* Header: "Insight Extractor / Agentic review mining · 5 sources" + "94.6K
  reviews in / 4 causes out" (values from the registry).
* Left column: four **raw review lines** (12.5px mono; the slang/typo spans —
  "sneekrs", "foldable", "brownish" — get an inset underline in the accent). The
  source line reads "amazon · play store · trustpilot · app store · reddit"
  (the real AskCart corpus sources) and carries the dashed
  **Illustrative** tag (`.if-ill`) — the review text is sample, not real data.
* Middle: the hexagon **AI glyph** (58px, `--paText`), the "agentic extractor"
  label, and the **6-stage pipeline** — six 48×6 segments that fill in a 90ms
  stagger above the "6-stage SQL" label.
* Right: four **cause cards** (`.if-cause`, 01–04): vague intent · missing
  context · slang and typo drift · catalog gaps, each with a one-line sub.
* **Stamp**: round `tone="ok"` "**94.6K / REVIEWS**" slams at 4400ms
  (`stampSlam` + paper shake); the paper reserves a 104px bottom band
  (`padding-bottom`) so the stamp sits fully inside the card at every width.
* Timeline: lines 100/500/900/1300ms, agent 1700, pipeline 2100, causes
  2600/3000/3400/3800, stamp 4400; **loop 9000ms**, `initialHoldMs: 0`
  (starts within 300ms of entering view via `LazyMount`, loops in view, pauses
  off-screen). First run ≤6s.
* Interaction: pointer tilt like the report; hovering a line or cause card
  replays just that element. `role="img"` with a finished-state label.
* Mobile ≤639: a real stacked composition (not a scaled desktop) — raw block,
  then the agent row (hex + label + horizontal 6-segment pipeline), then the
  cause cards; the stamp keeps its bottom-right slot.
* Fonts: 11.5–13px at stage size; at the ~0.9 stage scale in the 1440 card the
  effective size stays ≥11px (verified by `qa-fonts`).

### 8.5 CampusMailBoard (`CampusMailBoard.tsx`, `FitStage` 560×340) — QA-16
One campaign email from draft to reply, in the family of the ResearchBoard
(dotted paper, DM Mono labels, the card's jade `--pa` tint; the card also gets
a diagonal ledger-hatch `::before` and a 4th `pj-pip` dot).

* Left: the **email paper** — "2026 Placements — {recruiter_name}" subject with
  the merge field as a dashed chip that fills solid on the *person* step; body
  line with a second merge field (`{company_name}`); "AI draft · 15-person team"
  tag riding the paper's bottom edge.
* Right: four **recipient rows** (TCS / Wipro / Zeta / Infosys, HR · TA ·
  Recruiter) that slide in staggered; each carries a status pill that flips
  queued → sent (staggered, accent) → delivered, and the two `reply` rows flip
  to a filled **replied** pill (and their dot goes `--accText`).
* Bottom: **count-up counter** to `pc-crm-emails` (3,700) with the label
  "emails sent, all campaigns"; round `tone="ok"` Stamp "**3,700 SENT** /
  4 campaigns" slams in last.
* Timeline: draft 0, person 1100, sent 2200 (count-up 900ms), replies 3600,
  stamp 4300; **loop 7200ms**, `initialHoldMs: 0` (loops on scroll-in, pauses
  off-screen via `VisibleCard .paused`). Hover shows the pre-personalisation
  frame while the loop keeps its schedule.
* `role="img"` with a finished-state label; sent/replied wording is real
  product behaviour, not invented copy.

---

## 9. Corporate Projects (`CorporateFiles.tsx`, `corporate.css`)

`band-sand`. Header `xl`: "Corporate projects." with the **lede sentence**
(`.cf-lede`, `CORPORATE_LEDE` in `site.ts`): "Consulting engagements with real
companies, measured in real business impact." The aggregate chip row, the
attribution legend (`.cf-legend`) and the folder-tab skim row (`.cf-tabs`) are
all gone — no chips, no "led/built" markers anywhere in the section (QA-12:
the reviewer read them as claims about who did what).

Each file is an `<article className="cf-file">` in `ol.cf-files`, in
**engagement order (Everyday '24 → Fedaykin '24 → KriSHE '25)** with `no` 1–3,
two-column grid `[minmax(0,200px) | 1fr]` (18–20px padding, 14px gap between
files, `align-items:start` — the mini-doc top-aligns with the pills, no blank
band above it). Deep links: `#corporate-<id>` per file; the entrance IO runs
at `threshold: 0, rootMargin: '0px 0px 35% 0px'` so files start as soon as
they approach the fold. Entrance: each file rises 12px and fades in 350ms,
60ms stagger (`--fi`), once. All three files stay fully expanded in the DOM at
every width — no accordion — and with JS off.

### 9.1 Main-side anatomy (QA-12) — identical across all three files
One number per file (P1). The proof figure appears at most twice in the
block (big number + the mini-doc stamp). No summary line, no `Details`
dropdown, no chips:
1. **Eyebrow** (`.cf-eyebrow`): engagement chip (`.cf-via` — "180 Degrees
   Consulting · team lead" or "Independent engagement" via `.cf-via.ind`)
   **and** the **duration pill** (`.cf-dur`, e.g. "Aug to Sept 2024") on the
   same line — same 11px mono pill style, neutral border. The dates were
   removed from the title's meta line so they appear exactly once.
2. **Title** h3 (26px) + `.cf-meta` mono line (`role · where` only).
3. **Big proof** (`.cf-big`): `MetricTip` + `CountUp` with `delayMs: 900`
   (40px Fraunces accent, 34px ≤640) **on one baseline line with its label**
   (11.5px mono uppercase) — $2.5M "Series A, All In Capital" / 30% "Unit
   economics (pricing audit)" / ₹12.5L "Grants pursued with the client
   team". No "BUILT ·" prefix, no attribution word.
4. **Points** (`.cf-points`): the `points` list **always visible** (no
   disclosure), 15px, each `<Rich>`-rendered so the data strings can carry
   `**bold**` (≤3 bold phrases per point; bolds the metrics and keywords,
   facts unchanged).
5. **Foot**: optional per-file **link chips** (`.cf-link`: doc icon + label +
   ↗, `rel="noopener noreferrer"`, `target=_blank`) — Everyday "Series A
   deck", Fedaykin "Final report", KriSHE "Case deck"; each renders **only
   when a real URL exists** (all three `href:""` today, so nothing renders
   and no space is reserved) + "Ask me about it →"
   (`contact:prefill`, file-specific question, §12.3).

### 9.2 The mini-doc (left) — play-once, finished frame (C-2)
Self-contained paper (`.cfdoc-paper`, ≤200px wide, ≤170px tall, top-aligned
with the pills) with the 28px emblem, doc type (13px Fraunces) and three
plain **deliverable lines** (11.5px, one line each, ellipsis as a last
resort — the labels were shortened in data so nothing wraps; the rows are the
only place the deliverables are stated now that the summary line is gone),
plus a hanging `<Stamp shape="rect">` (double border + offset outline,
rotate −6°, slams with the shared `stampSlam` + paper shake).

* **Deliverable lines, not verdicts.** The "label → VERB" pattern was removed
  (reviewer: don't print a thing and then a verdict at it) — each row simply
  states what was produced, e.g. Everyday: "Profitability, pricing and
  projections model" / "4-year expansion roadmap, 5 stores" / "Series A deck
  ($2.5M raise)". The paper's attribution lives on the proof and the chips,
  not on each row.
* **No gauges for money.** The old 100×54 arcs are gone: a gauge may exist
  only for a true ratio with a stated denominator. The proof number (CountUp,
  25px accent) stands alone, with an `<Attribution>` below it
  (`.cfdoc-attr`).
* **Stamps** say what she can defend (C-4): the sub-line is `c.stamp` (the
  approved outcome phrase in data) — `$2.5M / SERIES A AIDED`,
  `30% / PRICING AUDIT DONE`, `₹12.5L / GRANTS PURSUED`. Fedaykin's −30%
  basis (modeled vs measured, against which baseline) is pending; until
  confirmed the chip keeps the number with an honest qualifier.
* **Motion (QA-12 fast start).** The doc loops (the one continuous motion
  allowed in §9): `useTimeline` with `{ loop: true }`, 8800ms cycle,
  **first run ≤2.2s** — rows inject at **0/300/600ms**, the stamp slams at
  **1200ms** (shake 380ms) — and the right-column proof `CountUp` starts at
  900ms (`delayMs`), so the whole file is finished before the reader reaches
  it; the IO `rootMargin: '0px 0px 35% 0px'` fires the entrance well before
  the file is centered, and files already in view on load start
  immediately. After the fast first run the same loop keeps cycling while in
  view and pauses off-screen. Hover, focus, tap or the **Replay** button
  (`.cfdoc-replay`, top-right, revealed on hover/focus, 44px hit area)
  restarts the cycle (deviation: the brief's "pause on hover" is implemented
  as replay, matching the project boards). Reduced motion / Motion Off:
  finished frame only.

### 9.3 Emblems
30px header marks only (diamond / AV lane / sprout); they animate once on
first view and on hover/focus, static otherwise. The unused full-size emblem
CSS and keyframes were deleted (C-5).

### 9.4 Data and claims
* `CORPORATE` uses the typed schema from §20 (`engagement`, `dur`
  (month-range pill), `rows` with `attribution`, `proof`
  `{value,label}`, `proofMetric?`, `doc`, `links?`
  `{label,href}[]`, `stamp`, `points`, `ask`). The `chips`, `deck`, `line`,
  `proofAttribution` and `when` fields were deleted in QA-12 (the duration
  pill replaced the `when` date in the meta line; the links array replaced
  the single deck chip).
* `assertSections()` (dev, module load): each file has exactly 3 deliverable
  rows; visible link hrefs may not be `#`/empty; rate proofs must reproduce
  `shown` within 0.05. (The old outcome-word-verdict rule was retired with
  the verdict pattern — see §9.2.)
* The header sub-line states which engagement is independent (Fedaykin) and
  which go through 180 Degrees Consulting (Everyday, KriSHE).

| file (display order) | engagement | dur pill | stamp | proof line |
|---|---|---|---|---|
| Everyday Diamonds (no 1, Bengaluru) | 180 DC · team lead | Aug to Sept 2024 | $2.5M / SERIES A AIDED | $2.5M Series A, All In Capital |
| Fedaykin AV (no 2, Remote) | Independent | Jul to Aug 2024 | 30% / PRICING AUDIT DONE | 30% Unit economics (pricing audit) |
| KriSHE Carbon (no 3, Gurugram) | 180 DC · team lead | Jul to Aug 2025 | ₹12.5L / GRANTS PURSUED | ₹12.5L Grants pursued with the client team |

**Mobile ≤640.** One column: doc (max 200px, centered) first, then title,
big proof (34px), points, foot; deliverable lines and stamp text ≥ 11px;
files stay fully expanded (no accordion).

---

## 10. Data Projects (`DataLedger.tsx`)

Data lives in `site.ts` as `DATA_LEDGERS` — the typed schema from §20:
`provenance?`, `finding?`, `points`, `result`/`resultMetric`/`resLabel`,
`kind` (`outcome | modeled | measured | scale`), `figure { type, status }`,
`tech`, `links?`, `detail?`; headline figures read from the `METRICS`
registry by id (`resultMetric`). Order is by `rank`
(PM relevance, D-6): Mutual Fund → Growth Attribution → Content Virality →
Loan Risk.

Header `sm`: "Four ledgers, one method." + **method strip** (`.dl-msteps`,
`METHOD_STEPS` = Question · Data · Analysis · Result): four labelled steps
shared by every card. Hovering (or keyboard-focusing) a step dims the
non-matching blocks in every card (`.dl-grid[data-hl]`, focus parity) — the
"one method" claim made visible (D-3). `.dl-grid` = 2×2 (18px gap; 1 column
mobile).

Each **ledger card** (`.dl-card`): ruled paper (rule every 32px), **red
margin line** at 26px, file number top-right, padding-left 44px (36px ≤640).
Anatomy (D-2), identical for all four:
1. **Head**: h3 (19.5px Fraunces) + `where` line + **ProvenanceChip**
   (`Public data` / `Synthetic data` / `Client data` / `Illustrative`, 11px
   mono, distinct outline).
2. **Finding line** (Fraunces 17–19px) — the "so what", leading with the
   insight; hidden until supplied (all four pending — D1).
3. **Figure** (`.dl-slot`) — a fixed **100px stage** (84px chart + 16px
   caption row) at full card width, identical across all four cards so the
   2×2 grid lines up (QA-12 raised it from 82px: the 6-row heatmap plus its
   WK 0/WK 8 axis row needed the headroom). No SVG text: shapes are HTML
   grid divs (heatmap cells, bars) or fixed-size SVGs (spike line
   `preserveAspectRatio="none"`, donut a **72px** square) and **all labels
   are HTML at 11–12px DM Mono**, absolutely positioned, so they never scale
   with the container (D-5 floor holds at 320–1440 by construction). The
   heatmap keeps a 58px right gutter so the **DORMANT** label sits clear of
   the cells, and the WK 0 / WK 8 axis sits on its own row under the cells.
   The four sequences (per-slot `useTimeline`, 8500ms loop,
   `initialHoldMs: 0` — starts on scroll-in, loops while in view, pauses
   off-screen; replay on hover, focus or tap):
   * **heatmap** — cells fade in column by column (65ms per column, +8ms per
     row); the dormant cells (C4 wk6, C5 wk7) get a rust ring that pops at
     800ms and pulses once at 1200ms; "Dormant" fades in at 900ms.
   * **bars** — five bars grow from the baseline (`scaleY`, 90ms stagger);
     value labels count up once; the top channel (accent) gets a ring pulse
     at 800ms.
   * **spike** — line draws via `stroke-dashoffset` (~900ms), area fades in
     at 700ms, the peak dot (9px, ringed) pops at 900ms, then the **82% AUC
     chip** slams in at the line's end at 1100ms (`--settle`). The DOM base
     state is the finished frame (full line + area + peak + chip).
   * **donut** — five segments draw one after another (120ms stagger),
     legend rows ("P1 34%" … "P5 12%") slide in 60ms apart at 800ms in a
     **two-column** 12px/6px-gap legend that balances the 72px ring, centre
     counts to 5.
   Interaction parity: heatmap rows, bar groups and donut legend rows are
   `tabindex="0"` with `aria-label`s carrying the values; `data-a`
   isolates on hover/focus (donut segments on pointer enter). Each slot is
   `role="img"` with an aria-label describing the finished state. All four
   are `status: 'illustrative'` and carry a quiet dashed 11px **Illustrative**
   tag in the slot's caption row (moved out of the card's top-right corner —
   bug H); their hard-coded arrays stay out of any claim until real exports
   arrive (D4).
4. **Points** (`.dl-points`): the two punchy lines, 15px (QA-12 brought the
   bullets down from 16 to match the rest of the type scale), each
   `Rich`-rendered.
5. **Footer** (`.dl-foot`, pinned to the card bottom by `margin-top:auto` so
   the 2×2 row of cards stays level) — two rows (QA-12 rebuild; the old
   single jammed line "50Kusers / -28%simulated" is gone):
   * row 1: the **tech line** (`.dl-tech`, mono 12px, dim, left).
   * row 2: **kind tag** (`.dl-reskind` — driven by `kind`: **Result**
     (`outcome`, e.g. 82% AUC), **Modeled** (`modeled`, e.g. the −28% CAC
     simulation), **Scale** (`scale` — dataset sizes are no longer labelled
     "Result")) left, the **figure** (Fraunces 36px accent, `CountUp`,
     right-aligned) right, and the one-line **qualifier** (`.dl-resq`, 12px)
     on its own line beneath the figure, right-aligned — it never wraps into
     the figure.
6. **`Method and limits`** `<Disclosure>`: method bullets, one real chart
   (≤15 KB SVG with text alternative), "what this would inform at a product
   company", limits — hidden while empty (D6).

| file (display order) | project (rank) | provenance chip | result (kind) | figure (status) |
|---|---|---|---|---|
| 01 | Mutual Fund Activation & Retention (rank 1) | Synthetic data (AMFI-style) | 50K users (Scale) | cohort heatmap (illustrative) |
| 02 | Growth Attribution & CAC Optimization (rank 2) | — (chip hidden, pending D2) | −28% CAC (Modeled) | channel bars (illustrative) |
| 03 | Content Virality Prediction & Segmentation (rank 3) | Public data (YouTube Trending) | 82% AUC (Result) | spike line + 82% AUC chip (illustrative) |
| 04 | Loan Risk Segmentation & Default Prediction (rank 4) | Public data (LendingClub) | ~42% of defaults identified across 5 risk segments (Modeled) | risk donut (illustrative) |

The card numbers now follow the visual order (QA-12 renumbered 01–04;
`DATA_LEDGERS[].n` matches display position).

`assertSections()` (dev, see §20): `kind` is mandatory; an unconfirmed
provenance must use an `illustrative` figure; visible links may not be `#`.

**Mobile ≤899 (D-7).** One column (`.dl-grid` collapses from 2×2); figure
full width; disclosure full width; all text ≥ 11px at 320.

---

## 11. About — "The person behind the work." (`About.tsx`, `about.css`)

Background: slow **aurora** — two 46vw radial-gradient blobs (accent + sage)
drifting 16/19s. Header `serif`, meta ["Associate Product Manager intern at
RISA Labs", "Bengaluru"], aside = **CurrentlyTicker**: rotating fact line
(APM intern · AI workflows for US healthcare · Placement Coordinator at BITS
Goa · Consultathon: ₹17L sponsorships, 3,200 registrations · Building
AskCart).

### 11.1 The spread (`.ab-spread`)
A shadowed sheet: **25/75** — left `minmax(0,1fr)`, right `minmax(0,3fr)`
(`--pageX:32px` inner padding; page-edge gradients; folio labels "Suparna
Deshmukh" / "Bengaluru" bottom corners). ≤1024: one column; **mobile/tablet
reading order is quote → bio → Education → positions → honors** (E-4: the
credential surfaces early in recruiter scan order).

**Left page**
* **Pull quote** (Fraunces 30–38px, accent opening quote): "The best product
  decisions come from people, not dashboards."
* **Bio** (2 paragraphs, 60px drop cap on "I"): ECE + Finance minor at BITS
  Goa; drifted into product because the questions were never only about the
  tech; now APM at RISA Labs; outside work leads campus placements and a
  45-consultant practice.
* **Education card** (`.ab-edu`, `id="education"`) — a credential, not a
  diploma (E-1): 56px building crest (custom drawing, never the institute's
  official logo), "Education" label, **BITS Pilani, Goa Campus**, "B.E.
  (Hons.) Electronics and Communication Engineering" (one `EDUCATION`
  constant, shared with the hero campus card and the JSON-LD — E-5; "and",
  never "&"), "Minor in Finance" on its own line (em dash removed), a
  programme dates line (`2023 – 2027`, shown only when confirmed — E1), and
  a round **CLASS OF 2027 seal** — `<Stamp shape="round" tone="ink">` that
  presses once on first view (`useTimeline`, `loop: false`; reduced motion /
  Motion Off: already pressed), and a grades line from `EDUCATION.grades`
  ("CGPA 7.35/10 · Finance GPA 8.8/10" — surfaced when the final resume
  confirmed them, Nov 2026; the "no grades" decision is superseded).
* **Coursework and academic highlights** `<Disclosure>` (E-2): up to three
  groups of index-card tags (`Engineering core` / `Finance minor` /
  `Product-relevant`) + `Academic highlights` + a one-line bridge sentence —
  all hidden while empty (nothing supplied yet).
* **Off the clock** strip (`.ab-offclock`, hairline rule above; label
  "Off the clock / sports"): three sports in a wrapping flex row — **01
  Powerlifting, 02 Table tennis, 03 Swimming** — each row = a 24px icon tile
  (barbell / paddle + ball / swimmer, 13px stroke icons in `--accText`) +
  mono 10px index (`flex:none; min-width:14px` so the number can never touch
  the name) + 14.5px sport name. QA-16: the whole block was scoped to `#ab-l`
  while the left page is `.ab-page.ab-l` (class, not id) — dead CSS that left
  the numbers italic 16px with default bullets colliding into the names;
  re-scoped to `#about .ab-l`.
* **YearStrip — removed (QA-12).** The "four years at a glance" strip
  (`.ys`, `YearStrip.tsx`) was deleted: its year labels and pills jammed at
  narrow widths (overlapping pills, crammed headers) and the timeline
  context it added was weaker than the cost. The education section is now
  just the diploma card, which is **compressed to its content** (44px crest,
  15px/13px type, one-line minor/class row and dates row, 12px padding) —
  the section is as short as the content it carries. The dead `.ys*` rules
  (including its 44px-target and print entries) were removed with it.

**Right page** — "Positions of responsibility / 3 roles · BITS Goa"

`.ab-panels` (grid, `gap:14px`, **`align-items:start`**; two columns only at
≥1100px where each panel keeps ≥360px, otherwise one column): the two
`.ab-panel` `<article>`s plus the CEL strip, one panel anatomy (R-1, punch
pass — collapsed height ≤380px at 1440, equal tops):
1. **Eyebrow, one line** (`.ab-eyebrow`): `0N · ORG` (mono 11.5px, uppercase,
   ellipsised with the full name in `title`), `NOW` chip (`.ab-now`) on the
   right when current. Dates are *not* in the eyebrow.
2. **Role + dates** (header row): role 24px Fraunces, dates mono 12px
   right-aligned (wrap under on mobile).
3. **Hero row** (`.ab-herorow`): one big number (`.ab-hero`, 48px desktop /
   40px ≤640, Fraunces 600 tabular, `CountUp`) + 11.5px mono label, and the
   visual to the right on desktop (≤64px tall), under on mobile:
   * **Placement** — `pc-rate` split: small dim "58% →" + big accent 85 that
     counts 58→85 (~1.1s); label "batch placement, May to October 2026".
     Visual = **`PlacementTrack`**: a 10px track, a segment from 58% to 85%
     fills left to right (`scaleX`, 800ms), and one round "240 PLACED" stamp
     (11px, rotate −6°, mix-blend multiply) slams at the track end (scale
     1.4→1, 450ms `--settle`) with a single 180ms card nudge. TeamDots and
     the six OFFER stamps are gone (S4).
   * **Director** — `dc-sponsor` ₹17L "Consultathon sponsorships" + a
     secondary 24px figure `dc-reg` "registrations" (both count up). Visual
     = **`TileField`**: one row of 16 tiles (14px tall, 40ms fill stagger),
     caption "16 projects · 45 consultants" (11px mono).
4. **One line** (`.ab-line`, `Rich` **bold**, ≤90 chars).
5. **Chips** (`.ab-chips`): max 2 (Placement: "1 of 8 selected" + "Project
   SYNERGY approved · 3 campuses"; Director: "Best Consultant" + the real
   "Consultathon on Unstop ↗" link).
6. **`More detail` `<Disclosure>`** (`.ab-details`) — **closed by default**
   (expanded with JS off; state in sessionStorage): Placement holds the
   mailing-CRM line (agentic AI mailing CRM, outreach analytics, a 15-person team
   automated 3,700 emails and replies across 4 campaigns — `pc-crm-emails`/
   `pc-crm-campaigns`), the SYNERGY sentence (plain, no dash) and "Selected 1 of 8
   out of 1,000+ students"; Director holds the static sponsor line and "50K+ course
   impressions · 85% retention (PM and consulting courses)".

* **CEL strip (`.ab-strip`, R-2)**: one row — eyebrow, title and dates on
  the left (20px Fraunces title, mono 12px dates with a 12px gap so "Creative
  DirectorMay 2025" can no longer run together), then the one context line
  (`.ab-strip-line`, 14px `Rich`: "Led **Coalescence’24** end to end with a
  20-member team across marketing and operations."), and the three stat
  cells on the right (`40+` founders, investors and partners · `400K+`
  impressions · `₹10L+` event revenue, 36px `CountUp` once, labels from
  data). TeamDots dropped.
* **Motion (punch X-6)**: nothing loops in POR. The track segment, stamp
  slam and tile fill play once on entering view (`.play` class) and rest on
  the finished frame; hovering, focusing or clicking a visual replays only
  that panel's visual. Reduced motion / Motion Off: finished frame only.
* **Sponsors (R-4)**: plain static line in the Director details —
  "Uplearn by Upstox, NextLeap, Unstop and The MBA Edge" (no marquee).

* **Cohort check (R-3 note)**: 85% with 240 placed implies a cohort of
  ≈ 282 (240/0.85 = 282.4). Once Suparna confirms the true cohort it gets
  stored as `num`/`den` in `METRICS` so the dev assertion verifies the rate.

**Honors** (`.ab-honors`) — rebuilt for credibility (R-6), card anatomy
re-structured in QA-12: three **equal-height** cards (the 3-column grid
stretches them) as flex columns: a top row (`.ab-hn-top`: 54px crest left,
text stack right), an optional **deck thumbnail slot** (`a.thumb`,
`next/image`, 440×248, lazy — renders only when supplied), then the **deck
chip pinned to the card bottom** (`.ab-hn-deck`, `margin-top:auto`,
**44px** tap target, "Case deck ↗" — renders nothing while `href` is empty,
never `#`). Each card carries: neutral monogram crest (double ring +
monogram; no recreation of any organisation's logo), **result line**
(Fraunces 19.5px, from `METRICS` — e.g. "Top 8 *of 9,000+*"), competition
name, **organiser and year** (stated on all three), one line on what it was,
`My team and role` when supplied. Hover *and* focus-within: lift + crest
tilt (−6°). IIM and NextLeap render only the fields they have today (rank +
organiser + year + note) — no fabricated detail (R6). The ≤640 reflow keeps
crest-left/text-right in the same top row and stretches the chip.

| card | result | organiser · year |
|---|---|---|
| Accenture Strategy Connect '25 | Top 8 of 9,000+ | Accenture · 2025 |
| IIMA Fintech Frontier '24 | (rank from `iima-rank`; fuller wording pending R6) | IIM Ahmedabad · 2024 |
| NextLeap PM Fellowship '26 | (from `nl-rank`; pending R6) | NextLeap · 2026 |

**Right-page responsive (R-7).** ≥1280: panels side by side only when each
is ≥ 360px wide, otherwise stacked; CEL full width below. 1024–1279: single
column. ≤1024: one page, panels full width, honors in a single column
(crest left, text right). ≤640: hero number 40px, track and tiles full
width, disclosure full width, all text ≥ 11px.

---

## 12. Contact — "Let's talk." (`Contact.tsx`, `contact.css`)

`band-night`: warm black desk, orange accent, drifting **threads** SVG (two warm
curves, 9s alternate drift; paused off-screen). Header label "Contact", title
"Let's talk.".

### 12.1 Left (direct lines)
* **Email (P0-4):** renders only when `NEXT_PUBLIC_CONTACT_EMAIL` is set
  (`CONTACT_EMAIL` in `site.ts`) — mailto link + **Copy email** button ("Copied"
  state, 1.6s, sr-only live region) + a `<noscript>` mailto fallback. Until the
  professional address arrives the block shows the neutral line "Email me via the
  form — I reply to everything." (hidden, not stubbed — the form still works and
  the API falls back to the institute address server-side only).
* **Phone (P0-4):** tap-to-reveal. Static HTML shows `Show number · Bengaluru, IN`
  (a plain mono button, `.phone-reveal`); clicking swaps in the `tel:` link
  `+91 89569 67964`. The raw digits never appear in the initial SSR HTML, and the
  phone number is gone from the hero (`HeroLetterhead` no longer imports `PHONE`).
* "It's --:-- in Bengaluru right now." (30s tick).
* **SocialCards**: LinkedIn + GitHub cards; the GitHub card renders a live
  **contribution graph** (`GitHubGraph`, data from `/api/github`).
* Handwritten **Signature** flourish.

### 12.2 Form (light sheet on the dark desk)
Fields: Name (grid 2-col with Email) + Message textarea, plus a **honeypot**
(`.hp`, visually hidden, `tabIndex=-1`, `autocomplete=off`; filling it returns a
silent success and nothing is sent or logged). Validation (inline, on submit;
first invalid field focused) lives in `app/lib/contact-form.ts` — the **API
re-validates with the same module** so client and server can never disagree:
name non-empty, email regex, message ≥10 chars.

Submit → `POST /api/contact` with `{ name, email, message, hp, started }`
(`started` = epoch ms when the form appeared). Server-side (P0-5,
`app/api/contact/route.ts`): 10 KB body cap → parse → honeypot → **per-IP token
bucket** (sha256-hashed IP, 5/hour, 429 + `Retry-After`) → validation → **≥2.5 s
fill time** → Resend via `RESEND_API_KEY` with an 8 s timeout. Response contract:
`200 {ok:true}` · `400 {ok:false, code:'invalid', fields?|error}` · `429 {ok:false,
code:'rate'}` + Retry-After · `502 {ok:false, code:'provider'}` · `500 {ok:false,
code:'unknown'}`. No stack traces in responses; logs carry metadata only, never
the message body. Without a key: production returns 502, dev appends to
`.contact-outbox.jsonl` (gitignored) so local form mail is inspectable.

UI states: idle → **Sending…** (disabled) → **sent** (✓ card: preview of first 5
words + "I'll get back to you here." / "I'll reply from …" + "Until then
LinkedIn ↗ / X ↗") or **failed** (message preserved, rate-specific line when
`code:'rate'`; actions: **Try again**, **Copy message** (clipboard, "Copied" for
1.6 s), and a **prefilled `mailto:` fallback** — rendered only when
`CONTACT_EMAIL` is set).

### 12.3 Prefill
* `contact:prefill` CustomEvent — every "Ask me about it" button (corporate) and
  `ASK_OWN_MESSAGE` dispatch one; the textarea is only prefilled when empty, then
  focused after 450ms (0ms reduced-motion).
* URL: `?re=<title>&q=<line>` from article **ReplyCard**s ("Re: Title\n> line\n\n"),
  quote capped at 280 chars.

### 12.4 Footer
P99Hint (`p 9 9` keys easter egg — `P99Panel` load-timing readout) + "© 2026 Suparna
Deshmukh".

---

## 13. Case-study article pages (`/projects/[slug]`)

Static per slug (`generateStaticParams`). `Article` component: kind chip "Case
study", back link ("Projects" → `/#projects`), title (name) + subtitle, read minutes,
meta (tags · live link), cover image, markdown body with **annotations** (pull quote
with marked phrase, 3 labelled notes, highlights) — dev-only `assertExcerpts` fails
the build if an excerpt isn't a verbatim substring of the body. Ends with a **reply
card** (role-specific question → prefill `/#contact?re=…&q=…`) and a **pile** of the
other case study + lead. Both current cases: AskCart (94.6K reviews mined → 4 root
causes → guided follow-up → semantic fallback → evals 96.5%) and Research Agent
(28-node n8n workflow, 500+ pain points/run, 70% research-to-spec cut).

---

## 14. End of page (`EndPull.tsx`, `endpull.css`)

Scrolling past the footer starts a **page-corner curl** (spring-driven, semi-implicit
Euler: snap k=520/c=34, return k=260/c=28; curl size from scroll overshoot
`SCROLL_CURL .62`, extra wheel peels the rest `EXTRA_PULL 240`, resistance .55;
idle 240ms in the zone → page springs back; 1200ms progress flash). Pure visual
portal, `z` above everything.

---

## 15. Responsive behavior (summary)

| bp | what changes |
|---|---|
| 1280 | About panels side by side only when each is ≥ 360px wide (R-7) |
| 1024 | About spread → one page; bio 2 columns; header drops the location pill |
| 900 | corporate: tab row wraps, files → stacked accordion (first open); route manifest becomes static; hero grid → one column |
| 760 | scroll-padding 56px (56px phone header); FloatNav phone behaviors |
| 640 | **Mobile composition (P1-1)** — see below; header compacts: Resume text hidden (icon kept), "Let's talk" and the theme toggle stay |
| 500 (height) | FloatNav hidden on landscape phones |
| 390 | header wordmark → "SD" monogram |
| 320 | verified: no horizontal scroll anywhere; all visible text ≥ 11px effective (`qa:fonts`) |

**Mobile composition (P1-1, ≤640)**
* **Hero desk** (`hero-right.css`): the exhibit stops using `--s` scaling and
  becomes a purpose-built vertical desk — ID badge and RISA stat card side by
  side (equal height), the AskCart phone at native 248×474 centered (no
  scaled-down text; phone-mock labels raised to the 11px floor), the pinned
  notes as a **horizontal scroll-snap strip** with a peek of the next card
  (`.ex-notes`, `scroll-snap-type:x mandatory`), the campus card last;
  callouts (`.ex-calls`) are off; the one-time settle-in
  still plays.
* **FitStage un-scale** (`globals.css`): the fixed-size case figures reflow
  instead of shrinking. `.fit`/`.stage` become fluid; the AskCart report
  stacks its rows (chip full width, verdict right) and reserves a 128px band
  under the gauge for the 116px proof stamp; the research board becomes a
  2-column notes grid with the ranked themes stacked below (bars forced to
  their final widths, thread overlay hidden, caption static). Same timeline
  engine, same loop timings, same finished first frame.
* **Corporate** (C-7): one column; the doc (max 300px, centered) comes
  first, then title, big proof (40px), line, chip, details, actions; files
  stay fully expanded (no accordion).
* **Data** (D-7): one column, figure full width, links wrap, disclosure full
  width.

* **Manifest cap (P1-2):** at ≥901px the sticky `.rt-man` gets
  `max-height:calc(100dvh - 120px); overflow:auto` so it never exceeds a
  short laptop viewport (700px-tall screens). A sticky horizontal chip rail
  was the brief's option; the capped static manifest is the shipped, simpler
  deviation (documented).
* **44px hit areas (P1-3):** `.disc-btn`, `.dl-mstep`, `.cfdoc-replay`,
  `.ys-item`, `.ys-dot`, `.secref`, `.themebtn` get an invisible `::after`
  target (`inset:-14px`) — visuals unchanged; FloatNav links get an extended
  target. The route **flight card now also appears on keyboard focus** of a
  manifest row (focus parity; the card stays `aria-hidden` — the station
  carries the content).

`.wrap` max 1440; section padding `--s-sec`.

---

## 16. Accessibility & performance notes

* Skip link; semantic `section/h2/h3` landmarks; `aria-current` on the active
  manifest row; `role="img"` + descriptive `aria-label` on every animated figure
  (report, board, docs, tiles, stamps, phone loop).
* sr-only `aria-live` regions: email copied, message sent, "Link to X copied".
* `prefers-reduced-motion`: smooth scroll off, `motion-ok` never set, every loop
  disabled, all figures show final states, theme wipe skipped.
* No scroll listeners where avoidable (sentinel IO for header, cached geometry +
  transforms for the route trail, rAF-throttled pointer handlers).
* `.paused` class stops all off-screen CSS loops (bands, hero, contact threads).
* Fonts: all three faces are local woff2 via `next/font/local` — Fraunces
  (variable, `adjustFontFallback: Arial`), Satoshi 400/500/700, DM Mono 400/500
  (latin + wider subsets, `app/fonts/dmmono/`). All `display: swap`. No
  build-time network font fetches.
* **Browser support** (last 2 of Chrome/Edge/Firefox/Safari, iOS Safari 16.4+):
  * `--settle` falls back to `cubic-bezier(.34,1.56,.64,1)` where
    `linear()` timing is unparseable, via
    `@supports (transition-timing-function: linear(0, 1))`.
  * `100dvh` (resume page) is preceded by a `100vh` fallback.
  * `@property` registrations (`--pjbg/--pjacc/--tra/--trb`): base rules already
    carry the concrete values (e.g. `#projects` sets `--pjbg:var(--pj-tm)`), so
    without registration the states render correctly and only the *interpolation*
    (color fades, count-up) degrades to instant — a finished first frame either way.
  * `:has()` usage (section-header grid, contact form state, About layout) is
    supported by every browser in the matrix (Firefox 121+, Safari 15.4+);
    unparseable `:has()` rules are simply dropped, and each has a plain fallback
    layout.
  * `document.startViewTransition` is feature-detected in `Header` and
    `ViewTransitionLink`; fallback is instant apply / CSS-only transition.

### 16.1 Rendering diet (P1-6)

* **Grain:** no live `feTurbulence` anywhere in the background layer. One seamless
  128 px WebP noise tile (`public/images/noise-128.webp`, ~5.3 KB) is tiled at
  `background-size:128px` on `#writing::before`, `.hbg-grain` and `.tr-paper::after`
  (opacity .5/.5/.6 light; .08/.12/.12 dark with `filter:invert(1)`).
* **Blobs:** every `filter:blur()` element is a `radial-gradient(closest-side, …,
  transparent 70–72%)` background instead — hero glows g1–g3, the About aurora
  `::before/::after`. Animation is transform-only as before.
* **Containment:** `main>section.band{contain:layout style}` (deliberately not
  `paint` — band auras overflow the box). `content-visibility:auto` +
  `contain-intrinsic-size:auto 1200px` on `#about #corporate #data #contact` only.
  `#hero` (LCP) and `#experience` (trail needs live geometry) stay fully rendered;
  `#projects` left out because the stacked-card view transitions need live layout.
  Anchor jumps, hash scrolling and the route trail were verified after adding it.
* **LCP first-paint rule:** the H1 land (`tbLand`) and exhibit settle (`exIn`)
  keyframes carry **translate only, no opacity** — the name plate and desk objects
  are visible in the very first frame.

### 16.2 JS and loading strategy (P1-7)

* **LazyMount** (`app/components/LazyMount.tsx`): IntersectionObserver-gated mount
  using `useInViewOnce(ref, threshold, rootMargin)`. `app/components/lazy.tsx`
  exports module-level `next/dynamic` (`ssr:false`) wrappers: `LazyAskCartReport`
  and `LazyResearchBoard` (800 px margin — they are the case-card media),
  `LazyEndPull` (800 px), `LazyP99Panel` (2000 px). Static figures render their
  final frame via CSS before the component mounts (see §4).
* **Images:** `next/image` with explicit width/height everywhere — hero ID-badge
  portrait and campus card (both `quality={90}`; Next 16 defaults `images.qualities` to
  `[75]`, so `next.config.mjs` sets `images: { qualities: [75, 90] }` — without it the
  quality prop is silently snapped to 75; `sizes` hints keep the browser from pulling
  1920 px upscales for ~270–300 px cards) and campus card (`priority`; the badge is the LCP element, 1.25 s on a
  real-throttle mobile run, 390×844, Slow 4G + 4× CPU) and article covers.
  Lighthouse's *simulated* mobile LCP (3.9 s) is a 4× CPU model artifact — the
  real-throttle measurement is the number that meets the ≤ 2.0 s budget.
  `COVER_SIZE` in `Article.tsx` must match
  the real files: askcart 1200×690, research-agent 480×288, null-results
  1200×675.
* **Fonts:** the committed `Fraunces-Latin-Variable-Normal.woff2` (67,388 B) is the
  per-table-compressed source of truth — do **not** regenerate it through
  fontTools' whole-stream woff2 writer (measured 77,412 B) and do not axis-instance
  it (gvar deltas are retained when only the range is clipped; measured 77,444 B).
  The static 600 TTFs (normal + italic) exist only for the icon/OG routes.
* **Budgets:** see `docs/baseline.md`, "After P1-6 + P1-7" — real-throttle LCP
  1.66 s (target met); simulated LCP 3.3–3.9 s (documented deviation); eager JS
  210.3 KB gz vs 170 KB budget (framework floor of the mandated Next 16 / React 19
  upgrade; every app chunk ≤ 25 KB gz).
* `ANALYZE=1` in `next.config.mjs` toggles `@next/bundle-analyzer`; Turbopack
  ignores it (warning only) — use `next analyze` for a webpack report.
* **Dead code, flagged not removed:** `GitHubGraph.tsx` (SocialCards draws its own
  mini grid via `useContributions`; only the type import survives).

### 16.3 Stamp system & timeline engine (P2-6)

One shared stamp + one declarative timeline replaced the per-component timeout
machinery (`trSlam`/`cfSlam`/`fbSlam` deleted).

**`<Stamp />` (`app/components/Stamp.tsx`, `app/stamp.css`)**
* Props: `label`, `sub?`, `tone` (`ok|warn|bad|ink` → `--acc|--paText|--err|--fg`),
  `shape` (`round|rect|offer`), `size` (`sm|md|lg`), `rot` (deg), `slammed` (boolean),
  `decorative`, `className`, `style`.
* Shapes: `round` = 116px double-ring proof stamp (ring in CSS, 30px numeral);
  `rect` = double-ruled plate (2px border + 2px offset outline, 4px radius, `--surf`
  plate); `offer` = thin 1.5px single-rule chip.
* Ink edge: **baked** rough masks (static SVG data-URI with `feDisplacementMap`,
  rasterised once) — `round` circle, `rect`/`offer` rect. No live `feTurbulence` on
  DOM. `.ink-rect`/`.ink-round` utility classes let non-Stamp elements (the `.vd`
  report verdicts) share the same mask.
* One slam: `stampSlam` (scale 2.3→1, `--settle`, .5s) under `html.motion-ok` when
  `.slammed`; base state opacity .92 so the finished frame stands without motion.
  `.stamp.timeline` stamps are hidden until their step fires while a cycle runs
  (`html.motion-ok .stamp.timeline:not(.slammed){opacity:0}`) — in the static first
  frame, reduced motion and Motion Off they are always shown.
* `mix-blend-mode:multiply` in light, normal in dark.

**`useTimeline` (`app/lib/timeline.ts`)**
```ts
const tl = useTimeline(hostRef, steps /* {at, name}[] */, loopMs,
  { initialHoldMs })
tl.has('row1.vrd')  // boolean → drives class names
tl.inCycle          // true only while a replay cycle is running
```
* First frame is the finished state (all steps fired). Each visible cycle clears the
  baseline and re-fires steps at their absolute offsets; the next cycle is scheduled
  at `loopMs` (no chained timeouts — one `later()` batch per cycle).
* Handles: off-screen pause + tab-hidden pause (`.paused` on host, like
  `useVisibleLoop`), reduced motion and Motion Off (final frame, no timers), and a
  pre-cycle hold so the finished state breathes before the first replay.
* Call sites: `AskCartReport` (4000ms stamp, 7000ms loop, `initialHoldMs: 0`,
  QA-12 fast run), `CorporateDoc` ×3 (1200ms stamp, 8800ms loop — the one
  §9 loop; rows 0/300/600), `InsightFlow` (4400ms stamp, 9000ms loop,
  `initialHoldMs: 0` — see §8.4), `ResearchBoard` (thread/sorted/fbstamp,
  6800ms, `FIRST_HOLD_MS = 0`, hover overrides the display without stopping
  the schedule), `DataLedger` figure slots ×4 (8500ms loop,
  `initialHoldMs: 0` — see §10), `About` CLASS OF 2027 seal (700ms,
  `loop: false`).
* Paper shake is tied to the cycle, not the static frame: `.st.shake` is applied only
  while `inCycle && has('stamp')`, so the finished first frame never shakes.

### 16.4 Text-size floor and QA harness (P1-4)

Hard rule: **no visible text under 11px effective** — font-size × cumulative
transform scale × (for SVG text) viewBox ratio — at the hard viewports
1440, 1280, 390, 360, 320; informational text should be ≥ 12px.

`scripts/qa-fonts.mjs` (`npm run qa-fonts`) audits the rendered DOM over
CDP (fresh Chrome profile, motion forced off): it walks every text node
(including SVG `<text>`), computes the effective size, and skips
`aria-hidden` subtrees, `display:none` / `visibility:hidden`, `opacity:0`
and zero-size boxes. It first scrolls the page in 600px steps to mount the
IO-gated figures, then polls for them. `--hard` selects the fail widths;
`QA_W` filters the matrix (default: all of 1440→320).

Contract:
* Base sizes that would dip under the floor once scaled are raised in CSS
  (phone-mock labels 9.5→11px; `.rt-div` 11px; `.ab-team` 11px; `.fb-note`
  13.5px/74px so its 0.82 sort scale clears 11.07px; the data figures are
  `.dl-slot` HTML-label stages, so their labels are 11–12px by construction
  at every width).
* The 640–1024 band keeps the scaled stage per the P1-2 table; sub-11px
  text there is a **documented warn**, not a hard fail, until a tablet
  composition lands.
* Hero first-screen fit: `--heroS` on `.hd-in` scales the letterhead (CSS
  `zoom`) and the 726px desk (`--s`) together so the whole hero fits the
  fold. Where the fold cannot hold the 665px desk at native size
  (e.g. 1280×800, ~588px available), sub-11px text inside `#hero` that
  sits in a scaled subtree (desk `--s` or letterhead zoom < 1) is a
  **documented warn**, not a hard fail — `qa-fonts` flags those nodes
  `H:1` and counts them as warns. The letterhead's CSS `zoom` is part of
  the effective-size math (only transform matrices were counted before).
* `useTimeline` `steps` arrays must be **module-level constants**: an inline
  array gets a new identity every render, which re-triggers the IO effect
  into an infinite update loop (found while wiring the Education seal).

---

## 17. Metrics registry & hover proof

`app/lib/metrics.ts` is the single home for every number printed on the site:

* `METRICS` — `Record<id, Metric>`; each `Metric` has `shown` (exactly what the UI
  prints), optional `num`/`den` (when it is a rate), optional `n` (sample size),
  `unit`, `source` and `asOf`.
* `m(id)` — lookup; throws in dev on an unknown id.
* `assertMetrics()` — runs at module load in dev: for rate metrics carrying both
  `num` and `den` (unit `'%'`), `num/den` must equal `shown` within 0.05 pp or the
  dev build throws. Range values (e.g. `pc-rate` "58%→85%") carry no `num`/`den`.
  `ac-eval` was the only `needsReview` metric (96.7% with n=113); it is now
  **confirmed** — 96.5% = 109 of 113 per the Nov 2026 resume — and the
  assertion verifies it. No metric currently carries the flag; flagged ones
  would print a loud dev-console warning and stay as-is until confirmed.
  QA-14 (Nov 2026 resume sync) adds `risa-sus` (92 SUS, unified QC UI),
  `szl-beneficiaries` (2.3M), `ie-stability` (82%), `ie-noise` (95%),
  `ie-labels` (86%), `ie-success` (98%) and `pc-crm-emails` / `pc-crm-campaigns`
  (3,700 / 4).

Consumers read by id — no stat literal in components:
* `site.ts`: EXPERIENCE `metric`/`hero`/`results`, CORPORATE `stamp`/`proof`/`chips`,
  `CORPORATE_AGG`, `ACHIEVEMENTS` rank/of, `POSITIONS` stats/team, `DATA_LEDGERS`.
* `content.ts` `PROJECTS[*].stats` (ids); `Projects.tsx` resolves via `m()`.
* `AskCartReport` (`SCORE`, `n`, narrowed-SKU line), `ResearchBoard` (`TOP_MENTIONS`),
  `HeroExhibit` (RISA card, Top 8 and $2.5M notes), `HeroLetterhead` (placements row).

**`MetricTip`** (`components/MetricTip.tsx`, `.mtip` in globals.css): a hover and
focus bubble above a headline stat showing `n=… · as of …` (bold) and the source
(dim, mono 11px). Tabbable (`tabIndex 0`) so the proof is keyboard reachable; the
same text is carried in the wrapper `aria-label`, the bubble is `aria-hidden`.
`focusable={false}` where the stat sits inside a link or a `role="img"` figure
(hero RISA card, corporate mini-doc proof) — the proof then travels in the
container's `aria-label` instead. Applied to: hero exhibit (`risa-hours`,
`acc-rank`, `ed-raise`), Experience `.rt-big` (via `role.heroMetric`), project case
stats (via `stats[].id`), corporate proof (via `proofMetric`), data-ledger results
(via `resultMetric`), About `.ab-stats` (via `Stat.metric`).

---

### 17.1 `/resume` and the generated PDF (P0-1)

`app/resume/page.tsx` renders `RESUME` from `app/lib/resume.ts` as a clean A4
sheet: white, high contrast, 8.3pt/1.16 Satoshi, mono section labels, pine accent
on headings and bullet markers. The sheet fits exactly one A4 page — verified
with headless Chrome `--print-to-pdf`.

* ≤720px the sheet reflows (`width:auto; max-width:210mm`, tighter padding) so
  `/resume` has no horizontal scroll at 320; the A4 print layout is untouched.
  **Deviation:** the 11px text floor does not apply inside `.r-sheet` — it is a
  print-faithful A4 artifact (8.3pt body is standard on paper) and inflating it
  breaks the one-page fit (see `docs/qa-latest.md`).

* House style enforced by `assertResume()` (dev, at module load) and
  `scripts/check-resume.mjs`: each bullet reads problem, then action, then
  result; max 125 characters per printed line (a bullet may wrap once, i.e.
  <= 250 chars); key words bolded with `**…**`; "and" never "&"; no plus signs,
  equals signs or em dashes ("over 500", not "500+"). Contact lines are exempt
  from the symbol rules.
* `RESUME_URL` = `/Suparna-Deshmukh-Resume.pdf`, generated by
  `node scripts/build-resume-pdf.mjs` (headless Chrome `--print-to-pdf` against
  the running server; `CHROME_PATH` overrides the macOS default). Regenerate
  whenever `resume.ts` changes so the page and the PDF never disagree.
* Print rules (`resume.css` `@media print`): site chrome (`.hdr`, `.fnav`,
  `.p99`, skip link) hidden; `@page { size: A4; margin: 0 }`; the sheet's own
  8.5mm/11mm padding sets the printed margins.

## 18. Content sources & TODOs

All home copy/numbers live in `app/lib/site.ts` (resume is the source of truth for
numbers); case bodies in `app/lib/content.ts`. Known placeholders:

| item | where | status |
|---|---|---|
| Resume | `RESUME_URL` → `/Suparna-Deshmukh-Resume.pdf` | done — served from `public/`, generated from `/resume`; header + social card use a download icon |
| Professional email | `NEXT_PUBLIC_CONTACT_EMAIL` (env, `.env.example` documents it) | hidden — pending Suparna (Section 7 #4); site shows no email until set. `/resume` + the generated PDF intentionally keep the institute address (faithful resume artifact) |
| Phone display | `PHONE` / `PHONE_TEL` in `site.ts` | done — tap-to-reveal on Contact only; hero phone removed; raw digits absent from home static HTML (verified: 0 hits) |
| "My part" lines | `CORPORATE[*].myPart` | hidden — pending Suparna's one-liners (P0-3) |
| 96.7% eval numerator | `METRICS['ac-eval']` | **resolved** — 96.5% = 109/113, confirmed in the Nov 2026 resume; assertion verifies |
| LinkedIn URL | `SOCIALS.linkedin` | set — **confirm** |
| X handle | `SOCIALS.x` | empty (card hidden until set) |
| Vercel live + PRD links | `PROJECTS[*].links` | hidden until supplied (render guard `link()`); 4 pending |
| Deck links | `CORPORATE[*].deck` (Everyday: Series A deck, Fedaykin: Project report), `ACHIEVEMENTS[*].deck` (Accenture, IIM, NextLeap) | hidden until supplied (render guard `link()`). Plan: when PPTs arrive, extract slide 1 → `public/images/decks/*.webp` and render a clickable thumbnail that opens the deck URL |
| GitHub user | `GITHUB_USER = 'suparna-deshmukh'` | verify |

Dead-link guard (P0-1): `link(href)` in `site.ts` returns `undefined` for empty
or `#` URLs, so chips/cards with pending URLs render nothing (no dead ends).
`assertNoDeadLinks()` (dev, module load) crawls every href that *will* render
(resume, socials, Unstop, project links and live URLs, corporate and achievement
decks) and throws on a placeholder destination.

Dev loop: `python3 dev-daemon.py` (port 3210) → `npx tsc --noEmit` → headless CDP
screenshots (fresh Chrome profile per run — stale profile cache can serve old chunks)
→ PIL slices → review → `git add -A && git commit` (local commits only, **no remote**).
`npm run check` = `tsc --noEmit` + `eslint .` (flat config, `eslint.config.mjs` from
`eslint-config-next` 16) + `scripts/check-resume.mjs` (needs devDependency `jiti`
to load the TS resume data). `next lint` does not exist in Next 16.
Builds are isolated from dev: `npm run build` sets `NEXT_DIST_DIR=.next-build`
(next.config reads it), so the dev server's `.next` can never be corrupted.
Repo hygiene (P1-12): no UI-kit or animation dependencies — `motion`,
`lucide-react`, `clsx`, `class-variance-authority`, `tailwind-merge`,
`tw-animate-css`, Tailwind/Postcss were removed; the only runtime deps are
`next`, `react`, `react-dom`, `react-markdown` + `remark-gfm` (case-study
articles), `resend` (contact mail), and `jiti` (dev, resume lint).

## 19. Metadata, sharing & discoverability (P0-6)

All routing-level metadata lives in `app/layout.tsx` and per-route files;
no component-level metadata.

**Base metadata** (`app/layout.tsx`)
* `metadataBase`: `SITE_URL` from `site.ts` (`NEXT_PUBLIC_SITE_URL`, default
  `http://localhost:3210`).
* Title: default `Suparna Deshmukh · AI Product Manager`,
  template `%s · Suparna Deshmukh`. Route titles supply only the first half
  (e.g. not-found is `Page not found`, which renders as
  `Page not found · Suparna Deshmukh` — do not repeat the name in the route title).
* Description, Open Graph (`type: website`), Twitter card, `icons`,
  `appleWebApp`, `viewport` with `themeColor` per color scheme.

**OG images** (`next/og`, satori)
* `app/opengraph-image.tsx` — site card: paper letterhead, name plate, the
  three hero proof rows, pressed SD seal. 1200×630.
* `app/projects/[slug]/opengraph-image.tsx` — per-case card: tint wash by
  slug (CASE_STYLE), `CASE STUDY — NN` label, name, subtitle, tag row,
  hot-stat stamp box. `params` is a **Promise** in Next 15+/16 — the page, its
`generateMetadata` and this OG image all `await` it.
* Fonts: satori in this Next 16 build cannot parse woff2 or variable-font
  fvar tables, so **static TTF instances** live in `app/fonts/`
  (`fraunces/Fraunces-Latin-600.ttf`, `fraunces/Fraunces-Latin-600-Italic.ttf`,
  `fontshare/Satoshi-{400,500,700}.ttf`). Buffers are read once and cached in
  `app/lib/og-fonts.ts` (which also holds `OG_PALETTE`). The woff2 files next
  door are what the site itself loads; the TTFs exist only for OG rendering.
* `new ImageResponse` streams are lazy: rendering only starts when the body
  is consumed. Verify OG output by consuming the response, not by status.

**Icons / app**
* `app/icon.svg` — SD monogram, dark-adaptive via `prefers-color-scheme`
  inside the SVG.
* `app/apple-icon.tsx` — 180×180, Fraunces 600 (static TTF, `weight: 600 as const`).
* `app/manifest.ts` — served at `/manifest.webmanifest` (the `<link>` tag is
  the source of truth; the `/manifest` path 404s by design).

**SEO plumbing**
* `app/sitemap.ts` — `/`, `/resume`, both case studies (with `created_at`).
* `app/robots.ts` — allows all, points at the sitemap.
* JSON-LD: `Person` on home (`jobTitle`, `worksFor` RISA Labs,
  `alumniOf` BITS Pilani Goa, `sameAs` LinkedIn+GitHub, `email` only when
  `CONTACT_EMAIL` is set); `Article` on each case study. Both rendered in
  `page.tsx` via `dangerouslySetInnerHTML` over `JSON.stringify`.

**Error pages in site language**
* `app/not-found.tsx` — blank sheet + slammed `RETURN TO SENDER` ink stamp,
  clear path home + Contact link (`.nf-stamp` in `globals.css`).
* `app/error.tsx` (client) — `VOID` stamp + "Reset" button.

---

## 20. Sections-brief building blocks (`Proof`, `Attribution`, `Disclosure`, `ProvenanceChip`, `YearStrip`)

The sections upgrade brief (Corporate / Data / Education / Positions /
Honors) landed with six shared pieces; later site-wide versions replace
them without rewrites (same names, same props).

* **`<Proof>`** (`components/Proof.tsx`) — a wrapper over `MetricTip`: a big
  figure plus a qualifier (denominator, baseline, period, sample size)
  revealed on hover, focus and tap — keyboard reachable, `aria-describedby`;
  reads from `METRICS` by id when one exists.
* **`<Attribution>`** (`components/Attribution.tsx`) — a small mono glyph +
  word beside outcomes: `led`, `built`, `contributed`, `supported`; ≥ 11px;
  never color alone. (QA-12: the legend constant `ATTRIBUTION_LEGEND` and
  every Corporate usage were deleted — the reviewer read the markers as
  claims; no attribution markers render anywhere in §9 now.)
* **`<Disclosure>`** (`components/Disclosure.tsx`) — accessible expand /
  collapse: button with `aria-expanded` / `aria-controls`, region labelled;
  the body always stays in the DOM (collapsed with
  `grid-template-rows: 0fr → 1fr`, no layout JS; Motion Off kills the
  transition); **SSR renders expanded** so no-JS and crawlers see
  everything; state persists per instance in `sessionStorage`.
* **`<ProvenanceChip>`** (`components/ProvenanceChip.tsx`) — `Public data` /
  `Synthetic data` / `Client data` / `Illustrative`, 11px mono, distinct
  outline; renders nothing without a value.
* **`<YearStrip>`** — removed in QA-12 (component and `.ys*` rules deleted;
  §11 documents why).
* **`assertSections()`** (`site.ts`, dev, module load — runs alongside
  `assertNoDeadLinks()`): throws when a corporate file has ≠3 rows, a row
  lacks `attribution`, a rate proof does not reproduce `shown` within 0.05, a
  visible deck href is dead, a data ledger lacks `kind`, an unconfirmed
  provenance carries a `real`-status figure, a position lacks a headline
  metric, or an honor lacks its result or organiser. (The outcome-word-verdict
  rule was retired with the verdict pattern — §9.2.)

**Wording ladder** (sections brief, Appendix B). Owned end to end →
`led` / ran / owned; produced the artifact herself → `built` / drafted /
modeled / wrote; part of a team effort → `contributed to` / worked on;
assisted the owner → `supported` / helped prepare. Banned on the live page
unless she personally owns the outcome: "raised", "enabled", "secured".
Pattern for client/team outcomes: *[verb she can defend] + [artifact].
[client or team outcome, attributed.]*

**Motion policy for these sections (X-6, as built in the punch pass).**
The corporate mini-docs are the one continuous motion in §9–§11 (8800ms
loop, off-screen paused — kept per the owner's punch pass); the Education
seal and the POR tile shelf / placement track play **once** on entering
view (`useTimeline` with `loop: false`, or the `.play` class toggle) and
rest on the finished frame; replay on hover, focus, tap, or the Replay
button (44px). The data figure slots loop while in view (8500ms, off-screen
paused). Reduced motion / Motion Off: finished frame only, everywhere.

---

## 21. Site-wide batch (P1-1 / P1-2 / P1-3 / P1-10 / P2-1 / P2-5 / P3-6)

* **P2-1 · hero positioning line.** `HERO_LINE` in `site.ts` (option A from
  the brief): "I build AI products for messy, high-stakes workflows, and
  measure what changes." — rendered as `.tb-line` under the nameplate
  (Fraunces 17px; 15px ≤520). Every clause is provable from the page.
* **P1-1 · mobile compositions.** Hero desk and FitStage un-scale — §15.
  Hero phone-mock text raised to the 11px floor at native size; phone link
  gained an `aria-label` ("AskCart — guided AI search, personal build").
* **P1-2 · manifest cap.** §15.
* **P1-3 · touch targets + hover parity.** §15 (44px hit areas, flight-card
  focus parity).
* **P1-10 · a11y quicks.** The `p99` keyguard ignores form fields and
  modifier keys; About stats use a plain `.ab-stats` div (invalid `dl`
  children removed); a minimal `@media (forced-colors:active)` block keeps
  the paper legible when the OS flattens the palette (underlined links, 1px
  `CanvasText` borders on the main surfaces); `.acp-app small` contrast
  raised (Lighthouse `color-contrast`). Post-fix Lighthouse mobile:
  **accessibility 100, best practices 100, SEO 100**; the remaining
  documented gap is performance (simulated LCP — see §16.2) and a deep
  axe pass across all routes.
* **P2-5 · honest p99.** `P99Panel` reports **TTFB, FCP, LCP, CLS and
  transferred KB** — all real browser measurements (Navigation Timing,
  `paint`, `largest-contentful-paint`, `layout-shift` observers with
  `buffered: true`); nothing simulated. The keyguard and the panel render
  nothing until opened.
* **P3-6 · security headers.** `next.config.mjs` `headers()`:
  `Referrer-Policy: strict-origin-when-cross-origin`,
  `X-Content-Type-Options: nosniff`,
  `Permissions-Policy: camera=(), microphone=(), geolocation=()`,
  `Content-Security-Policy: frame-ancestors 'none'` (verified on the wire).
  A full CSP ships Report-Only first, once the inline pre-paint theme
  script carries a hash or nonce.

---

## 22. P3 polish (typography, micro-interactions, print & no-JS)

### 22.1 Typography (`app/typography.css`, P3-1)
* `text-wrap: balance` on h1–h4; `text-wrap: pretty` on paragraphs and list items;
  `orphans:3; widows:3` in `.prose`.
* `hanging-punctuation: first` on the About pull quote (`.ab-pq`) — progressive
  enhancement, no layout impact where unsupported.
* `font-variant-numeric: tabular-nums` where figures align in columns: `.ab-stats b`,
  `.ex-note-num`, `.fb-rw .n`, `.cfdoc-gz b`.
* Fraunces ships without italic — there is no italic usage to reconcile.

### 22.2 Micro-interaction catalogue (`app/micro-interactions.css`, P3-2)
Defined once, applied everywhere; every effect gated on `html.motion-ok`, so with
Motion Off or no JS the state changes instantly but nothing is lost:
* **press** — `.cf-tab` and `.themebtn` dip 1px on `:active` (`.btn` keeps its own press).
* **link underline draw** — `.tb-links a::after` accent bar draws left→right on hover
  and `:focus-visible`; the static underline always remains, so links stay
  distinguishable without hover.
* **chip ink-spread** — `.cf-tab` hover tint sweeps in from the left
  (`background-size: 0% → 100%`). The corporate.css hover rule deliberately sets only
  `transform`/`border-color` so the sweep survives the cascade.
* **copy feedback** — the SecRef toast is the single copy-feedback voice; below 900px
  it sits 108px above the bottom edge so it never collides with the phone FloatNav pill.
* **one focus ring** — `outline-offset: 3px` on exhibit objects and form fields, matching
  the global 2px `var(--focus)` ring.

### 22.3 Print (`app/print.css`, P3-4)
The whole site prints as clean one-column content:
* Chrome removed: header, FloatNav, skip link, p99 panel/hint, hero callouts, route
  trail/train, EndPull page curl, SecRef chips.
* Bands, cards and papers lose backgrounds, shadows and rotation (`.cfdoc`, `.rcard`,
  `.ex-ob`, `.ab-panel`, `.dl-card` un-rotate); the exhibit and FitStage figures un-scale.
* Disclosures print expanded (`.disc-body{display:block; grid-row:span 99}`); stamps
  print at full opacity with `mix-blend-mode:normal`.
* Verified: `printToPDF` of `/` → `docs/qa-shots/fq-print-home.pdf`; the resume route
  keeps its A4 `@page` rules (it is the print-first page).

### 22.4 No-JS fallbacks (P3-4)
* All content renders from SSR: disclosures expanded, every figure on its finished
  frame, no spinners.
* `<noscript><style>` in `layout.tsx`: at ≥640px the hero exhibit gets a static
  `scale(.74)` (the JS fit pass never runs) and JS-only controls are removed
  (`.themebtn`, the `p99` hint chip) so nothing dead renders.
* Contact degrades to a `mailto:` link (`noscript` in `Contact.tsx`).
* Verified through a script-stripping proxy at 1280/1024/390: no horizontal overflow,
  all disclosures expanded, corporate rows/stamps and hero all rendered
  (`docs/qa-shots/nojs-*.png`).
