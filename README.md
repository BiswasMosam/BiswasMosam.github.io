<div align="center">

# MOSAM BISWAS<sup>©</sup>

`PORTFOLIO — VOL. 06` · `AI / ML — FULL-STACK — PHOTOGRAPHY` · `NAVI MUMBAI, IN`

**How [mosambiswas.com](https://www.mosambiswas.com) is built — the typography, the palette,<br/>the hand-rolled code, the *bubbles* — and now the *embers*.**

[![Website](https://img.shields.io/website?down_color=red&down_message=offline&up_color=ff5227&up_message=online&url=https%3A%2F%2Fwww.mosambiswas.com&style=flat-square)](https://www.mosambiswas.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-edebe4?style=flat-square)](https://opensource.org/licenses/MIT)
[![Zero Dependencies](https://img.shields.io/badge/JS_dependencies-0kb-ff5227?style=flat-square)](#08--performance-pwa--care--fast-by-subtraction)

[🌐 Live](https://www.mosambiswas.com) · [📧 Contact](https://www.mosambiswas.com#contact) · [📸 SheiChobi](https://www.mosambiswas.com/sheichobi/sheichobi.html) · [📄 Tech doc (PDF)](Portfolio-Technical-Documentation.pdf)

</div>

---

## `(01) — OVERVIEW & STACK` — Zero *frameworks*

The whole site is hand-written static files — no build step, no bundler, no icon packs. Every interaction is written from scratch. **Vol. 06 adds four motion engines** — a full-page WebGL ember field in raw GLSL, an inertial motion system, and page-specific choreographies for the certificates ("dossier") and the gallery ("darkroom") — still zero libraries.

There is no external dependency: the four typefaces are self-hosted too. The shader, the cursor, the reveals and the preloader are all vanilla JavaScript inside IIFEs with `'use strict'`, gated behind capability checks (`pointer: fine`, `prefers-reduced-motion`, WebGL support) so the site degrades gracefully on touch devices, slow connections, and with JavaScript disabled.

| | |
|---|---|
| `FRONTEND` | Pure HTML5, CSS3 (~2,000 lines in style.css), Vanilla JS (~2,800 lines across ten files) + GLSL, no libraries |
| `HOSTING` | GitHub Pages + custom domain via CNAME (www.mosambiswas.com) |
| `PWA` | manifest.json + service worker: production-only in v6 (dev origins evict old workers + caches), SKIP_WAITING auto-update |
| `SEO` | JSON-LD (WebSite + Person, ProfilePage, breadcrumbs), Open Graph, Twitter cards, one sitemap.xml for the whole domain, project pages included, robots.txt, canonical URL, [llms.txt](https://www.mosambiswas.com/llms.txt) + [llms-full.txt](https://www.mosambiswas.com/llms-full.txt) for language models |
| `A11Y` | Semantic HTML, skip-link, sr-only h1, focus-visible rings, reduced-motion support, no-JS fallback |
| `LICENSE` | MIT — open as a template for other portfolios |

```
BiswasMosam.github.io/
├── index.html          # one page, five sections, ASCII-art easter egg
├── style.css           # the whole design system
├── main.js             # preloader gate · cursor · reveals · parallax · clock
├── motion.js           # v6 — inertial scroll · shear · cascades · marquee
├── shader.js           # v6 — WebGL ember field, hand-written GLSL
├── cert-motion.js      # v6 — dossier motion for the certificates
├── service-worker.js   # offline + silent updates (production only)
├── resume.html         # the résumé as a page — same system, print stylesheet, PDF downloads
├── certificates.html   # certificate gallery + modal
├── llms.txt            # llmstxt.org index for language models: who, what, every link
├── llms-full.txt       # the whole site as one Markdown file; edit it whenever the résumé or work list changes
└── sheichobi/          # photography portfolio ("that picture" in Bengali)
    └── darkroom.js     # v6 — prints develop · focus pull · aperture lightbox
```

<div align="center">

**12** projects listed · **01** IEEE publication · **100** Lighthouse SEO & best practices · **0kb** JS dependencies

</div>

---

## `(02) — TYPOGRAPHY` — Type is the *interface*

Four open typefaces, self-hosted, each with a strict role. Display type is fitted **edge-to-edge by JavaScript**: `fitLines()` measures each hero word at 100px, then scales the font-size by the ratio of line width to word width — re-run on font load and debounced resize, so "MOSAM" and "BISWAS" always touch both margins.

| Typeface | Role | Details |
|---|---|---|
| **Syne 700–800** | `DISPLAY — HEADINGS, HERO, MARQUEE` | Uppercase, tracking −0.02em, line-height 0.92–1.05. The loud voice. |
| ***Instrument Serif*** | `ACCENT — EM WORDS, SECRET LAYERS` | Italic only, often in vermilion. Marks everything human or hidden. |
| **Manrope 400–600** | `BODY — PARAGRAPHS, FACTS, LEDES` | 1rem / 1.6 line-height, dimmed to 58% ink for long text. |
| `Space Mono` | `LABELS — .MONO UTILITY CLASS` | 0.72rem, uppercase, +0.14em tracking. Indexes, clocks, whispers. |

**Editorial devices** — Section headers follow a fixed grammar: a numbered mono label `(01) — Selected Work` above a Syne title where one word slips into *serif italic*. Nav links carry superscript counts (Work <sup>12</sup>), the second hero line renders as **outline text** via `-webkit-text-stroke` with a solid-color `@supports` fallback, and hairlines — 1px at 14% ink — rule every section like a printed spread.

---

## `(03) — COLOR & DESIGN SYSTEM` — Warm black, *one accent*

The palette is deliberately narrow: a warm near-black, a warm off-white, and a single vermilion. Everything in between is the same ink at reduced alpha — so the page reads like one material lit at different intensities, never a rainbow of grays.

| Swatch | Value | Token |
|---|---|---|
| ![#0b0b0a](https://img.shields.io/badge/-%20-0b0b0a?style=flat-square) | `#0b0b0a` | `--bg` |
| ![#131311](https://img.shields.io/badge/-%20-131311?style=flat-square) | `#131311` | `--bg-2` |
| ![#edebe4](https://img.shields.io/badge/-%20-edebe4?style=flat-square) | `#edebe4` | `--ink` |
| ![dim](https://img.shields.io/badge/-%20-8a8983?style=flat-square) | ink · 58% | `--ink-dim` |
| ![faint](https://img.shields.io/badge/-%20-55544f?style=flat-square) | ink · 34% | `--ink-faint` |
| ![#ff5227](https://img.shields.io/badge/-%20-ff5227?style=flat-square) | `#ff5227` | `--accent` |

```css
:root {
  --bg: #0b0b0a;  --bg-2: #131311;  --ink: #edebe4;
  --line: rgba(237, 235, 228, 0.14);      /* hairline grid */
  --accent: #ff5227;                      /* the only color */
  --pad: clamp(1.25rem, 4vw, 4rem);       /* fluid gutters */
  --ease: cubic-bezier(0.22, 1, 0.36, 1); /* one shared easing */
}
```

| | |
|---|---|
| `HAIRLINES` | 1px borders at 14% ink separate every section, row and fact — the "printed grid" feel |
| `FLUID SCALE` | Every size is a clamp() — hero name clamp(3.4rem, 15.5vw, 15rem), section titles clamp(2.4rem, 6vw, 4.6rem) |
| `ONE EASING` | A single expo-out curve (0.22, 1, 0.36, 1) drives reveals, hovers, menu, preloader — motion feels like one hand |
| `FILM GRAIN` | Fixed full-screen SVG feTurbulence noise (data-URI) at 4.5% opacity — analog texture, zero image requests |
| `BLEND MODES` | Header and cursor use mix-blend-mode: difference, staying legible over any background |
| `SELECTION` | ::selection inverts to vermilion — even highlighting text is on-brand; scrollbars hidden site-wide |

---

## `(04) — THE EMBER FIELD` — Hand-written *GLSL*

New in Vol. 06: behind every page sits a fixed `<canvas>` at `z-index: -1` running a raw WebGL fragment shader — no Three.js, just a compiled program and a fullscreen triangle. Domain-warped fBm noise (`fbm(p + 2.1·r)` where `r` is built from `q`, built from `p`) makes bone-colored smoke; a `smoothstep` ridge extractor paints **vermilion embers** on the crests; a vignette keeps the edges editorial-black and a 1-bit dither kills banding.

| | |
|---|---|
| `ENERGY` | One `uEnergy` uniform blends hero presence, contact flare, scroll velocity, and a preloader **ignition burst** (1.4, ×0.982 decay) — strong at the top, quiet mid-read, flaring at LET'S TALK |
| `CURSOR` | The lerped mouse adds Gaussian warmth (`exp(−d²·7)`) scaled by cursor speed, and the warp bends toward the pointer — the smoke *leans into your hand* |
| `BUDGET` | 0.5× render scale (≤1.5 dpr), `powerPreference: 'low-power'`, no alpha/depth/AA; an adaptive governor counts frames >27ms and self-degrades resolution ×0.65 |
| `FALLBACK` | No WebGL, failed compile, or reduced motion → the canvas removes itself; the site stands on plain `--bg` |

---

## `(05) — THE MOTION SYSTEM` — The page leans into its *momentum*

Also new in Vol. 06, all in `motion.js`, all gated behind an `html.has-motion` class so the CSS is inert without it:

| | |
|---|---|
| `INERTIAL SCROLL` | Wheel events feed a target; a rAF loop eases real scroll toward it at lerp 0.11. Native jumps (keyboard, scrollbar) are detected and resynced, never fought. Anchors glide on the same curve |
| `VELOCITY SHEAR` | Smoothed scroll velocity maps to skewY (±3.4°) on the hero, section heads and lists — the page shears with momentum and settles when you stop |
| `LETTER CASCADE` | Hero/contact titles split into per-letter spans rising from translateY(118%) rotate(5deg), 50ms stagger via `--i`; `fitLines()` re-fits after the split (`window.__refitHero`) |
| `LIVE MARQUEE` | The CSS ticker hands over to JS: base 42px/s ± a velocity term clamped at 860 — it accelerates with scroll and **reverses when you backtrack** |
| `CHOREOGRAPHY` | Header hides going down / returns coming up; 2px vermilion scroll-progress hairline; hero lines drift apart (±220px); magnetic buttons; stat counters; scroll hint fades at 80px |

**Page dialects** — `cert-motion.js` treats certificates as a *dossier*: redaction bars sweep PROOF OF WORK, features are stamped down with a vermilion flash, tiles file in with index-derived rotations, labels type themselves with a `▌` caret, and every certificate tilts in 3D with a cursor-tracking sheen. `sheichobi/darkroom.js` treats photographs as *prints*: they develop from `blur(14px) brightness(1.9) grayscale(1)`, hover racks focus to one frame while siblings fall back (opacity, so the sheet never repaints), the lightbox opens as a `clip-path: circle()` **aperture from the exact click point**, a shutter blinks between photos, and the film grain breathes with scroll speed — on a loop that only runs while scrolling.

---

## `(06) — THE BUBBLES` — A cursor that *talks*

One 12px dot follows the pointer through a lerp loop (`x += (target − x) × 0.22`, per animation frame). It never stays a dot: it morphs into *whisper pills* and a *reading lens* depending on what — even which *word* — you hover.

### `MODE 1 — WHISPER`

Any element with a `data-whisper` attribute makes the dot stretch into an ink-colored caption pill with a Space Mono aside. It reacts to **separate words**: in "Developer, researcher, photographer" each word carries its own whisper (*"me, when a keyboard is in reach"*, *"me, when a question won't let go"*, *"me, when the light gets good"*). A `||` in the attribute separates variants that cycle on every re-hover. The pill drifts 26px above the pointer, flips below near the top edge, and clamps itself inside the viewport near the sides. Width is measured from the label + 36px.

### `MODE 2 — LENS`

Paragraphs marked `data-secret` hold two layers: the visible text and a hidden `.secret__layer` — the same thought rewritten candidly, in accent-orange Instrument Serif italic. Over these, the bubble becomes a 78px-radius transparent circle with a vermilion border, and the hidden layer is revealed through a per-frame `clip-path: circle(r at x y)` that tracks the cursor — a reading glass that shows what the page really thinks. Radius eases at 0.16/frame, so the lens breathes open and closed.

```js
/* one rAF loop drives everything */
x += (targetX - x) * 0.22;              // dot follows with inertia
pillOffY += (offTarget - pillOffY) * 0.2; // whisper drift (26px up, −34 near top)
lensR += (lensTargetR - lensR) * 0.16;    // lens radius easing → 78px
layer.style.clipPath = `circle(${lensR}px at ${x - rect.left}px ${y - rect.top}px)`;
```

Links grow the dot to a 52px halo in `mix-blend-mode: difference`; links with their own whisper show the pill instead. The whole system mounts only on fine pointers and switches off under `prefers-reduced-motion` — mobile falls back to the native cursor, nothing breaks.

---

## `(07) — TECHNIQUES & MICRO-INTERACTIONS` — Alive in the *details*

| | |
|---|---|
| `PRELOADER` | v6: the count is a real load gate — it **holds at 99** until fonts + window load resolve (3.5s cap so nobody gets trapped), then the curtain lifts, the shader ignites and the letters cascade — no layout shift after the reveal |
| `TYPE REVEAL` | Hero words sit at translateY(112%) inside overflow-hidden lines; loading flips them to 0 with a 0.12s stagger — the classic masked reveal, no library |
| `SCROLL REVEALS` | IntersectionObserver (threshold 0.12, −6% bottom margin) adds .is-in once per element; gated behind an html.js class so no-JS users see everything instantly |
| `WORK ROWS` | Hover inverts each row via a ::before that scaleY's from bottom, flipping text to background color while the index digit turns vermilion and the title slides 10px |
| `PROJECT PREVIEW` | A cursor-following stat card (lerp 0.12): each project leads with its headline outcome — 121 checks, 0.89 ROC-AUC, zero conflicts — over a per-project gradient; hovering row n translates the strip by n × −100% — desktop only |
| `CERTIFICATE PREVIEW` | The résumé's certifications reuse the same cursor card, holding a 720px WebP thumbnail of each certificate; it opens left of the cursor when the right edge is too close. Clicking a row opens the full certificate in the shared modal, and Enter does the same from the keyboard. Desktop only for the card; the click works everywhere |
| `PARALLAX` | Images with data-parallax get translateY(offset × −speed) + scale(1.12) from a scroll-throttled rAF, skipping anything off-screen |
| `MARQUEE` | Pure CSS fallback (duplicated track, 36s loop); on desktop with motion enabled, `motion.js` takes over and drives it by scroll velocity |
| `LIVE CLOCK` | Intl.DateTimeFormat pinned to Asia/Kolkata ticks every second in header and footer — the site knows what time it is at home |
| `COPY EMAIL` | The email line itself is the copy control — click copies via navigator.clipboard and the type flashes "copied ✓" for 1.4s; no clipboard, denied permission, or a modified click all fall back to plain mailto |
| `CONTACT FORM` | LET'S TALK is a button — clicking it swaps the giant type for a name/email/message form (fields stagger in, Escape restores). Posts to FormSubmit via fetch with a honeypot; no backend, no reload |
| `MENU` | Fullscreen overlay slides down with staggered per-link delays (0.10s → 0.34s); Escape closes, body scroll locks |
| `CERT MODAL` | Certificates open in a dimmed dialog (rgba(8,8,7,0.96)); close by ×, backdrop click, or Escape — the × rotates 90° on hover |
| `PORTRAIT` | About photo is sticky and grayscale(1); hovering restores color — a small reward for reading |

**Easter eggs** — Open DevTools and the console says hi, with a link to this source and to the credits. A giant ASCII-art portrait hides in an HTML comment at the end of index.html, the résumé whispers *"aka Janam Kundali"*, and the footer credit insists — correctly — that *"even this bubble is handmade."*

- **`404.html`** · a missing page gets the hero's solid-over-outline type, the ember field, and a small working terminal: `help`, `ls`, `cd resume`, `cat humans.txt`, `whoami`, tab completion and ↑↓ history. It reads the path you asked for and guesses the page you meant (`/resme` → *did you mean /resume.html?*). Output is built with `textContent` only, since the path is whatever the visitor typed. Every URL on it is absolute, because GitHub Pages serves it at any depth.
- **[`/humans.txt`](https://www.mosambiswas.com/humans.txt)** · the [humanstxt.org](https://humanstxt.org) credits: who made the site, the four typefaces and their foundries, the tools. Every page links it with `<link rel="author">`.
- **`curl mosambiswas.com` and `ssh mosambiswas.com`** · the bare domain points at [Shellfolio](https://github.com/BiswasMosam/Shellfolio), a small Go server (live since 27 September 2026): curl gets the résumé in colour, ssh gets the whole portfolio as a terminal app, and browsers are sent on to www as before. Both are eggs, claimed through `/?curl` and `/?ssh` links they print.
- **`www.mosambiswas.com/cv`** · the same coloured résumé from a static host, which is how the curl trick ran before the server. [`cv/index.html`](cv/index.html) is one file that is two things: its HTML head hides inside an OSC escape sequence (`ESC ] … BEL`) that terminals swallow unprinted, so curl shows only the coloured text; a browser reads the same bytes as HTML, and [`cv.js`](cv/cv.js) turns the colour codes into styled spans and fits the 78 columns to the window. The file is generated by [Shellfolio](https://github.com/BiswasMosam/Shellfolio) (`go run . -cv ../BiswasMosam.github.io/cv/index.html`), so regenerate it whenever the résumé changes.
- **↑↑↓↓←→←→BA** · the Konami code puts the ember field into overdrive for three seconds: the smoke churns five times faster and far more of it catches fire (`uOver` in the shader lowers the ember threshold; time is accumulated, not read off the clock, so the speed-up never makes the smoke jump).
- **Bot paths** · `/wp-admin`, `/.env`, `/.git/config`, `/phpmyadmin`, `*.php` and friends get a 404 that answers back, for the rare human who tries one by hand.
- **[`/help`](https://www.mosambiswas.com/help)** · the spoiler page: every egg, where it is and how to trigger it, with a live try-it for most of them (Konami keycaps that light up as you type, a whisper and a lens to hover, the source portrait fetched on demand, copy buttons for the curl command). `noindex`, out of the sitemap, and linked only from the 404 terminal's `help` and `humans.txt`. **Add every new egg here, and to the list in `eggs.js`.**
- **[`eggs.js`](eggs.js), the collection** · seventeen eggs, tracked per browser in `localStorage` (`mb:eggs`). The first time one is found, a small note says which and how many are left; `/help` shows a shelf of squares, one per egg, that fill in, can blur the steps for the ones not found yet, and can forget them all (two clicks). PixelShift and Fill.ai load it from the same origin, so their eggs count too. Eggs that live where no script runs (the page source, `humans.txt`, the terminal résumé) end with a claim link, `/?source`, `/?humans`, `/?curl`, `/?ssh`, and arriving through it counts. `/help`'s "type it for me" button doesn't earn the Konami egg: only a real key press (`isTrusted`) does.
- **Right-click** · switched off, but not dead: a small menu of the site's own opens instead (source, credits, copy my email, the egg count). Text fields keep the browser's menu. It lives in `eggs.js` so the gallery shares it; it closes on a real scroll, not on the tail of the inertial one.
- **The bubble falls asleep** · thirty seconds of stillness and the cursor bubble breathes slowly and snores two z's; moving wakes it with a start. The breathing animates its size, never `scale`: JS writes the bubble's `transform` every frame, and `scale` multiplies that translate too, which dragged the bubble toward the corner.
- **Type a word** · with no field focused, `hire` opens the contact form and `mosam` turns the hero's letters over one by one (Web Animations, so the CSS transforms stay untouched).
- **Print the homepage** · a `.print-card` that only exists on paper: name, contact, a QR code (inline SVG, generated once, no library) back to the site. `body:has(> .print-card)` hides everything else in print; other pages print as before.
- **Darkroom safelight** · press `R` on SheiChobi and one fixed layer multiplies red over the page, the way a darkroom looks under its safelight. No filter on the photographs themselves.
- **PixelShift, split** and **Fill.ai, once more** · `rgb` on PixelShift's start screen pulls its pixel wordmark apart into the three channels; `Alt Shift F` on Fill.ai's page refills its demo form, or, when Fill.ai is installed and Chrome hands it the keys, counts the extension's own panel (`#fillai-root`) appearing on the page. Both live in those repos and report here through `eggs.js`.

---

## `(08) — PERFORMANCE, PWA & CARE` — Fast by *subtraction*

| | |
|---|---|
| `ZERO DEPS` | No framework, no icon font, no analytics script and no third-party bytes: the four typefaces are served from this repo |
| `GPU MOTION` | Every animation is transform/opacity only — reveals, marquee, parallax, cursor — so nothing forces layout or paint |
| `RAF DISCIPLINE` | Scroll and mousemove handlers are passive and coalesced into requestAnimationFrame; resize work is debounced |
| `IMAGES` | Photography ships as WebP with lazy loading + async decoding; the SheiChobi grid serves 900px thumbnails (~6× lighter) and saves full resolution for the lightbox; previews are CSS gradients instead of images |
| `SERVICE WORKER` | Registers only on mosambiswas.com; on dev origins old workers are unregistered and caches purged. In production: offline cache, SKIP_WAITING, one silent reload on controllerchange |
| `REDUCED MOTION` | prefers-reduced-motion collapses all animation to 0.01ms, removes the shader canvas, kills the cursor and marquee — all four v6 engines bail before doing any work |
| `GATED CSS` | Every v6 style block hides behind a JS-added class (`.has-motion`, `.has-dossier`, `.has-darkroom`) — without JS or with motion reduced, the stylesheet is inert and v5 reveals still work |
| `NO-JS` | Reveal styles only apply under an html.js flag set by script — without JavaScript the site is simply… all visible |
| `RESULT` | Lighthouse on the live site, 22 December 2026: SEO 100, best practices 100, accessibility 96, performance 84 on a phone. Installable as a PWA |

---

## `(09) — RUN IT LOCALLY`

All you need is a browser — no dependencies, no build tools.

```bash
git clone https://github.com/BiswasMosam/BiswasMosam.github.io.git
cd BiswasMosam.github.io

# open directly, or serve:
python -m http.server 8000   # → http://localhost:8000
```

Contributions and issues are welcome — fork, branch, PR. Licensed under **MIT**; feel free to use this as inspiration or a template for your own portfolio.

---

<div align="center">

## `(—) COLOPHON` — LET'S *talk*

**[mosambiswas999@gmail.com](mailto:mosambiswas999@gmail.com)**

`GITHUB` [BiswasMosam](https://github.com/BiswasMosam) · `LINKEDIN` [mosambiswas](https://linkedin.com/in/mosambiswas) · `INSTAGRAM` [mosam.999](https://www.instagram.com/mosam.999) · `G.DEV` [MosamBiswas](https://g.dev/MosamBiswas)

`© 2026 MOSAM BISWAS` — `DESIGNED & BUILT BY HAND`

</div>
