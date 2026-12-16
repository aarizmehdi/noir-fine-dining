<div align="center">

# NOIR

**A zero-build, GSAP-choreographed fine-dining showcase website engineered for editorial precision and smooth browser performance.**

[Live Site](https://noir-fine-dining.vercel.app) · [Author](https://aarizm.dev)

![HTML5](https://img.shields.io/badge/HTML5-Single%20Document-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Design%20Tokens%20%26%20Grid-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla%20ES6%2B-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![GSAP](https://img.shields.io/badge/GSAP-3.12.5%20%2B%20ScrollTrigger-88CE02?style=flat-square&logo=greensock&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployed-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

</div>

---

## Table of Contents

- [What It Is](#what-it-is)
- [Who It Is For & The Problem It Solves](#who-it-is-for--the-problem-it-solves)
- [How It Works](#how-it-works)
- [Features](#features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [API & External Surface](#api--external-surface)
- [Data Flow](#data-flow)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Deployment](#deployment)
- [Security & Privacy](#security--privacy)
- [Limitations](#limitations)
- [Roadmap](#roadmap)
- [Contributing, License & Author](#contributing-license--author)

---

## What It Is

### Plain Overview

**NOIR** is a luxury fine-dining showcase website built by [Aariz Mehdi](https://aarizm.dev) as frontend design and interaction engineering work. Set around an editorial restaurant identity ("NOIR", presented on the site as established in 2018 in Peshawar, Pakistan), the site pairs an obsidian-and-gold visual theme with choreographed motion, interactive tasting menus, full-screen dish detail previews, and an expandable atmosphere gallery.

> **Showcase Content Notice:** All restaurant copy, operating hours, dish pricing (`PKR`), seat counts (`42 seats`), and historical figures presented in the page copy (`12` awards, `7` years, `40k+` guests) are fictional editorial showcase content authored for the site layout, not verified business records.

### Technical Overview

At the implementation level, NOIR is a self-contained, static single-page web application defined inside a single 2,184-line [`index.html`](index.html) file alongside two local photography assets ([`ourstory_new.png`](ourstory_new.png) and [`mocktail.png`](mocktail.png)). It has no bundler, package manager, framework runtime, or backend server. Visual polish and interactivity come from CSS custom properties, responsive CSS Grid/Flexbox layouts, Google Fonts (`Playfair Display`, `Cormorant Garamond`, `Montserrat`), `GSAP 3.12.5`, `ScrollTrigger 3.12.5`, a `requestAnimationFrame` dual-layer custom cursor, and vanilla JavaScript DOM controllers for category tabs, dish detail modals, and gallery lightbox navigation.

---

## Who It Is For & The Problem It Solves

### Target Audience

- **Design-focused founders and hospitality brands** evaluating how editorial typography, paced scroll choreography, and dark-mode photography translate a physical dining aesthetic to the web.
- **Frontend engineers and UI designers** studying custom cursor interpolation, GSAP timeline sequencing, modal state resets, and responsive breakpoints in pure HTML, CSS, and vanilla JavaScript.
- **Collaborators and reviewers** inspecting [Aariz Mehdi's](https://aarizm.dev) frontend craftsmanship and visual execution.

### Problem vs. Solution

| Challenge in Luxury Web Showcases | How NOIR Solves It |
| :--- | :--- |
| **Framework bloat for editorial sites:** Multi-package toolchains and hydration bundles slow down iteration and add build complexity to brochure and showcase pages. | **Zero-build static architecture:** Entire site ships from one self-contained [`index.html`](index.html) and two local images, running directly on static hosting with no compile step. |
| **Flat, generic hospitality templates:** Stock layouts often rely on default system cursors, abrupt section jumps, and unstyled text blocks that undercut high-end brand positioning. | **Bespoke typography & motion choreography:** Pairs `Playfair Display`, `Cormorant Garamond`, and `Montserrat` over `#0A0A0A` / `#C9A84C` tokens with a curtain preloader, `ScrollTrigger` reveals, and interactive dish/lightbox modals. |
| **Menu pages that lack dish context:** Plain text menus rarely communicate ingredients, plating visuals, or culinary narrative without forcing full page reloads. | **In-memory category filtering & split-pane modal:** Switches seamlessly across 3 courses (`12` dishes total) and opens a blurred split-pane modal showing dish photography, chef's notes, and ingredients without navigation. |
| **Desktop effects breaking mobile usability:** Custom pointers and multi-column grids frequently obscure touch targets or overflow narrow viewports. | **Breakpoint & pointer adaptation:** Disables custom cursor layers automatically under `max-width: 768px` and `@media (pointer: coarse)` while collapsing grids across `1024px`, `900px`, `768px`, and `480px` breakpoints. |

---

## How It Works

1. **Initial Load & Preloader Lock (`#pageLoader`)**
   When the page begins loading, `<script>` sets `document.body.style.overflow = 'hidden'` so visitors cannot scroll past the opening viewport. `#pageLoader` overlays the screen with stroked `NOIR` lettering while `loaderAnim` loops `.loader-logo-overlay` width from `0%` to `100%` (`1.2s`, `power1.inOut`, yoyo repeat).
2. **Hero Entry Choreography (`window.load`)**
   Once page assets finish loading, `loaderAnim` is stopped, the gold lettering fills to `100%` over `0.8s`, and `#pageLoader` slides upward off-screen (`yPercent: -100`, `1.2s`, `power4.inOut`). Body scroll is restored, `#pageLoader` is hidden, and hero elements (`.hero-eyebrow`, staggered `.hero-title-line`, `.hero-subtitle`, `.hero-cta`) animate into view alongside `60` procedurally generated `#particles` nodes and two `30%`-height vertical gold accent hairlines (`#hll`, `#hlr`).
3. **Dual-Layer Pointer Tracking (`#cursor`, `#cursor-ring`)**
   On non-touch desktop viewports (`> 768px`, non-coarse pointer), native pointer rendering is suppressed (`cursor: none`). `mousemove` updates the `12px` gold dot (`#cursor`) via GSAP (`duration: 0.1`), while `animateRing()` interpolates the `40px` ring (`#cursor-ring`) via `requestAnimationFrame` (`0.12` easing factor). Hovering links, buttons, menu items, experience cards, gallery tiles, modal close controls, or the WhatsApp button contracts `#cursor` to `6px` and expands `#cursor-ring` to `60px`.
4. **Sticky Navigation & Scroll Reveals**
   Scrolling past `80px` toggles `.nav-scrolled` on `#navbar`, deepening the backdrop blur (`25px` / `20px`) and revealing a gold hairline bottom border. `GSAP ScrollTrigger` fades and translates `.reveal` containers once their top reaches `85%` of the viewport (`once: true`), and staggers `.gallery-item` entrance (`0.1s` per tile).
5. **Dynamic Course Tabs & Dish Preview Modal (`#menu`, `#menuModal`)**
   On initialization, `renderMenu('starters')` populates `#menuGrid` from `menuData`. Clicking `.menu-tab` buttons runs `switchTab(btn, cat)` to swap active styling and re-render `4` dishes per course (`80ms` stagger). Clicking any `.menu-item` executes `openMenuModal(item)`, hydrating the split-pane modal with the dish photo, title, `PKR` showcase price, summary, chef's notes, and ingredients while locking background scroll.
6. **Atmosphere Gallery & Lightbox (`#gallery`, `#lightbox`)**
   The 6-tile gallery renders photographs in high-contrast monochrome (`grayscale(100%) contrast(1.2)`) beneath a `40%` dark overlay, smoothly transitioning to full color and `scale(1.05)` on hover. Clicking a tile calls `openLightbox(index)`, opening a full-screen blurred viewer with circular Previous/Next slide transitions (`showPrevImage`, `showNextImage`) and backdrop click-to-close behavior.
7. **Reservation Callout & Direct Messaging (`#reservation`, `.whatsapp-btn`)**
   At the base of the page, `#reservation` presents an email reservation prompt alongside showcase booking notes and footer hours/location columns, paired with a fixed bottom-right WhatsApp deep-link button (`.whatsapp-btn`) opening in a new tab.

---

## Features

### Visual Identity & Design System
- **Obsidian & Gold Token Palette:** Centralized `:root` CSS variables (`--dark: #0A0A0A`, `--dark2: #111111`, `--dark3: #1A1A1A`, `--gold: #C9A84C`, `--gold-light: #E8D5A3`, `--cream: #F5F0E8`, `--text-muted: #888`).
- **Editorial Typographic Hierarchy:** Pairs `Playfair Display` (serif display headings and italic gold accents), `Cormorant Garamond` (editorial body copy), and `Montserrat` (wide-tracked uppercase navigation, labels, and CTAs).
- **Custom Scrollbar & Browser Chrome:** Styled `8px` webkit scrollbar and thin Firefox scrollbar using `--gold` and `--dark`, matched with `<meta name="theme-color" content="#0A0A0A">` and translucent mobile status bar metadata.

### Motion, Preloader & Pointer Choreography
- **Curtain Preloader (`#pageLoader`):** Full-screen reveal sequence synchronized to `window.load` so hero typography animates only after initial page readiness.
- **Ambient Hero Starfield (`#particles`):** 60 dynamically positioned gold micro-particles (`1px` to `3px`) with randomized opacity (`0.1` to `0.7`) and duration (`2s` to `5s`) yoyo tweens, framed by radial lighting and animated vertical border lines.
- **Smooth-Lagging Custom Cursor:** Dual-element cursor (`#cursor` + `#cursor-ring`) with hover state transitions, disabled automatically on mobile (`<= 768px`) and touch screens (`@media (pointer: coarse)`).
- **Continuous CSS Marquee:** Infinite `20s` horizontal ticker highlighting showcase offerings (`Fine Dining`, `Private Events`, `Chef's Table`, `Award Winning`, `Seasonal Menu`, `Reserve Tonight`).

### Interactive Menu & Dish Detail Modal
- **Three-Course Category Switcher:** Filters 12 dishes cleanly across `Starters`, `Mains`, and `Desserts` tabs (`4` items per category) with staggered card entry animations.
- **Split-Pane Dish Preview Modal (`#menuModal`):** Clicking any dish opens a full-screen overlay featuring a scaled photograph pane on the left (stacked vertically on `<= 900px` viewports) and staggered culinary copy (`Noir Signature` eyebrow, title, `PKR` showcase price, description, `Chef's Notes`, and `Ingredients`) on the right.

### Atmosphere Gallery & Lightbox
- **6-Tile Photography Grid:** Combines 5 remote Unsplash photographs and 1 local asset ([`mocktail.png`](mocktail.png)) with hover zoom and grayscale-to-color transitions.
- **Full-Screen Lightbox (`#lightbox`):** Supports circular Previous/Next navigation with directional slide tweens, close button rotation hover state, backdrop click dismissal, and `body` scroll locking.

### Editorial Sections & Contact Surfaces
- **Fixed Translucent Navbar (`#navbar`):** Glassmorphic header (`backdrop-filter: blur(10px)`) with animated gold underline links (`Story`, `Menu`, `Gallery`, `Experience`, `Reserve`) and `Reserve a Table` button.
- **Our Story (`#about`):** 2-column showcase narrative with showcase metric counters (`12`, `7`, `40k+`), locally hosted photography ([`ourstory_new.png`](ourstory_new.png)), offset gold framing border, and vertical `2018` watermark.
- **The Noir Experience (`#experience`):** 3 numbered pillar cards (`01 The Chef's Vision`, `02 The Ambiance`, `03 Private Dining`) with animated vertical gold edge indicators on hover.
- **Reservation Prompt, Multi-Column Footer & WhatsApp Button:** Includes a showcase email input + `Reserve` CTA (`#reservation`), 4-column footer (`Brand`, `Navigate`, `Hours`, `Find Us`) with showcase contact placeholders, and a fixed `.whatsapp-btn` quick link.

---

## Architecture

NOIR follows a single-document layered client architecture with zero runtime build dependencies:

```mermaid
flowchart TD
    subgraph External["External CDNs & Outbound Links"]
        GF["Google Fonts CSS2\n(Playfair Display, Cormorant Garamond, Montserrat)"]
        GSAP["cdnjs.cloudflare.com\n(GSAP 3.12.5 + ScrollTrigger 3.12.5)"]
        UN["Unsplash CDN\n(Gallery & Dish Images)"]
        WA["WhatsApp Deep Link\n(wa.me placeholder target)"]
    end

    subgraph Local["Local Repository Assets"]
        IMG1["ourstory_new.png\n(About Story Frame)"]
        IMG2["mocktail.png\n(Gallery Tile #5)"]
        HTML["index.html\n(2,184 lines: CSS + DOM + JS)"]
    end

    subgraph Runtime["Browser Execution Layer inside index.html"]
        CSS["CSS3 Design System\n(:root tokens, Grid/Flex, 5 Media Queries)"]
        DOM["Semantic Page Sections\n(#pageLoader, #navbar, #home, .marquee-section,\n#about, #menu, #gallery, #experience, #reservation, footer)"]
        OVL["Interactive Overlay Containers\n(#menuModal, #lightbox)"]
        JS["Vanilla JS + GSAP Controllers\n(load timeline, RAF cursor loop,\nScrollTrigger reveals, menuData renderer,\nmodal & lightbox state)"]
    end

    GF --> HTML
    GSAP --> HTML
    UN --> HTML
    IMG1 --> HTML
    IMG2 --> HTML

    CSS --> DOM
    CSS --> OVL
    JS --> DOM
    JS --> OVL
    DOM -.->|"WhatsApp CTA"| WA
```

### CSS Design Tokens & Responsive Breakpoints

| Layer | Verified Implementation in `index.html` |
| :--- | :--- |
| **Palette Tokens** | `--dark: #0A0A0A`, `--dark2: #111111`, `--dark3: #1A1A1A`, `--gold: #C9A84C`, `--gold-light: #E8D5A3`, `--cream: #F5F0E8`, `--text-muted: #888` |
| **Font Families** | `--font-display: 'Playfair Display', serif`, `--font-body: 'Cormorant Garamond', serif`, `--font-sans: 'Montserrat', sans-serif` |
| **Breakpoints** | `<= 1024px` (tablet nav/footer 2-col), `<= 900px` (1-col about/menu/experience & vertical dish modal), `<= 768px` (mobile typography, disabled custom cursor, 2-col gallery, 1-col footer), `<= 480px` (1-col gallery), `(pointer: coarse)` (native touch cursor restored) |

---

## Tech Stack

No `package.json` or dependency lockfile is used in this repository; versions below reflect the exact CDN URLs and browser platform standards declared in [`index.html`](index.html).

| Category | Technology | Version / Spec | Source in Repository |
| :--- | :--- | :--- | :--- |
| **Markup** | HTML5 | Standard | [`index.html`](index.html) (`<!DOCTYPE html>`) |
| **Styling** | CSS3 (Custom Properties, Grid, Flexbox, `backdrop-filter`, Keyframes) | Standard | [`index.html`](index.html) (`<style>`) |
| **Scripting** | Vanilla JavaScript (ES6+, DOM APIs, `requestAnimationFrame`) | Browser Native | [`index.html`](index.html) (`<script>`) |
| **Animation Engine** | GSAP (`gsap.min.js`) | `3.12.5` | `cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js` |
| **Scroll Choreography** | GSAP ScrollTrigger (`ScrollTrigger.min.js`) | `3.12.5` | `cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/ScrollTrigger.min.js` |
| **Typography** | Google Fonts (`Playfair Display`, `Cormorant Garamond`, `Montserrat`) | CSS2 API | `fonts.googleapis.com` `<link>` in [`index.html`](index.html) |
| **Remote Photography** | Unsplash CDN (`q=80&w=2070` / `w=2090`) | HTTPS static image URLs | `#gallery` and `menuData` in [`index.html`](index.html) |
| **Hosting** | Vercel (static root deployment) | Live Production | `https://noir-fine-dining.vercel.app` |

---

## Repository Structure

```text
noir-fine-dining/
├── index.html          # Complete single-page application (2,184 lines, 75,641 bytes):
│                       #   - <head>: meta tags, Google Fonts, GSAP 3.12.5 + ScrollTrigger
│                       #   - <style>: design tokens, layout, components, overlays, 5 media rules
│                       #   - <body>: preloader, cursor, nav, hero, marquee, about, menu, gallery,
│                       #             lightbox, menu modal, experience, reservation, footer, WhatsApp CTA
│                       #   - <script>: menuData (12 items), render/modal/lightbox/cursor/scroll logic
├── mocktail.png        # Local showcase photograph (66,498 bytes) rendered as Gallery item #5
├── ourstory_new.png    # Local dining interior photograph (78,382 bytes) rendered in #about
└── README.md           # Project documentation
```

---

## API & External Surface

**No backend API routes, REST/GraphQL endpoints, or serverless functions exist in this repository.**

All catalog data is embedded statically client-side in `menuData`, and all navigation beyond section anchors points either to static third-party CDNs or placeholder outbound targets:

| Surface | Type | Target / Behavior | Notes |
| :--- | :--- | :--- | :--- |
| **`menuData`** | Client-side JS literal | `starters`, `mains`, `desserts` (`4` items each) | Embedded directly inside `<script>` in [`index.html`](index.html) |
| **Google Fonts** | Outbound `GET` CSS/Font | `fonts.googleapis.com` | Loaded at startup in `<head>` |
| **GSAP & ScrollTrigger** | Outbound `GET` JS | `cdnjs.cloudflare.com` (`3.12.5`) | Required for preloader dismiss, cursor, reveal, and overlay animations |
| **Unsplash Images** | Outbound `GET` JPEG | `images.unsplash.com` | Powers 5 of 6 gallery items and all 12 dish modal images |
| **WhatsApp Quick Action** | Outbound Hyperlink | `https://wa.me/...` (`target="_blank"`) | Uses a placeholder phone number (`...000000000`) |
| **Reservation Form (`.res-form`)** | Static UI Controls | Email `<input>` + `Reserve` `<button>` | No `<form>` action or JS submit handler attached in [`index.html`](index.html) |
| **Footer Social Links** | Placeholder Anchors | `href="#"` (`Instagram`, `Facebook`, `OpenTable`, `TripAdvisor`) | Visual showcase navigation only |

---

## Data Flow

```text
[menuData Object (3 courses x 4 dishes)]
       │
       ├──▶ Initial Call: renderMenu('starters')
       │         │
       ▼         ▼
[User Clicks .menu-tab] ──▶ switchTab(btn, cat) ──▶ renderMenu(cat)
                                                          │
                                                          ▼
                                             Injects 4 .menu-item cards into #menuGrid
                                             with staggered GSAP opacity/y reveal
                                                          │
                                                          ▼
[User Clicks .menu-item] ──▶ openMenuModal(item) ──▶ Hydrates #menuModal DOM fields
                                                     Locks body scroll + plays GSAP stagger
```

1. **Menu State (`menuData` -> `#menuGrid` -> `#menuModal`):** Each dish object (`{ name, price, desc, img, chefNote, ingredients }`) is mapped to a `.menu-item` node inside `renderMenu(cat)`. Clicking a card passes its closure-bound `item` reference directly into `openMenuModal(item)`, avoiding extra DOM `data-*` serialization or re-fetching. Closing the modal animates opacity to `0` and resets container and typography transforms via `gsap.set`.
2. **Gallery State (`#gallery` -> `images[]` -> `#lightbox`):** On load, `Array.from(galleryItems).map(item => item.querySelector('img').src)` builds an ordered array of the 6 gallery image URLs. `openLightbox(index)` sets `currentImageIndex` and assigns `lightboxImg.src`. `showPrevImage` and `showNextImage` compute cyclic indices via `(currentImageIndex ± 1 + images.length) % images.length`.
3. **Pointer & Scroll Streams:** A `mousemove` listener updates target coordinates `(mx, my)` while an uninterrupted `requestAnimationFrame(animateRing)` loop eases `(rx, ry)` by `0.12` per frame. Independently, `window` scroll events toggle `.nav-scrolled` at `scrollY > 80`, and `ScrollTrigger` observes `.reveal` elements and `.gallery-grid`.

---

## Getting Started

Because NOIR has no build toolchain, package manager (`package.json`), or compiled bundle, no dependency installation step is required.

### Prerequisites

- A modern web browser supporting ES6+, CSS Grid, CSS Custom Properties, and `backdrop-filter`.
- Active internet access during viewing to fetch `Playfair Display`, `Cormorant Garamond`, `Montserrat`, `GSAP 3.12.5`, `ScrollTrigger 3.12.5`, and Unsplash photography from external CDNs.

### Option 1: Serve Locally Over HTTP (Recommended)

Serving the repository root via a static file server matches production path resolution (`ourstory_new.png`, `mocktail.png`) and standard browser origins:

```bash
# From the repository root (requires Python 3, or use any static file server)
python3 -m http.server 8080
```

Then open [http://localhost:8080](http://localhost:8080) in your browser.

### Option 2: Open Directly

Open [`index.html`](index.html) directly in a web browser (`file:///.../index.html`). All relative asset paths (`ourstory_new.png`, `mocktail.png`) resolve from the same directory, while CDN scripts and fonts load over HTTPS.

---

## Environment Variables

| Variable Name | Required | Description |
| :--- | :---: | :--- |
| *None* | No | NOIR is a static client-side HTML/CSS/JS site with no backend, build pipeline, `.env` file, or runtime configuration lookups. |

---

## Deployment

NOIR is deployed live as a static site on **Vercel** at [https://noir-fine-dining.vercel.app](https://noir-fine-dining.vercel.app).

- **Build configuration:** No `vercel.json` or custom build script exists in the repository; the root directory contains `index.html` and both local `.png` assets directly.
- **Static hosting requirements:** Any static web host (Vercel, Netlify, GitHub Pages, Cloudflare Pages, or Nginx) can deploy the repository root as-is with **no build command** and `.` as the publish/output directory.

---

## Security & Privacy

- **Zero First-Party Tracking or Storage:** [`index.html`](index.html) does not set cookies, use `localStorage` or `sessionStorage`, or load analytics/telemetry SDKs.
- **No Credentials or Backend Persistence:** No API keys, secrets, user accounts, or database connections exist in the repository; the email input in `#reservation` is a standalone UI element with no transmission logic.
- **Static DOM Interpolation Only:** `renderMenu()` builds `.menu-item` cards with `innerHTML` solely from the hardcoded `menuData` object literal; modal fields (`openMenuModal`) use `.textContent`, and no user-supplied input enters DOM HTML sinks.
- **Third-Party CDN Requests:** Loading the site issues standard browser `GET` requests to Google Fonts (`fonts.googleapis.com`), Cloudflare cdnjs (`cdnjs.cloudflare.com`), and Unsplash (`images.unsplash.com`), which receive standard client request headers (IP address, User-Agent).
- **Observed Hardening Gaps:**
  - The external GSAP and ScrollTrigger `<script>` tags from `cdnjs.cloudflare.com` currently omit Subresource Integrity (`integrity`) and `crossorigin` attributes.
  - The outbound WhatsApp anchor (`.whatsapp-btn`) uses `target="_blank"` without `rel="noopener noreferrer"`.

---

## Limitations

The following constraints are verified directly in [`index.html`](index.html):

1. **Reservation Form Is UI-Only:** The `#reservation` section provides an email `<input>` and `Reserve` `<button>`, but no form submission listener, validation feedback, or booking backend is wired to process inquiries. Footer social links use `#` anchors, and contact numbers/metrics are showcase placeholders.
2. **Hard Runtime Dependency on GSAP CDN:** `#pageLoader` locks body scroll (`overflow: hidden`) and `.hero-eyebrow`, `.hero-title-line`, `.hero-subtitle`, `.hero-cta`, and `.reveal` elements start at `opacity: 0`. If `cdnjs.cloudflare.com` is unreachable or blocked, GSAP animations will not run to reveal the page or unlock scroll.
3. **Accessibility & Keyboard Interaction Gaps:**
   - `#menuModal` and `#lightbox` do not expose `role="dialog"` / `aria-modal="true"`, trap keyboard focus, or listen for `Escape`, `ArrowLeft`, or `ArrowRight` keys.
   - Clickable `.menu-item` cards and `.gallery-item` containers are `<div>` elements without `role="button"`, `tabindex="0"`, or keyboard activation listeners.
   - Animation timelines do not check `@media (prefers-reduced-motion: reduce)`.
4. **Monolithic Single-File Structure & Minor Code Redundancies:** CSS, HTML, `menuData`, and JavaScript are combined inside a single 2,184-line [`index.html`](index.html) without modular splitting, automated tests, or linting. Additionally, `.nav-scrolled` and `gsap.registerPlugin(ScrollTrigger)` are declared twice in [`index.html`](index.html), and the `max-width: 900px` media rule applies `flex-direction: column` to `footer` without `display: flex`.
5. **No Repository License File:** No `LICENSE` file is included in the repository root.

---

## Roadmap

All items below are **Planned** and not present in the current codebase:

- **Planned:** Connect the `#reservation` input and `Reserve` CTA to a serverless booking handler or reservation webhook with client-side validation and confirmation feedback.
- **Planned:** Add full keyboard and screen-reader accessibility (`Escape` and arrow-key handlers, focus management, ARIA dialog attributes, semantic `<button>` triggers, and `prefers-reduced-motion` support).
- **Planned:** Add Subresource Integrity (`integrity`) attributes to GSAP CDN scripts and include a fallback timeout / `<noscript>` rule so page content remains accessible if GSAP fails to load.
- **Planned:** Add `rel="noopener noreferrer"` to external `target="_blank"` links and clean up duplicate `.nav-scrolled` / `ScrollTrigger` registrations in [`index.html`](index.html).
- **Planned:** Add an explicit `LICENSE` file to the repository root.

---

## Contributing, License & Author

### Contributing

Contributions that refine visual polish, accessibility, or responsive behavior while preserving the zero-build static footprint are welcome:

1. Fork the repository and create a topic branch for your change.
2. Keep edits scoped cleanly inside [`index.html`](index.html) (or accompanying static assets) without introducing unnecessary build dependencies unless discussed first.
3. Manually verify layout, preloader transition, menu tab filtering, dish modal, lightbox navigation, and custom cursor suppression across desktop (`> 1024px`) and mobile (`<= 768px`) viewports.
4. Submit a pull request describing what changed and why.

### License

No `LICENSE` file is currently present in this repository. The footer of [`index.html`](index.html) displays the showcase notice `© 2025 Noir Fine Dining. All rights reserved.` Contact the author for licensing or reuse permissions.

### Author

**Aariz Mehdi**
- Portfolio: [https://aarizm.dev](https://aarizm.dev)
- Live Showcase: [https://noir-fine-dining.vercel.app](https://noir-fine-dining.vercel.app)
