# AquaTrace Presentation — Complete UI/UX, Design System & Page Blueprint

> **Purpose:** Self-contained specification and copy-paste boilerplate for building any new AquaTrace presentation page (e.g., `impact.html`, `architecture.html`, `demo.html`) so it matches `index.html` and `solution.html` **100% identically** in UI, UX, colors, background, animations, typography, and navigation.

---

## 1. Design Identity & Core Rules

- **Aesthetic:** Neo-Brutalist Maritime Tactical & Editorial Telemetry
- **Edges:** Strict `0px` border-radius everywhere (no rounded corners)
- **Borders:** Hard `2px solid #111111` on all cards, buttons, tags, badges, header, bottom bar, and dots
- **Shadows:** Offset hard rectangular drop shadows (`4px 4px 0 #111111` and `6px 6px 0 #111111`)
- **Surface:** Cream `#F6F4EE` (including `:fullscreen` and `::backdrop`)
- **Selection:** `::selection { background: #00A8E8; color: #111111; }`

---

## 2. Color Tokens

| Token | Value | Usage |
| :--- | :--- | :--- |
| `--cream` | `#F6F4EE` | Page background, header, bottom bar, slide card surface |
| `--stark` | `#111111` | Primary text, 2px borders, hard drop shadows |
| `--navy` | `#0F2537` | Logo box, slide tag badge, slide counter pill, active tab, background SVG ink |
| `--sky` | `#00A8E8` | Brand highlight (`Trace`), progress bar, primary CTA button, active dot, `h1 .accent` underline, watermark stroke |
| `--sky-dark` | `#0090C8` | Primary CTA hover state |
| `--sand` | `#D4A373` | Dot hover state |
| `--slate` | `#2B2D42` | Body paragraph copy, subtitle text, metric `<small>` label |
| `--red` | `#EF4444` | High-risk badges, glitch/stamp metric, Problem tag dot |
| `--amber` | `#FBBF24` | Caution / moderate delay badges |
| `--green` | `#10B981` | Live / online status dot, operational badges |

---

## 3. Typography & Google Fonts

Include this exact `<head>` font block:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=Playfair+Display:ital,wght@0,400..900;1,400..900&family=Plus+Jakarta+Sans:wght@400;500;600&family=Space+Mono:wght@400;700&family=Syne:wght@700;800&display=swap" rel="stylesheet">
```

| Role | CSS Variable | Font Family | Size / Weight |
| :--- | :--- | :--- | :--- |
| **Slide `h1`** | `--f-headline` | `'Playfair Display', serif` | `800 clamp(2.4rem, 5.5vw, 4.2rem)/1.02`, uppercase |
| **Slide `h1 .accent`** | `--f-headline` | `'Playfair Display', serif` | `700 italic`, `border-bottom: 4px solid #00A8E8` |
| **Slide `h2`** | `--f-headline` | `'Playfair Display', serif` | `800 clamp(1.65rem, 3.4vw, 2.6rem)/1.08` |
| **Brand / Metrics / Watermark** | `--f-display` | `'Syne', sans-serif` | `800` |
| **Body Copy (`p`)** | `--f-body` | `'Plus Jakarta Sans', sans-serif` | `500 clamp(.92rem, 1.2vw, 1.08rem)/1.65` |
| **Tags, Counters, Buttons, Badges** | `--f-mono` | `'Space Mono', monospace` | `400` / `700`, uppercase |

---

## 4. Background Pattern & 3D Parallax (`design1.txt §1`)

Behind all UI layers (`z-index: 0`), render an **Orthographic Coordinate Grid**:

- **Stage (`.bg-stage`):** `position: fixed; inset: 0; perspective: 1200px; pointer-events: none; overflow: hidden; z-index: 0;`
- **Layer (`.hero-bg`):** `top: -15%; left: -15%; width: 130%; height: 130%; color: #0F2537; opacity: 0.12; transform: translateZ(-100px); transition: transform 700ms cubic-bezier(0.2, 0.8, 0.2, 1);`
- **Grid Tile (`64×64px`):**
  - Top + left border: `M64 0H0V64` (`1px` stroke)
  - Center crosshair `+`: `M32 28v8M28 32h8` (`1.5px` stroke)
- **Bathymetric Depth Contours:** 7 flowing S-curves (`i = 1..7`, `1.5px` stroke, no fill):
  `M-50 ${120 + 70 * i} C 300 ${40 + 80 * i}, 600 ${260 + 50 * i}, 900 ${140 + 70 * i} S 1500 ${60 + 80 * i}, 2200 ${200 + 60 * i}`
- **Longitude Tick Labels:** `Space Mono Bold 11px`, `y = 40`, `x = 40 + 256 * i` (`i = 0..7`), text `40.0°E` incrementing `+1.5°` per step.
- **Mouse Parallax:** On `mousemove` (when `prefers-reduced-motion` is not active):
  `translateZ(-100px) rotateX(${y * -3}deg) rotateY(${x * 4}deg)` where `x, y` are normalized `[-1, 1]`.

---

## 5. Layout Architecture & Components

```
┌─────────────────────────────────────────────────────────────────────────┐
│ HEADER (64px fixed, #F6F4EE, 2px solid #111)                            │
│  [Logo Box + AquaTrace / SAR + AIS TRACKER]   [LIVE PILL] [TABS] [FS]   │
├─────────────────────────────────────────────────────────────────────────┤
│ PROGRESS BAR (3px, #00A8E8, top: 62px)                                  │
│                                                                         │
│                        ┌───────────────────────────┐                    │
│                        │ [TAG]                     │                    │
│                        │ HEADLINE (Playfair)       │                    │
│                        │ Body copy (Plus Jakarta)  │                    │
│                        │ [Chips / Metric Box]      │                    │
│                        │ ───────────────────────── │                    │
│                        │ Footer          (01)      │                    │
│                        └───────────────────────────┘                    │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│ BOTTOM BAR (56px fixed, #F6F4EE, 2px solid #111)                        │
│  [01 / 07]                  ■ ■ ■ ■ ■ ■ ■             [←] [NEXT →]      │
└─────────────────────────────────────────────────────────────────────────┘
```

### Component Specs:
1. **Header (`header`, `height: 64px`, `z-index: 50`):**
   - Left: `.brand` with `36×36` Dark Navy `.logo-box` (satellite dish SVG in `#00A8E8`), `AquaTrace` title, `SAR + AIS TRACKER` subtitle.
   - Right:
     - `.pill`: `SENTINEL-1 ONLINE` with blinking `#10B981` square dot (`animation: blink 1.4s infinite`). Hidden `< 640px`.
     - `.tab-bar`: Page switcher links (`PROBLEM`, `SOLUTION`, plus any new page tab). Active tab has `#0F2537` fill and `#F6F4EE` text.
     - `#fs-btn` (`.fs-btn`): `34×30px` brutalist fullscreen toggle button in the top-right corner. Toggles `document.documentElement.requestFullscreen()` / `document.exitFullscreen()` and swaps expand/compress SVG on `fullscreenchange`.
2. **Progress Bar (`#bar`):** `height: 3px`, `#00A8E8`, `top: 62px`, `width: ((cur + 1) / SLIDES.length) * 100%`, `transition: width .5s cubic-bezier(.2,.8,.2,1)`.
3. **Slide Card (`.card`):**
   - `max-width: 680px`, `background: #F6F4EE`, `border: 2px solid #111111`, `box-shadow: 6px 6px 0 #111111`, `padding: clamp(28px, 4vw, 48px)`.
   - `.tag`: `#0F2537` background, `#F6F4EE` text, `6×6px` colored square indicator (`--red` for Problem, `--sky` for Solution/other).
   - `.metric`: White `#FFFFFF` sub-card, `2px solid #111111`, `4px 4px 0 #111111`, optional `.badge` (`badge-red`, `badge-amber`, `badge-green`, `badge-sky`), optional `.glitch` or `.stamp` modifier.
   - `.chips`: Optional flex-wrap row of rectangular `Space Mono` tags (`border: 2px solid #111111`, `2px 2px 0 #111111`, hover `#00A8E8`).
   - `.num`: Background index watermark (`01`, `02`, ...) in `Syne 800`, `color: transparent`, `-webkit-text-stroke: 1.5px rgba(0,168,232,.22)`. Hidden `< 640px`.
   - `.card-foot`: Top-bordered (`2px solid #111111`) footer note in `Space Mono Bold`.
4. **Bottom Bar (`.bottom`, `height: 56px`, `z-index: 40`):**
   - Left: `#cnt` (`01 / 07`) in `#0F2537` box with `#F6F4EE` text.
   - Center: `.dots` (`12×12px` square buttons, active = `#00A8E8`, hover = `#D4A373`).
   - Right: `.nav-btns` (`#prev` and `#next.cta` in `#00A8E8`, hover translates `-2px, -2px` with `6px 6px 0 #111111` shadow, active translates `+2px, +2px`).

---

## 6. Animations & Interactive Behaviors

1. **Slide Transition:** `opacity: 0; transform: translateY(18px)` → `.on` (`opacity: 1; transform: none`) over `0.5s cubic-bezier(.2,.8,.2,1)`.
2. **Typewriter (`type: 'end'`):** Final slide types `TYPEWRITER` string into `<h2>` at `38ms` per character (`1ms` if `prefers-reduced-motion: reduce`).
3. **Numeric Counter (`stat.num != null`):** Cubic ease-out (`1 - (1 - p)^3`) over `1800ms` using `requestAnimationFrame`.
4. **Navigation Inputs:**
   - **Buttons:** `#prev` and `#next`
   - **Dots:** Click any square dot to jump directly to that slide
   - **Screen Click/Tap:** Clicking outside `header`, `.bottom`, and `.card` advances (right 75%) or goes back (left 25%)
   - **Keyboard:** `ArrowRight`, `ArrowDown`, `PageDown`, `Space` (next); `ArrowLeft`, `ArrowUp`, `PageUp` (prev); `Home` (first); `End` (last); `F` (fullscreen)
   - **Touch Swipe:** Horizontal swipe `> 50px`
   - **Mouse Wheel:** Vertical scroll `|deltaY| >= 20`, throttled to `800ms`
5. **Multi-Page Chaining:**
   - `?slide=last` URL parameter opens the page directly on its last slide (`SLIDES.length - 1`).
   - Navigating past the last slide (`n >= SLIDES.length`) redirects to `NEXT_PAGE` (if configured).
   - Navigating before the first slide (`n < 0`) redirects to `PREV_PAGE + '?slide=last'` (if configured).

---

## 7. Complete Drop-In Template (Copy & Customize `SLIDES`)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>AquaTrace — New Section</title>
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=Playfair+Display:ital,wght@0,400..900;1,400..900&family=Plus+Jakarta+Sans:wght@400;500;600&family=Space+Mono:wght@400;700&family=Syne:wght@700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --cream:     #F6F4EE;
      --stark:     #111111;
      --navy:      #0F2537;
      --sky:       #00A8E8;
      --sky-dark:  #0090C8;
      --sand:      #D4A373;
      --slate:     #2B2D42;
      --red:       #EF4444;
      --amber:     #FBBF24;
      --green:     #10B981;
      --brutal:    4px 4px 0 var(--stark);
      --brutal-lg: 6px 6px 0 var(--stark);
      --f-display: 'Syne', sans-serif;
      --f-headline:'Playfair Display', serif;
      --f-mono:    'Space Mono', monospace;
      --f-body:    'Plus Jakarta Sans', sans-serif;
    }

    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    ::selection { background: var(--sky); color: var(--stark); }

    html, body {
      height: 100%; overflow: hidden;
      background-color: #F6F4EE;
      color: var(--stark);
      font-family: var(--f-body);
      -webkit-font-smoothing: antialiased;
    }
    html:fullscreen, html:-webkit-full-screen, ::backdrop { background-color: #F6F4EE; }

    /* Background Grid Stage */
    .bg-stage { position: fixed; inset: 0; perspective: 1200px; pointer-events: none; overflow: hidden; z-index: 0; }
    .hero-bg {
      position: absolute; top: -15%; left: -15%; width: 130%; height: 130%;
      color: var(--navy); opacity: 0.12; transform: translateZ(-100px);
      transition: transform 700ms cubic-bezier(0.2, 0.8, 0.2, 1); will-change: transform;
    }

    /* Header */
    header {
      position: fixed; top: 0; left: 0; right: 0; height: 64px;
      background: var(--cream); border-bottom: 2px solid var(--stark);
      display: flex; align-items: center; justify-content: space-between;
      padding: 0 clamp(16px, 4vw, 48px); z-index: 50;
    }
    .brand { display: flex; align-items: center; gap: 10px; text-decoration: none; color: var(--stark); }
    .logo-box {
      width: 36px; height: 36px; background: var(--navy); border: 2px solid var(--stark);
      box-shadow: 2px 2px 0 var(--stark); display: grid; place-items: center; flex-shrink: 0;
    }
    .logo-box svg { width: 18px; height: 18px; color: var(--sky); }
    .brand-name { font: 800 1.15rem/1 var(--f-display); letter-spacing: -.02em; }
    .brand-name em { font-style: normal; color: var(--sky); }
    .brand-sub { font: 700 .58rem/1 var(--f-mono); letter-spacing: .1em; color: var(--slate); margin-top: 2px; }

    .hdr-right { display: flex; align-items: center; gap: 10px; }
    .pill {
      display: flex; align-items: center; gap: 7px; border: 2px solid var(--stark); background: #fff;
      box-shadow: 2px 2px 0 var(--stark); padding: 4px 10px;
      font: 700 .65rem/1 var(--f-mono); text-transform: uppercase;
    }
    .pill .dot { width: 7px; height: 7px; background: var(--green); border: 1px solid var(--stark); animation: blink 1.4s infinite; }
    @keyframes blink { 50% { opacity: .35; } }

    .tab-bar { display: flex; border: 2px solid var(--stark); box-shadow: 2px 2px 0 var(--stark); background: #fff; }
    .tab-bar a { font: 700 .62rem/1 var(--f-mono); text-decoration: none; padding: 6px 11px; color: var(--stark); transition: .15s; }
    .tab-bar a.on { background: var(--navy); color: var(--cream); }
    .tab-bar a:not(.on):hover { background: var(--sky); color: var(--stark); }

    .fs-btn {
      width: 34px; height: 30px; border: 2px solid var(--stark); background: #fff;
      box-shadow: 2px 2px 0 var(--stark); display: grid; place-items: center;
      cursor: pointer; color: var(--stark); transition: background .15s, transform .12s;
    }
    .fs-btn:hover { background: var(--sky); transform: translate(-1px,-1px); }
    .fs-btn:active { transform: translate(1px,1px); box-shadow: none; }
    .fs-btn:focus-visible { outline: 3px solid var(--sky); outline-offset: 2px; }
    .fs-btn svg { width: 15px; height: 15px; }

    /* Progress */
    #bar { position: fixed; top: 62px; left: 0; height: 3px; background: var(--sky); width: 0%; z-index: 51; transition: width .5s cubic-bezier(.2,.8,.2,1); }

    /* Slides */
    main { position: fixed; inset: 64px 0 0 0; display: flex; align-items: center; justify-content: center; z-index: 10; }
    .slide {
      position: absolute; inset: 0; display: flex; align-items: center; justify-content: center;
      padding: clamp(20px, 4vw, 60px); opacity: 0; pointer-events: none;
      transform: translateY(18px); transition: opacity .5s, transform .5s cubic-bezier(.2,.8,.2,1);
    }
    .slide.on { opacity: 1; pointer-events: auto; transform: none; }

    .card {
      width: 100%; max-width: 680px; background: var(--cream);
      border: 2px solid var(--stark); box-shadow: var(--brutal-lg);
      padding: clamp(28px, 4vw, 48px); position: relative;
    }
    .tag {
      display: inline-flex; align-items: center; gap: 6px;
      background: var(--navy); color: var(--cream); border: 2px solid var(--stark);
      padding: 3px 9px; margin-bottom: 20px; font: 700 .68rem/1 var(--f-mono);
      text-transform: uppercase; letter-spacing: .06em;
    }
    .tag i { width: 6px; height: 6px; background: var(--sky); display: block; }

    .card h1 { font: 800 clamp(2.4rem, 5.5vw, 4.2rem)/1.02 var(--f-headline); letter-spacing: -.02em; text-transform: uppercase; margin-bottom: 16px; }
    .card h1 .accent { font-family: var(--f-headline); font-style: italic; font-weight: 700; text-transform: none; border-bottom: 4px solid var(--sky); padding-bottom: 1px; }
    .card h2 { font: 800 clamp(1.65rem, 3.4vw, 2.6rem)/1.08 var(--f-headline); letter-spacing: -.015em; margin-bottom: 14px; }
    .card p { font: 500 clamp(.92rem, 1.2vw, 1.08rem)/1.65 var(--f-body); color: var(--slate); max-width: 520px; }

    .metric { margin-top: 22px; border: 2px solid var(--stark); box-shadow: var(--brutal); background: #fff; padding: 14px 18px; display: inline-block; min-width: 220px; }
    .metric-top { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
    .metric b { font: 800 clamp(1.4rem, 2.6vw, 2rem)/1.1 var(--f-display); color: var(--navy); }
    .metric .badge { font: 700 .62rem/1 var(--f-mono); text-transform: uppercase; border: 2px solid var(--stark); padding: 2px 7px; }
    .badge-red { background: var(--red); color: #fff; }
    .badge-amber { background: var(--amber); color: var(--stark); }
    .badge-green { background: var(--green); color: var(--stark); }
    .badge-sky { background: var(--sky); color: var(--stark); }
    .metric small { display: block; margin-top: 6px; font: 400 .72rem/1.3 var(--f-mono); color: var(--slate); text-transform: uppercase; letter-spacing: .03em; }
    .metric b.glitch { color: var(--red); animation: glitch 1.3s steps(2) infinite; }
    @keyframes glitch { 0%,88%,100%{transform:none} 90%{transform:translateX(-3px) skewX(5deg)} 94%{transform:translateX(3px)} }
    .metric.stamp { border-color: var(--red); }
    .metric.stamp b { color: var(--red); }

    .chips { margin-top: 16px; display: flex; flex-wrap: wrap; gap: 7px; }
    .chips span {
      border: 2px solid var(--stark); box-shadow: 2px 2px 0 var(--stark); background: #fff;
      padding: 4px 10px; font: 700 .68rem/1 var(--f-mono); text-transform: uppercase;
      transition: background .15s, transform .15s;
    }
    .chips span:hover { background: var(--sky); transform: translate(-1px,-1px); }

    .num {
      position: absolute; right: clamp(24px,4vw,48px); bottom: clamp(16px,3vw,36px);
      font: 800 min(28vh, 20vw)/1 var(--f-display); color: transparent;
      -webkit-text-stroke: 1.5px rgba(0,168,232,.22); pointer-events: none; user-select: none;
    }
    .card-foot { margin-top: 20px; padding-top: 14px; border-top: 2px solid var(--stark); font: 700 .78rem/1.4 var(--f-mono); color: var(--navy); max-width: 520px; }

    /* Bottom Bar */
    .bottom {
      position: fixed; bottom: 0; left: 0; right: 0; height: 56px;
      background: var(--cream); border-top: 2px solid var(--stark);
      display: flex; align-items: center; justify-content: space-between;
      padding: 0 clamp(16px, 4vw, 48px); z-index: 40;
    }
    #cnt { font: 700 .82rem/1 var(--f-mono); background: var(--navy); color: var(--cream); border: 2px solid var(--stark); box-shadow: 2px 2px 0 var(--stark); padding: 5px 10px; }
    .dots { display: flex; gap: 8px; align-items: center; }
    .dots button { width: 12px; height: 12px; border: 2px solid var(--stark); background: #fff; cursor: pointer; box-shadow: 2px 2px 0 var(--stark); transition: background .2s, transform .15s; padding: 0; }
    .dots button:hover { background: var(--sand); transform: translate(-1px,-1px); }
    .dots button.on { background: var(--sky); }
    .dots button:focus-visible { outline: 3px solid var(--sky); outline-offset: 2px; }

    .nav-btns { display: flex; gap: 8px; }
    .nav-btns button {
      height: 38px; min-width: 38px; border: 2px solid var(--stark); background: #fff;
      box-shadow: var(--brutal); cursor: pointer; display: flex; align-items: center; justify-content: center;
      padding: 0 12px; font: 700 .72rem/1 var(--f-mono); text-transform: uppercase; color: var(--stark);
      transition: transform .12s, box-shadow .12s, background .15s;
    }
    .nav-btns button:hover:not(:disabled) { transform: translate(-2px,-2px); box-shadow: var(--brutal-lg); }
    .nav-btns button:active:not(:disabled) { transform: translate(2px,2px); box-shadow: 2px 2px 0 var(--stark); }
    .nav-btns button:disabled { opacity: .35; cursor: not-allowed; box-shadow: none; }
    .nav-btns button:focus-visible { outline: 3px solid var(--sky); outline-offset: 2px; }
    .nav-btns button.cta { background: var(--sky); padding: 0 18px; }
    .nav-btns button.cta:hover { background: var(--sky-dark); }
    .nav-btns button svg { width: 16px; height: 16px; }

    @media (prefers-reduced-motion: reduce) { .slide, #bar { transition: none !important; } .glitch { animation: none !important; } }
    @media (max-width: 639px) { .pill, .num { display: none; } .metric { min-width: 0; width: 100%; } }
    ::-webkit-scrollbar { width: 8px; }
    ::-webkit-scrollbar-track { background: var(--cream); border-left: 1px solid var(--stark); }
    ::-webkit-scrollbar-thumb { background: var(--navy); border: 1px solid var(--stark); }
  </style>
</head>
<body>
  <div class="bg-stage" aria-hidden="true">
    <svg class="hero-bg" id="hero-bg">
      <defs>
        <pattern id="hero-grid" width="64" height="64" patternUnits="userSpaceOnUse">
          <path d="M64 0H0V64" fill="none" stroke="currentColor" stroke-width="1"/>
          <path d="M32 28v8M28 32h8" stroke="currentColor" stroke-width="1.5"/>
        </pattern>
      </defs>
      <rect width="100%" height="100%" fill="url(#hero-grid)"/>
      <g id="bg-contours" fill="none" stroke="currentColor" stroke-width="1.5"></g>
      <g id="bg-ticks" fill="currentColor" font-family="Space Mono, monospace" font-weight="700" font-size="11"></g>
    </svg>
  </div>

  <header>
    <a href="index.html" class="brand">
      <div class="logo-box">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="square">
          <path d="M4 10a7 7 0 0 1 10-10"/><path d="M4 14a11 11 0 0 1 14-14"/>
          <circle cx="5" cy="19" r="2"/><path d="M7 17l7-7"/>
        </svg>
      </div>
      <div>
        <div class="brand-name">Aqua<em>Trace</em></div>
        <div class="brand-sub">SAR + AIS TRACKER</div>
      </div>
    </a>
    <div class="hdr-right">
      <div class="pill"><span class="dot"></span> SENTINEL-1 ONLINE</div>
      <nav class="tab-bar">
        <a href="index.html">PROBLEM</a>
        <a href="solution.html">SOLUTION</a>
        <!-- Add new tab link with class="on" -->
      </nav>
      <button id="fs-btn" class="fs-btn" aria-label="Enter fullscreen" title="Fullscreen (F)">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="square">
          <path d="M15 3h6v6M9 21H3v-6M21 3l-7 7M3 21l7-7"/>
        </svg>
      </button>
    </div>
  </header>
  <div id="bar"></div>

  <main id="root"></main>

  <div class="bottom">
    <div id="cnt">01 / 01</div>
    <div class="dots" id="dots"></div>
    <div class="nav-btns">
      <button id="prev" aria-label="Previous">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="square">
          <path d="M19 12H5M11 6l-6 6 6 6"/>
        </svg>
      </button>
      <button id="next" class="cta" aria-label="Next">NEXT &rarr;</button>
    </div>
  </div>

  <script>
    const PREV_PAGE = 'solution.html'; // null if first deck
    const NEXT_PAGE = null;            // e.g. 'next.html' or null to restart
    const TYPEWRITER = 'Your closing typewriter headline here.';

    const SLIDES = [
      {
        type: 'title',
        tag: 'SECTION // 00',
        title: 'SECTION <span class="accent">Title.</span>',
        p: 'Introductory description.',
        foot: 'TEAM AMONGUS — Subtitle'
      },
      {
        n: 1,
        tag: 'STEP // 01',
        h: 'Slide Heading',
        p: 'Slide body copy.',
        chips: ['Chip 1', 'Chip 2'],
        stat: { text: 'METRIC', badge: 'STATUS', cls: 'badge-sky', label: 'Metric caption' }
      },
      {
        type: 'end',
        tag: 'SUMMARY // 02',
        foot: 'Closing note.'
      }
    ];

    const root = document.getElementById('root');
    const cnt = document.getElementById('cnt');
    const bar = document.getElementById('bar');
    const dots = document.getElementById('dots');
    const prevB = document.getElementById('prev');
    const nextB = document.getElementById('next');
    const fsBtn = document.getElementById('fs-btn');
    const reduced = matchMedia('(prefers-reduced-motion:reduce)').matches;

    const els = SLIDES.map((s, k) => {
      const d = document.createElement('section');
      d.className = 'slide';
      const tagH = `<div class="tag"><i></i>${s.tag}</div>`;
      const heading = s.type === 'title' ? `<h1>${s.title}</h1>` : (s.h ? `<h2>${s.h}</h2>` : '');
      const para = s.p ? `<p>${s.p}</p>` : '';
      const numW = s.n ? `<div class="num">0${s.n}</div>` : '';
      const chipsH = s.chips ? `<div class="chips">${s.chips.map(c => `<span>${c}</span>`).join('')}</div>` : '';
      let statH = '';
      if (s.stat) {
        const g = s.stat.glitch ? ' glitch' : '';
        const st = s.stat.stamp ? ' stamp' : '';
        const badge = s.stat.badge ? `<span class="badge ${s.stat.cls || ''}">${s.stat.badge}</span>` : '';
        statH = `<div class="metric${st}"><div class="metric-top"><b class="v${g}">${s.stat.text || ''}</b>${badge}</div><small>${s.stat.label}</small></div>`;
      }
      const foot = s.foot ? `<div class="card-foot">${s.foot}</div>` : '';
      d.innerHTML = `<div class="card">${tagH}${heading}${para}${chipsH}${statH}${foot}${numW}</div>`;
      root.appendChild(d);

      const btn = document.createElement('button');
      btn.setAttribute('aria-label', 'Slide ' + (k + 1));
      btn.onclick = () => go(k);
      dots.appendChild(btn);
      return d;
    });

    let cur = -1, twI = 0, cAF = 0;
    function go(n) {
      if (n < 0) { if (PREV_PAGE) window.location.href = PREV_PAGE + '?slide=last'; return; }
      if (n >= SLIDES.length) { if (NEXT_PAGE) { window.location.href = NEXT_PAGE; return; } n = 0; }
      if (n === cur) return;
      cur = n;

      els.forEach((e, k) => e.classList.toggle('on', k === cur));
      [...dots.children].forEach((d, k) => d.classList.toggle('on', k === cur));
      cnt.textContent = `${String(cur + 1).padStart(2, '0')} / ${String(SLIDES.length).padStart(2, '0')}`;
      bar.style.width = `${((cur + 1) / SLIDES.length) * 100}%`;

      prevB.disabled = !PREV_PAGE && cur === 0;
      nextB.innerHTML = cur === SLIDES.length - 1 ? (NEXT_PAGE ? 'NEXT SECTION &rarr;' : 'RESTART &#8634;') : 'NEXT &rarr;';

      const s = SLIDES[cur];
      clearInterval(twI); cancelAnimationFrame(cAF);

      if (s.type === 'end') {
        const c = els[cur].querySelector('.card');
        let h2 = c.querySelector('h2');
        if (!h2) { h2 = document.createElement('h2'); c.querySelector('.tag').after(h2); }
        h2.textContent = '';
        let ci = 0;
        twI = setInterval(() => {
          h2.textContent = TYPEWRITER.slice(0, ++ci);
          if (ci >= TYPEWRITER.length) clearInterval(twI);
        }, reduced ? 1 : 38);
      }

      if (s.stat && s.stat.num != null) {
        const v = els[cur].querySelector('.v');
        const sc = s.stat, t0 = performance.now(), D = reduced ? 1 : 1800;
        const f = () => {
          const p = Math.min(1, (performance.now() - t0) / D);
          v.textContent = sc.fmt(sc.from + (sc.num - sc.from) * (1 - Math.pow(1 - p, 3)));
          if (p < 1) cAF = requestAnimationFrame(f);
        };
        f();
      }
    }

    const toggleFS = () => document.fullscreenElement ? document.exitFullscreen() : document.documentElement.requestFullscreen();
    fsBtn.onclick = e => { e.stopPropagation(); toggleFS(); };
    addEventListener('fullscreenchange', () => {
      const isFS = !!document.fullscreenElement;
      fsBtn.setAttribute('aria-label', isFS ? 'Exit fullscreen' : 'Enter fullscreen');
      fsBtn.innerHTML = isFS
        ? '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="square"><path d="M8 3v3a2 2 0 0 1-2 2H3m18 0h-3a2 2 0 0 1-2-2V3m0 18v-3a2 2 0 0 1 2-2h3M3 16h3a2 2 0 0 1 2 2v3"/></svg>'
        : '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="square"><path d="M15 3h6v6M9 21H3v-6M21 3l-7 7M3 21l7-7"/></svg>';
    });

    prevB.onclick = e => { e.stopPropagation(); go(cur - 1); };
    nextB.onclick = e => { e.stopPropagation(); go(cur + 1); };
    addEventListener('keydown', e => {
      if (['ArrowRight','ArrowDown','PageDown',' '].includes(e.key)) { e.preventDefault(); go(cur + 1); }
      else if (['ArrowLeft','ArrowUp','PageUp'].includes(e.key)) { e.preventDefault(); go(cur - 1); }
      else if (e.key === 'Home') go(0);
      else if (e.key === 'End') go(SLIDES.length - 1);
      else if (e.key === 'f' || e.key === 'F') toggleFS();
    });
    addEventListener('click', e => {
      if (e.target.closest('header') || e.target.closest('.bottom') || e.target.closest('.card')) return;
      go(e.clientX < innerWidth * 0.25 ? cur - 1 : cur + 1);
    });
    let tx = 0;
    addEventListener('touchstart', e => tx = e.touches[0].clientX, { passive: true });
    addEventListener('touchend', e => { const d = e.changedTouches[0].clientX - tx; if (Math.abs(d) > 50) go(d < 0 ? cur + 1 : cur - 1); }, { passive: true });
    let wt = 0;
    addEventListener('wheel', e => { const n = performance.now(); if (n - wt < 800 || Math.abs(e.deltaY) < 20) return; wt = n; go(e.deltaY > 0 ? cur + 1 : cur - 1); }, { passive: true });

    const startParam = new URLSearchParams(window.location.search).get('slide');
    go(startParam === 'last' ? SLIDES.length - 1 : 0);

    (() => {
      const svgNS = 'http://www.w3.org/2000/svg';
      const contoursG = document.getElementById('bg-contours');
      const ticksG = document.getElementById('bg-ticks');
      const heroBg = document.getElementById('hero-bg');
      for (let i = 1; i <= 7; i++) {
        const p = document.createElementNS(svgNS, 'path');
        p.setAttribute('d', `M-50 ${120 + 70 * i} C 300 ${40 + 80 * i}, 600 ${260 + 50 * i}, 900 ${140 + 70 * i} S 1500 ${60 + 80 * i}, 2200 ${200 + 60 * i}`);
        contoursG.appendChild(p);
      }
      for (let i = 0; i <= 7; i++) {
        const t = document.createElementNS(svgNS, 'text');
        t.setAttribute('x', 40 + 256 * i); t.setAttribute('y', 40);
        t.textContent = (40 + 1.5 * i).toFixed(1) + '°E';
        ticksG.appendChild(t);
      }
      if (!reduced) {
        addEventListener('mousemove', e => {
          const x = (e.clientX / innerWidth - 0.5) * 2;
          const y = (e.clientY / innerHeight - 0.5) * 2;
          heroBg.style.transform = `translateZ(-100px) rotateX(${(y * -3).toFixed(2)}deg) rotateY(${(x * 4).toFixed(2)}deg)`;
        });
      }
    })();
  </script>
</body>
</html>
```
