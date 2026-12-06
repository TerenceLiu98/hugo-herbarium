# Herbarium (`cklau-hugo-theme`) — Design System & Interaction Specification

> Inspired by [Making Software](https://www.makingsoftware.com/chapters/neural-nets-and-transformers) — **"Technical Manual × Classical Editorial"** aesthetic adapted for a bilingual (Chinese/English) academic & engineering Hugo blog.

---

## 1. Design Philosophy

1. **Canvas + Paper Sheet Architecture**: Separate the outer reading environment (`#fbfbfb` canvas) from the centred editorial content (`#ffffff` paper sheet with a crisp `1px` border).
2. **Typographic Contrast**: Pair classical editorial serif (`ET Book`, `EB Garamond`, `Noto Serif SC`) for headings and long-form prose with crisp technical monospace (`Departure Mono` / `IBM Plex Mono` / `ui-monospace`) for UI chrome, breadcrumbs, dates, word counts, section labels, and interactive controls.
3. **Restrained Editorial Olive Accent**: Keep the palette overwhelmingly neutral (paper white, off-white canvas, ink greys) and reserve a single archival **Olive Green** (`#4a5d23` light / `#9ab36a` dark) for active states, brand identity, reading progress indicator, and subtle interactive highlights.
4. **Tactile Micro-Interactions**:
   - **Right-edge Vernier Calliper Reading Ruler** (`0.00` – `0.99`) showing live scroll progress.
   - **Sticky Frosted-Glass Utility Bar** above the paper sheet with `< >` prev/next navigation, uppercase monospace breadcrumbs, and a typography/theme control popover (or direct theme + font-size controls).
   - **Desktop Left Sticky Sidebar** (site navigation + article Table of Contents with active-heading highlight) that collapses cleanly on tablet/mobile.
5. **100% Backwards Compatibility**: Preserve all existing Hugo shortcodes (`sidenote`, `annotation`, `research_card`, `tabgroup`, `tab`, `toggle`, `github`, `info`, `ruby`), light/dark mode (`html[data-theme="dark"]`), SEO/JSON-LD tags, and `custom_head.html` / `custom_body.html` hooks.

---

## 2. Colour Tokens (CSS Custom Properties)

Define in `layouts/partials/style.html`:

### Light Mode (`:root`)
| Token | Value | Usage |
| :--- | :--- | :--- |
| `--theme-canvas-bg` | `#fbfbfb` | Outer page background canvas |
| `--theme-bg` / `--theme-paper-bg` | `#ffffff` | Centred paper sheet background |
| `--theme-paper-border` | `rgba(0, 0, 0, 0.08)` | 1px crisp border around paper sheet |
| `--theme-paper-shadow` | `0 1px 3px rgba(0, 0, 0, 0.02)` | Subtle elevation |
| `--theme-body-color` | `#2b2b2b` | Primary prose ink |
| `--theme-heading-color` | `#111111` | Headings & strong text |
| `--theme-muted-color` | `#6e6e6e` | Secondary metadata, dates, subtitles |
| `--theme-subtle-color` | `#9a9a9a` | Ruler ticks, dividers, inactive breadcrumbs |
| `--theme-accent` | `#4a5d23` | Editorial Olive Green (brand, active nav, caliper, hover; ~7.5:1 contrast on `#fff`) |
| `--theme-accent-soft` | `rgba(74, 93, 35, 0.09)` | Soft olive highlight background |
| `--theme-glass-bg` | `rgba(251, 251, 251, 0.82)` | Sticky utility bar frosted glass |
| `--theme-border-color` | `#eaeaea` | Hairline dividers & borders |
| `--theme-code-bg` | `#f4f4f5` | Inline code background |
| `--theme-code-block-bg` | `#f6f6f7` | Code block background |

### Dark Mode (`html[data-theme="dark"]`)
| Token | Value | Usage |
| :--- | :--- | :--- |
| `--theme-canvas-bg` | `#141518` | Outer dark canvas |
| `--theme-bg` / `--theme-paper-bg` | `#1c1e22` | Centred dark paper sheet |
| `--theme-paper-border` | `rgba(255, 255, 255, 0.08)` | 1px crisp dark border |
| `--theme-paper-shadow` | `0 1px 4px rgba(0, 0, 0, 0.25)` | Subtle elevation |
| `--theme-body-color` | `#d4d6dc` | Primary prose ink |
| `--theme-heading-color` | `#f3f4f6` | Headings & strong text |
| `--theme-muted-color` | `#9aa0aa` | Secondary metadata |
| `--theme-subtle-color` | `#6c727f` | Ruler ticks, dividers |
| `--theme-accent` | `#9ab36a` | Warm Sage / Luminous Olive for dark mode (~8.2:1 contrast on `#1c1e22`) |
| `--theme-accent-soft` | `rgba(154, 179, 106, 0.15)` | Soft olive highlight background |
| `--theme-glass-bg` | `rgba(20, 21, 24, 0.82)` | Sticky utility bar frosted glass |
| `--theme-border-color` | `#2d3038` | Hairline dividers |
| `--theme-code-bg` | `#272a31` | Inline code background |
| `--theme-code-block-bg` | `#22252b` | Code block background |

---

## 3. Typography System

### Font Stacks
- **Editorial Serif (`--font-serif`)**:
  `"ET Book", "EB Garamond", Palatino, "Palatino Linotype", Georgia, "GenYoMinTC", "Noto Serif SC", serif`
- **Technical Monospace (`--font-mono`)**:
  `"Departure Mono", "IBM Plex Mono", "JetBrains Mono", ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace`
  - Load `IBM Plex Mono` (or `Departure Mono` via CDN/WOFF2 if available, with graceful fallback to `IBM Plex Mono` / system monospace) in `<head>` with `font-display: swap`.

### Scale & Rhythm
- **Base Prose**: `17px` (scalable via `--font-scale` CSS variable, default `1`, adjustable in reading settings popover: `0.9`, `1.0`, `1.1`), `line-height: 1.8`, optimal measure `max-width: 68ch` (~640px–680px).
- **Article Title (`h1`)**: Centred on single post pages, `clamp(1.85rem, 3vw, 2.45rem)`, `font-weight: 400`, `letter-spacing: -0.02em`, `line-height: 1.2`.
- **Article Subtitle / Meta Bar**:
  - Above `h1`: uppercase `--font-mono`, `11px`, `letter-spacing: 0.08em`, `--theme-muted-color`, e.g. `1,240 WORDS · 02 MAY, 2026 · AUTHOR`.
  - Below `h1` (if `.Description` exists): italic or muted serif subtitle, followed by a subtle centred mono divider `-----` (`letter-spacing: 0.25em`, `--theme-subtle-color`).
- **UI Chrome (Nav, Breadcrumbs, Dates, Tags, Buttons)**: `--font-mono`, `11px–12px`, `letter-spacing: 0.04em`.

---

## 4. Layout Architecture (Responsive Grid)

### Desktop (`>= 1200px`) — 3-Column Editorial Shell
```
+------------------+------------------------------------------+------+
|  LEFT SIDEBAR    |          STICKY UTILITY BAR              |      |
|  (240px fixed)   +------------------------------------------+      |
|                  |                                          | R    |
|  SITE TITLE      |           PAPER SHEET                    | U    |
|  (mono, accent)  |         (max-width: 960px)               | L    |
|                  |                                          | E    |
|  1. NAVIGATION   |    [  Centered Prose (~660px)  ]  [Side  | R    |
|   · Home         |                                   note]  | (36px|
|   · Blog         |                                          | right|
|   · Scientia     |                                          | edge)|
|                  |                                          |      |
|  2. ON THIS PAGE |                                          | 0.42 |
|   (TOC on posts) |                                          |      |
+------------------+------------------------------------------+------+
```

- **Left Sidebar (`240px`)**:
  - Sticky (`position: sticky; top: 0; height: 100dvh; overflow-y: auto; padding: 28px 20px`).
  - Top: Brand title (`{{ .Site.Title }}`) in `--font-mono` uppercase, `--theme-accent`.
  - Section 1 (`NAVIGATION`): Main menu links (`Home` + `.Site.Menus.main`) with tiny bullet dots; active page highlighted in `--theme-accent`.
  - Section 2 (`CONTENTS`, shown on single pages when `.TableOfContents` has headings): Clean nested TOC list; active heading highlighted via `IntersectionObserver`.
- **Centre Column (Flexible, centred)**:
  - **Sticky Utility Bar** (`position: sticky; top: 0; z-index: 30`):
    - Same `max-width` as the paper sheet (`960px`), frosted glass background (`--theme-glass-bg`, `backdrop-filter: blur(10px)`), height `44px`, bottom border `1px solid var(--theme-paper-border)`.
    - Left: `< >` prev/next article links (on single pages, using `.PrevInSection` / `.NextInSection`) + uppercase mono breadcrumb (`SECTION / PAGE TITLE`).
    - Right: Reading settings button (sliders icon) that toggles a clean popover with **Font Size (`A-` / `A` / `A+`)** and **Theme (`Light` / `Dark`)** toggles (persisted in `localStorage`).
  - **Paper Sheet (`<main class="paper-sheet">`)**:
    - `max-width: 960px`, `margin: 0 auto 48px`, `background: var(--theme-paper-bg)`, `border: 1px solid var(--theme-paper-border)`, `padding: 48px clamp(24px, 5vw, 72px)`.
    - Inside `<article>`, prose elements (`p`, `h2`, `h3`, `ul`, `ol`, `blockquote`, `pre`) are centred with `max-width: 660px; margin-left: auto; margin-right: auto;`.
    - **Sidenote Compatibility**: On wide screens (`>= 1200px`), `.sidenote` floats cleanly into the right inner margin of the paper sheet (or right margin space) without overlapping prose or the calliper ruler. On smaller screens, `.sidenote` collapses gracefully inline or as a subtle indented callout.
- **Right Edge Vernier Calliper Ruler (`fixed; right: 0; top: 0; bottom: 0; width: 48px`)**:
  - Visible on desktop (`>= 1024px`).
  - Vertical series of subtle horizontal tick marks along the right edge (longer ticks every 5th mark).
  - Live moving indicator in `--theme-accent` displaying formatted scroll progress (`0.00` to `0.99`) in `--font-mono` (`10px`).
  - Clicking anywhere on the ruler smoothly scrolls to that percentage of the document!

### Tablet & Mobile (`< 1200px`)
- Left sidebar collapses into a slide-over drawer triggered by a compact menu button in the Sticky Utility Bar.
- Right vernier ruler hides below `1024px` (replaced by a subtle `2px` `--theme-accent` progress hairline along the bottom of the sticky utility bar).
- Paper sheet becomes full-width with comfortable `20px` horizontal padding.

---

## 5. Page-Specific Layouts

1. **Single Article (`layouts/_default/single.html`)**:
   - Centred header block: mono metadata (`WORD COUNT · DATE · UPDATED · AUTHOR`), serif `h1`, optional description subtitle, centred `-----` divider.
   - Clean prose body with refined `blockquote` (subtle left accent border), `pre`/`code` (crisp 1px border + mono), images (subtle border + centred caption).
   - Footer tags styled as minimal mono pills + prev/next article cards at the bottom of the paper sheet.
2. **Archive / List Page (`layouts/_default/list.html`)**:
   - Section title + mono post count header.
   - Clean tabular list: fixed-width mono date (`02 MAY, 2026`) on the left, serif post title on the right, subtle bottom hairline border on hover with `--theme-accent` shift.
   - Bottom tag cloud styled with crisp mono pills + count badges.
3. **Home Page (`layouts/index.html`) — Dedicated Broadsheet Landing Page**:
   - Deliberately distinct from the 3-column chapter shell (no left sidebar, no paper-sheet frame, no caliper ruler) — rendered as a full-bleed editorial broadsheet (`max-width: 1180px`) directly on `--theme-canvas-bg`, echoing `makingsoftware.com`'s cover page:
     - **Oversized Masthead**: Giant uppercase `--font-mono` site title in `--theme-accent` (Olive Green) on the left; tagline, byline, and compact inline navigation + theme toggle on the right; full-width dotted architectural rule below.
     - **Asymmetric 2-Column Editorial Grid**:
       - Left (`1fr`): `_index.md` personal intro prose with a classic editorial drop cap on the opening paragraph.
       - Right (`1.45fr`): Blueprint dot-grid framed `[ DIRECTORY · INDEX ]` card (with vertical `FIG.001` margin labels) listing site sections, followed by a 2-column `RECENT WRITING` card grid.

---

## 6. Files to Create / Update

1. `layouts/_default/baseof.html`:
   - Add Google Fonts / webfont link for `IBM Plex Mono` (and optional `Departure Mono` fallback) with `display=swap`.
   - Structure the 3-part shell: `<aside class="site-sidebar">`, `<div class="site-workspace">` (containing sticky utility bar + `<main class="paper-sheet">` + `<footer>`), and `<aside class="reading-ruler" aria-hidden="true">`.
   - Include a lightweight, zero-dependency interactive script partial `layouts/partials/interactions_script.html` (caliper scroll progress + click-to-scroll, TOC active heading observer, mobile sidebar drawer toggle, reading settings popover for font-scale & theme).
2. `layouts/partials/header.html` & `layouts/partials/nav.html`:
   - Refactor into the sidebar brand + navigation + TOC structure, plus the sticky utility bar partial (`layouts/partials/utility_bar.html`).
3. `layouts/_default/single.html`:
   - Upgrade article header to centred editorial layout with mono metadata (`{{ .WordCount }} WORDS`), serif `h1`, subtitle, and `-----` divider.
   - Preserve all Schema.org microdata and JSON-LD intact.
4. `layouts/_default/list.html`:
   - Upgrade post list to mono dates + serif titles with clean hover states.
5. `layouts/partials/style.html`:
   - Implement all light/dark CSS tokens, typography, 3-column responsive grid, paper sheet, sticky frosted-glass bar, vernier caliper ruler, mobile drawer, and updated styles for existing shortcodes (`sidenote`, `research_card`, `tabgroup`, `toggle`, `info`, `annotation`, `post-tag`).
6. `layouts/partials/theme_toggle_script.html`:
   - Keep existing `data-theme` persistence and add `--font-scale` persistence (`localStorage.getItem('font-scale')`) so there is zero flash on load.

---

## 7. Verification Checklist

- [ ] `hugo server` builds `exampleSite` with zero warnings/errors.
- [ ] Light mode & dark mode both have high contrast and crisp borders.
- [ ] Desktop (`1440px`) shows left sticky sidebar, centred paper sheet on `#fbfbfb` canvas, sticky frosted-glass utility bar, and right-edge `0.00–0.99` vernier calliper ruler.
- [ ] Scrolling updates the calliper number & tick indicator smoothly; clicking the ruler scrolls the page.
- [ ] Reading settings popover switches Light/Dark mode and adjusts font scale (`A-` / `A` / `A+`).
- [ ] Mobile (`390px`) collapses sidebar into a working drawer and keeps typography readable with no horizontal overflow.
- [ ] Existing shortcodes (`sidenote`, `annotation`, `research_card`, `tabgroup`, `toggle`) render cleanly without layout breakage.
