# Handoff: Chargeback Dispute — Marketing Website

## Overview
Chargeback Dispute is an AI-powered chargeback/dispute management SaaS for Shopify merchants. It detects disputes the moment they're filed, auto-collects order evidence, drafts an AI rebuttal (Claude), and submits it to the payment processor before the deadline. It is positioned as **a product of Turnaround Commerce** (a Shopify Plus agency).

This package documents the **marketing website**: a premium, animated, "luxury fintech" multi-page site with a navy/red-orange palette, glass surfaces, gold hairline accents, and 3D/parallax motion.

---

## About the Design Files
The files in this bundle are **design references created in HTML** — a working prototype showing the intended look, copy, and behavior. **They are not production code to copy verbatim.**

The task is to **recreate these designs in your target codebase's environment** (e.g. Next.js/React, Astro, Vue, plain HTML, etc.) using its established component patterns, styling solution, and conventions. If no codebase exists yet, choose the most appropriate framework — for a marketing site, a static-first framework like **Astro or Next.js (with the App Router)** is a good fit since the site is content/SEO-driven with light interactivity.

The prototype is a single-file app: all CSS is in one `<style>` block and all JS (routing + page templates + animations) is in one `<script>` block in `index.html`. In a real codebase you should **decompose** this into:
- A shared layout (nav + footer)
- One route/page per section (`/`, `/how-it-works`, `/features`, `/pricing`, `/integrations`, `/about`, `/careers`, `/privacy`, `/terms`)
- Reusable components (Button, StatusPill, Card, etc.)
- A small set of animation primitives (scroll-reveal, count-up, tilt)

---

## Fidelity
**High-fidelity (hifi).** Final colors, typography, spacing, copy, and interactions are all specified. Recreate the UI pixel-accurately using your codebase's libraries and patterns. Exact hex values, font sizes, and animation timings are given below and are also visible in the HTML/CSS source.

---

## Tech & Architecture of the Prototype (for reference)
- **Routing:** hash-based SPA. A `pages` object maps a route name → a function returning an HTML string. `render(route)` injects it into `#app`. Links use `data-nav="<route>"`; in-page anchors use `data-scroll="<id>"` (smooth-scroll handler, avoids clobbering the hash router). **Replace this with your framework's real router** — each `pages.*` function becomes a page/route.
- **Fonts:** Google Fonts — **Sora** (display/headings, weights 400–800) and **DM Sans** (body, weights 400–700). `--display: 'Sora'`, `--body: 'DM Sans'`.
- **No build step, no dependencies** other than the Google Fonts CDN link.
- **Two files:**
  - `index.html` — the live site.
  - `index-print.html` — a print/PDF variant: it renders **all** pages stacked (one per printed sheet), freezes every animation to its end state, hides nav/scrollbar, and auto-calls `window.print()`. You generally do **not** need to port this; modern frameworks can produce print/PDF differently. It's included for completeness.

---

## Design Tokens

### Colors (exact)
| Token | Hex | Usage |
|---|---|---|
| `--navy` | `#0F1F3D` | Primary brand. Navbar, hero, footer, CTA banner backgrounds, headings |
| `--navy-2` | `#0A1730` | Darker navy for gradient ends |
| `--orange` | `#E8360D` | Primary CTA buttons ONLY, accents, alert energy |
| `--green` | `#00C48C` | Success: win rate, recovered revenue, "Won"/"Connected" states |
| `--gold` | `#C7A56A` | Luxury hairline accents, eyebrows, dividers |
| `--gold-2` | `#E7D2A2` | Lighter gold for gradients/highlights |
| `--bg` | `#F4F6FA` | Page background (soft off-white) |
| `--surface` | `#FFFFFF` | Cards / surfaces |
| `--border` | `#E2E8F0` | Borders, dividers |
| `--text` | `#1A2B4A` | Body text (dark navy, not pure black) |
| `--muted` | `#6B7A99` | Muted labels, secondary text |
| `--amber` | `#F59E0B` | Pending status, SLA warnings |
| `--red` | `#EF4444` | Lost disputes, danger/high-risk |

**Usage rules (strict):**
- Navy for navbar, hero, footer, CTA banner.
- Red-orange for **primary CTA buttons only** (and small accents). Do not use it for body text or large fills.
- Green for success metrics and positive badges.
- Amber = pending pills; Red = lost/danger pills.
- Backgrounds stay light (`--bg` / white). Dark surfaces only for hero/navbar/footer/CTA banner.
- Gold is a thin luxury accent (hairline borders, eyebrow rules) — never a large fill.

### Gradients (luxury treatment)
- Navy surfaces: `linear-gradient(158deg, #0A1730, #0F1F3D)` (sometimes 3-stop with `#0B1A36`).
- Primary button: `linear-gradient(180deg, #F4592F 0%, #E8360D 55%, #C72C09 100%)`.
- Gold hairline ring on cards (hover): a `conic`/`linear-gradient` border via mask (see Components → Card).
- Page background has subtle radial glows: gold top-left, green top-right, over a vertical `#ECEFF5 → #F4F6FA` gradient.

### Typography scale
- **Display font:** Sora. **Body font:** DM Sans.
- Headings: `font-weight: 700–800`, `line-height: 1.06–1.12`, `letter-spacing: -0.02em`.
- `h1` (page hero): `clamp(32px, 4.6vw, 56px)`, weight 800.
- `h2` (section head): `clamp(30px, 4vw, 44px)`, weight 800.
- Section "eyebrow" label: Sora, 13px, weight 600, `letter-spacing: 0.12em`, uppercase, color `--gold`, with flanking gold hairline rules (`::before`/`::after` 28px × 1px lines).
- Body: 16px base, `line-height: 1.6`. Lead text 18–19px, color `--muted`.
- Min body size on light surfaces ~14px; never smaller than 12px.
- Use `text-wrap: pretty` on paragraphs.

### Spacing & radius
- Container: `max-width: 1180px`, side padding 24px (`.wrap`).
- Section vertical padding: 96px desktop / 64px mobile.
- Card radius: 14px; larger surfaces 18–20px; pills 999px; buttons 11px.
- Button padding: 13px 22px (default), 16px 28px (large).

### Shadows (layered "luxury" depth)
- `--shadow-sm`: `0 1px 2px rgba(15,31,61,.06), 0 1px 3px rgba(15,31,61,.10)`
- `--shadow-md`: `0 4px 6px rgba(15,31,61,.05), 0 10px 24px rgba(15,31,61,.08)`
- `--shadow-lg`: `0 12px 24px rgba(15,31,61,.10), 0 24px 48px rgba(15,31,61,.12)`
- Glass cards add an inner top highlight: `0 1px 0 rgba(255,255,255,.9) inset` plus a deep ambient drop (`0 22px 44px -22px rgba(15,31,61,.30)`).

---

## Global Components

### Button (`.btn`)
- Sora, weight 600, 15px (large: 16px), radius 11px, `display: inline-flex; gap: 9px`.
- **Primary** (`.btn-primary`): orange gradient fill, white text, glow shadow `0 12px 24px -8px rgba(232,54,13,.55)` + inner sheen. On hover lifts `translateY(-2px)`. Has an animated diagonal **sheen sweep** (`::after`, ~4.5s loop) and is **magnetic** (translates toward cursor up to ~9px on the homepage).
- **Ghost** (`.btn-ghost`): white→`#f5f7fb` gradient, `--border` border, navy text.
- **Ghost light** (`.btn-ghost-light`): translucent white on dark backgrounds (for hero/CTA on navy).
- Active state: `translateY(1px)`.

### Status pill (`.pill`)
- Rounded 999px, 13px Sora-ish weight 600, with a leading 8px colored dot.
- Won = green bg `rgba(0,196,140,.12)` / text `#03996e`; Pending = amber; Lost = red. Same pattern for "Connected" (green) vs "Coming Soon" (grey `#eef1f6`).

### Card (`.card`) — glass + gold ring
- Background `linear-gradient(180deg, rgba(255,255,255,.94), rgba(255,255,255,.80))`, `backdrop-filter: blur(10px)`, 1px translucent white border, `--shadow` stack with inner highlight.
- On hover: lifts `translateY(-4px)`, deeper shadow, and a **gold gradient hairline ring** fades in (implemented as `::after` with `padding:1px` + gradient background + `mask` composite `xor`).
- Cards also do a subtle **3D tilt** toward the cursor (`perspective(820px) rotateY/rotateX` up to ~5°) on the homepage and inner pages.

### Icon boxes
- 48px square, radius 12px, embossed (inner highlight + soft drop). Icon SVGs are 24px, `stroke: currentColor`, stroke-width 2. Color varies by context (orange tint for problems, navy tint for features, green for success).

---

## Screens / Views

> All pages share the **sticky navbar** (top) and **footer** (bottom). Each page's main content is described below. Routes in parentheses.

### Sticky Navbar (all pages)
- Height 70px, sticky top, `background: linear-gradient(180deg, rgba(10,23,48,.97), rgba(10,23,48,.86))`, `backdrop-filter: blur(12px)`, 1px gold-tinted bottom border.
- **Left:** logo = a 26px shield SVG (orange fill, white check) + wordmark "Chargeback Dispute" (Sora 700, 19px, white).
- **Center:** nav links — How It Works, Features, Pricing, Integrations. DM-Sans-ish 14.5px, weight 500, `rgba(255,255,255,.78)`; hover/active add a translucent white pill background.
- **Right:** primary CTA button "Install on Shopify" (orange, with a paper-plane SVG). Plus a hamburger button shown only ≤680px.
- **Mobile (≤680px):** nav links + right CTA hide; hamburger toggles a full-width navy dropdown (`.mobile-menu`) with the links + CTA. Hamburger animates to an X.

### Footer (all pages)
- Navy gradient background, gold-tinted top border, 64px top padding.
- 4-column grid (`1.6fr 1fr 1fr 1fr`): 
  1. **Brand** — logo + short description + a **"A product of / Turnaround Commerce"** badge card (links to About). 
  2. **Product** — How It Works, Features, Pricing, Integrations. 
  3. **Company** — About, Careers, Turnaround Commerce, Contact (mailto). 
  4. **Legal** — Privacy, Terms, Security, DPA.
- Bottom bar: "© 2026 Chargeback Dispute — a product of Turnaround Commerce. All rights reserved." + Privacy/Terms/Status links.
- Collapses to 2 columns ≤920px, 1 column ≤680px.

---

### 1. Homepage (`/`)
Sections in order:

1. **Hero** (navy). Two-column grid (`1.05fr .95fr`), 88px vertical padding.
   - Left: a pill **badge** ("Now fighting disputes for 2,400+ Shopify stores" — the number **counts up**), `h1` headline "Stop Losing Money to Chargebacks. **Chargeback Dispute Fights Back** — Automatically." (the bracketed phrase is green gradient text), a `--muted`-on-navy sub-paragraph, two CTAs (primary "Install on Shopify" + ghost-light "See how it works"), and a **metrics row**: 82% win rate / $2.1M+ recovered / <60s to respond (all **count up** on load).
   - Right: **dashboard mockup** (see "Hero dashboard mockup" below).
   - Background: two large drifting radial glows (green top-right, orange bottom-left), plus 4 **floating parallax orbs** (`.orb`, move with cursor by depth factor). Hidden ≤680px.
   - Collapses to single column ≤920px.

2. **Social proof marquee** (`.proof`, white). Centered label "Works with the processors you already use" + an infinite horizontal **marquee** of processor wordmarks (Stripe, PayPal, Razorpay, Shopify Payments, Verifi, Ethoca), masked-faded at both edges, pauses on hover.

3. **The Problem** (`.problem`, `--bg`). Section head (eyebrow "The Problem", h2 "Chargebacks are costing you more than just money"). 3-card grid; **each card has an animated micro-illustration**:
   - *A 30-day deadline clock* — a `conic-gradient` ring that **depletes** while a clock hand sweeps (4s loop).
   - *You're right — but you lose anyway* — a document with a red **"REJECTED" stamp** that slams in on a loop (3.4s).
   - *You pay three times over* — three gold **coins that drain away** and refill, staggered.
   - Copy (exact):
     - "Every dispute requires gathering evidence within a strict 30-day deadline — miss it and the case closes against you automatically."
     - "Most merchants lose not because they're wrong, but because of the wrong format, missing evidence, or a missed deadline."
     - "Each lost chargeback costs you the sale, the product you shipped, and a $15–$100 dispute fee on top."

4. **How It Works** (`.how`, white). Eyebrow "How It Works", h2 "Three steps. Zero manual work." Then the **animated flow pipeline** (see "Flow pipeline" below): Detect → Collect → Respond.
   - Step copy (exact):
     - **Detect:** "We monitor Stripe, PayPal, Razorpay & Shopify Payments in real time and catch every dispute the second it's filed."
     - **Collect:** "Order details, shipping proof, IP, AVS/CVV and customer history — all pulled automatically into one case file."
     - **Respond:** "Claude AI writes a tailored rebuttal and submits it to your processor before the deadline — formatted exactly how they want it."

5. **Features** (`.features`, `--bg`). Eyebrow "Features", h2 "Everything you need to win disputes". 3×2 card grid (6 cards). **Each card animates:** floating glowing icon (staggered bob), the icon SVG **draws itself in** (stroke-dashoffset) on scroll-reveal, and a **rotating spotlight border** (orange→gold conic) sweeps the card edge on hover with the icon popping/rotating. Cards: Dispute Management, Pre-Dispute Alerts, Fraud Shield, Multi-Gateway, Analytics, SMS Notifications (copy in the source `FEATURES` array).

6. **Pricing** (`.pricing`, white). Eyebrow + h2 "Start free. Scale as you grow." 3 tier cards; **Growth is highlighted** (orange 2px border, "Most popular" tag, scaled 1.03, gentle float animation). Prices count up. See "Pricing cards" below.

7. **Final CTA banner** (`.cta-banner`, navy). Centered h2 "Every chargeback you ignore is revenue you gave away.", sub, primary + ghost-light CTAs. Drifting radial glows.

#### Hero dashboard mockup
A white rounded card (radius 18–20px) sitting on a **3D tilt stage** (`rotateY(-9deg) rotateX(4deg)` at rest; follows cursor on hover via JS). Structure:
- **Top bar:** shield icon + "Dispute Dashboard" title; "Last 30 days ▾" filter chip.
- **3 stat tiles** (grid, 1px gridlines): Total Disputes **248**, Win Rate **82%** (green), Recovered **$48,200** (green) — all count up. Each has an "▲ …" green trend line.
- **Mini dispute table** (3 rows): order id + small reason text on the left, amount, and a status pill on the right.
  - `#SH-10428 · Visa · Product not received` — $129.00 — **Won** (green)
  - `#SH-10431 · Mastercard · Fraudulent` — $84.50 — **Pending** (amber)
  - `#SH-10435 · Amex · Duplicate charge` — $249.00 — **Lost** (red)
- **Footer strip:** "Auto-responded · 18 of 22 open" + a progress bar (~82% green fill).
- **3 floating glass chips** at depth around the card (translateZ + gentle bob): "+$129.00 / Dispute won & recovered", "82% win rate / Last 30 days", "Auto-defended / No manual work". Hidden on mobile.

---

### 2. How It Works (`/how-it-works`)
- **Page hero** (navy, centered): eyebrow "How It Works", h1 "Detect. Collect. Respond.", sub.
- **Animated flow pipeline** again (Detect → Collect → Respond).
- **Three alternating feature rows** (`.frow`, 2-col, image side alternates) — each reveals from the side (copy slides from left, media from right) and the **media panel has its own animation**:
  - **1 — Detect every dispute, instantly.** Media: a **radar sonar pulse** around a shield core + a **live deadline countdown** ticking down by the second once on-screen ("29d 23:59:58"). Bullets: real-time webhooks across all four gateways; reason code captured automatically; deadline countdown started instantly.
  - **2 — Collect the evidence that wins.** Media: an evidence **checklist that checks itself off** item by item (springy green ticks). Bullets: order/fulfillment/shipping proof with tracking; IP, AVS & CVV match results; full customer order & communication history; reason-code rebuttal template selected.
  - **3 — Respond with an AI-written rebuttal.** Media: a **typing rebuttal** that types itself out with a blinking caret, then shows "Submitted automatically" pill. Bullets: tailored to reason code; formatted to each processor's requirements; submitted automatically or held for review.
- **Final CTA banner.**

#### Flow pipeline (shared, homepage + How It Works)
- 3 nodes in a row connected by a horizontal **gold track**; a glowing **orange packet** travels left→middle→right on a 4.2s loop.
- Each node: a 64px navy rounded-square icon tile (gold ring) that **lifts and emits an expanding ring** as the packet passes; a gold "Step 0X" label; an `h4` (Detect/Collect/Respond); a paragraph.
- Collapses to a single column ≤680px (track + packet hidden).

---

### 3. Features (`/features`)
- **Page hero** (navy): eyebrow "Features", h1 "A complete chargeback defense system", sub.
- **Animated bento grid** (`.bento`, 4-col, `grid-auto-rows: 198px`) — 6 cells of varying spans, each with its own live animation:
  - **Dispute Management** (2×2 large): header (icon + title + copy) over a **live dispute feed** with a green **scan band** sweeping the rows.
  - **Pre-Dispute Alerts** (1×1): a **bell that rings** with expanding alert rings.
  - **Fraud Shield** (1×1): a shield with a **scanning line** sweeping vertically.
  - **Multi-Gateway** (2×1): a central navy shield hub with **3 counter-rotating orbit rings** carrying S / P / R gateway chips.
  - **Analytics** (2×1): **bars that grow** from baseline (`--h` heights) when the cell reveals.
  - **SMS Notifications** (2×1): a navy **phone** with two incoming **SMS bubbles** that animate in on a loop ("🛡 Dispute #SH-10431 detected", "✅ Won — $129 recovered").
  - Cells reveal with a scale-up, lift with gold ring on hover. Reflows to 2-col ≤920px, 1-col ≤680px.
- **"Why it works" detail strip** (3 cards) on white.
- **Final CTA banner.**

---

### 4. Pricing (`/pricing`)
- **Page hero** (navy): eyebrow "Pricing", h1 "Pricing that pays for itself", sub.
- **3 pricing cards** + an FAQ detail strip (3 cards) + CTA banner.

#### Pricing cards (exact)
- **Free — $0/mo.** "For new stores testing the waters on dispute defense." Features: Up to 5 disputes/month; Core dispute management; Email alerts; Single gateway. CTA: "Start free" (ghost).
- **Growth — $49/mo. (HIGHLIGHTED, "Most popular").** "For growing stores that want disputes handled end to end." Features: Up to 50 disputes/month; Verifi/Ethoca pre-dispute alerts; Full analytics dashboard; SMS notifications; All gateway integrations. CTA: "Install on Shopify" (primary).
- **Pro — $149/mo.** "For high-volume merchants who can't afford to lose." Features: Unlimited disputes; Priority support; Expert escalation; Fraud Shield; All integrations. CTA: "Talk to sales" (ghost).
- Each feature row uses a green check SVG. Prices count up. Highlighted card has orange 2px border, "Most popular" tag pill, `scale(1.03)`, and a slow float animation.

---

### 5. Integrations (`/integrations`)
- **Page hero** (navy): eyebrow "Integrations", h1 "Connect once. Covered everywhere.", sub.
- **3-col card grid.** Each integration card: a 52px brand-colored square logo (initial letters), a status **badge** (green "Connected" or grey "Coming Soon"), name, description, and a bottom "connection method" line with a link/plug icon.
  - **Shopify Payments** (`#5E8E3E`, "S") — Connected — "Native, one-click connection — disputes sync the moment they're filed." — *OAuth · One-click install*
  - **Stripe** (`#635BFF`, "St") — Connected — "Full dispute + evidence API access for automatic detection and submission." — *API key · Webhooks*
  - **PayPal** (`#003087`, "P") — Connected — "Sync PayPal cases and respond to disputes without leaving Chargeback Dispute." — *OAuth · REST API*
  - **Razorpay** (`#0C2451`, "R") — Connected — "Real-time dispute monitoring for Indian merchants on Razorpay." — *API key · Webhooks*
  - **Cashfree** (`#6933FF`, "Cf") — Coming Soon — "Cashfree dispute sync is in active development — join the waitlist."
  - **Avenues** (`#1AA0E0`, "Av") — Coming Soon — "CCAvenue gateway support is on the roadmap for this quarter."
- **Final CTA banner.**

---

### 6. About (`/about`)
- **Page hero** (navy): eyebrow "About", h1 "Built by operators who live and breathe Shopify", sub stating it's **a product of Turnaround Commerce**.
- **Intro section** (`.about-intro`, 2-col `1.5fr 1fr`): left = "Our story / A product born inside an agency" narrative (3 paragraphs). Right = a **sticky navy "A product of / TurnaroundCommerce" card** (gold badge label, green "Commerce" line, description, link to turnaroundcommerce.com).
- **Stat band** (`.stat-band`, 4 cells, white, count up): 5,100+ Shopify sites launched · 150+ successful migrations · $50M+ GMV across portfolio · 100+ team members globally. (These are Turnaround Commerce's figures — keep or update per client.)
- **"What we believe" detail strip** (3 value cards).
- **Final CTA banner.**

> Note: content frames Chargeback Dispute as a product of Turnaround Commerce (a Shopify Plus agency). Keep that relationship intact when porting.

---

### 7. Careers (`/careers`)
- **Page hero** (navy): eyebrow "Careers", h1 "Help merchants keep what they earn", sub.
- **Culture/perks detail strip** (6 cards): remote-first global team; real ownership; grow with us; people-first culture; modern stack; backed by a proven agency.
- **Open roles list** (`.roles`): rows with role title + team pill (left), location pill (with pin icon) + type pill + "Apply" ghost button (right). 6 roles: Senior Full-Stack Engineer, AI/ML Engineer, Shopify App Developer, Product Designer, Merchant Success Manager, Growth Marketer. Apply buttons smooth-scroll to the CTA.
- **CTA banner** with `mailto:careers@chargebackdispute.com`.

---

### 8. Privacy Policy (`/privacy`)  &  9. Terms of Service (`/terms`)
Both use the **legal layout** (`.legal-section`): a navy page hero, then a 2-col grid (`230px 1fr`): a **sticky table-of-contents** (gold "On this page" label + anchor links that smooth-scroll, active-style border) and a white **content card** (`.legal-body`, radius 18px, shadow).
- `h2` section headers have a left gold→orange gradient bar and `scroll-margin-top: 94px`.
- Body paragraphs 15.5px; `.legal-list` items use a green dot bullet; `.legal-link` is orange with an underline.
- Each ends with a navy `.legal-cta` strip (heading + copy + primary CTA).
- TOC collapses to a wrapped pill row ≤860px; content card padding reduces.
- **Privacy** has 12 sections (Overview, Information we collect, Merchant store data, How we use information, AI & automated rebuttals, When we share data, Payment processors, Data retention, Security, Your rights, International transfers, Changes & contact).
- **Terms** has 12 numbered sections (Acceptance, The Service, Accounts, Plans & billing, Acceptable use, Merchant responsibilities, Third-party gateways, IP, Disclaimers, Limitation of liability, Termination, Governing law & contact). It names the operating entity "Chargeback Dispute, a product of Turnaround Commerce (operated by Navoris Consulting Pvt Ltd)."

> The legal copy uses placeholder emails (`privacy@`, `legal@`, `hello@`, `careers@chargebackdispute.com`) and example jurisdictions/figures. **Have counsel review and replace placeholders before launch.**

---

## Interactions & Behavior

### Animation primitives (port these as reusable utilities)
1. **Scroll-reveal** — IntersectionObserver adds `.in` when an element enters the viewport (threshold ~0.12, rootMargin bottom -7%). Variants: `.reveal` (fade + rise 22px), `.reveal-l` (slide from left), `.reveal-r` (slide from right + slight rotateY), `.reveal-scale` (scale 0.9→1). Grid children get a staggered `transition-delay` (i × 80ms), cleared after entrance. Transition ~0.65–0.8s `cubic-bezier(.2,.7,.2,1)`. **Safety net:** also reveal anything already in view on load/scroll (don't leave content stuck hidden if IO misfires).
2. **Count-up** — elements with `class="count"` and `data-to` (plus optional `data-dec`, `data-prefix`, `data-suffix`, `data-sep="1"` for thousands commas, `data-dur`). Animate 0→target with an ease-out cubic over ~1.4s when scrolled into view; **always write the final formatted value** at the end as a fallback.
3. **3D tilt** — on `.card`, `.price-card`, `.intg-card`, `.fr-media`: `mousemove` maps cursor to `perspective(820px) rotateY(±5deg) rotateX(±5deg) translateY(-6px)`; reset on `mouseleave`. The hero dashboard tilts more (`rotateY(-9+px·12) rotateX(4-py·10)`).
4. **Hero parallax** — orbs translate by `cursor × depth` (`data-depth` 0.6–2.2).
5. **Magnetic buttons** — primary/large buttons translate toward the cursor up to ~9px.
6. **Scroll progress bar** — a fixed 3px top bar (`#scrollbar`) scaleX = scroll fraction; gradient orange→gold→green.
7. **Page transition** — on route change, a `secIn` keyframe (rotateX 7°→0 + translateY) plays on the first section. **Transform-only** (no opacity) so content is never stuck invisible.
8. **Section micro-animations** — radar pulse, depleting clock ring, REJECTED stamp, draining coins, self-checking list, typing text, ringing bell, scanning shield, orbiting gateways, growing bars, SMS bubbles, marquee. Timings are in the CSS source.

### Navigation
- Top nav + footer links navigate between routes. Logo → home. "Install on Shopify" → pricing (placeholder; wire to your real Shopify App Store URL).
- In-page TOC/Apply links smooth-scroll to a target (`window.scrollTo` with computed offset of ~90px for the sticky nav). **Do not use `scrollIntoView`** in the SPA prototype (it can interfere) — keep using offset-based `scrollTo`.
- Mobile hamburger toggles the dropdown menu; closes on selection.

### Accessibility / motion
- **All animations are gated behind `@media (prefers-reduced-motion: no-preference)` or disabled under `reduce`** — reduced-motion users see the final/static state (counts show final value, lists pre-checked, text fully shown, no loops). Preserve this when porting.
- Hit targets ≥44px on mobile. Maintain color contrast (text on navy uses ≥`rgba(255,255,255,.72)`).

### Responsive breakpoints
- **920px:** hero → 1 col; problem/features/pricing/integrations/detail grids → 2 col; flow steps → 1 col; bento → 2 col; footer → 2 col; about-intro → 1 col (parent card un-stickies); stat band → 2 col.
- **680px:** nav links + nav CTA hide → hamburger; section padding 64px; most grids → 1 col; bento → 1 col; hero orbs + floating chips hidden; legal TOC becomes pill row (≤860px).

---

## State Management
The marketing site is largely **stateless** / presentational. The only runtime "state":
- **Current route** (replace hash routing with your framework's router).
- **Mobile menu open/closed** (boolean).
- **Animation "has-animated" flags** (so reveals/counts fire once) — usually handled by IntersectionObserver `unobserve` rather than explicit state.
- **Live deadline countdown** on the How It Works page — a per-second interval started when the element is visible.

No data fetching is required for the marketing site. The dashboard numbers are **static demo content**, not live data. If you later wire a real merchant dashboard that's a separate app.

---

## Assets
- **No external image files.** All graphics are inline SVG (shield logo, feature icons, dashboard glyphs) or pure CSS (orbs, glows, gradients, animated illustrations). Recreate icons with your icon library or keep the inline SVGs.
- **Fonts:** Google Fonts — Sora + DM Sans. In a real codebase prefer self-hosting (e.g. `next/font`) for performance and privacy.
- **Brand colors** are the Chargeback Dispute palette above (not Anthropic brand). The "Claude AI" reference in copy is a product feature mention only.
- Processor/brand names (Stripe, PayPal, Razorpay, Shopify Payments, Verifi, Ethoca, Cashfree, CCAvenue) are shown as **text wordmarks**, not official logos — swap in official logos only with proper brand permission.

---

## Files in this bundle
- `index.html` — the complete live marketing site (all 9 pages, all CSS + JS inline). **Primary reference.**
- `index-print.html` — print/PDF variant (all pages stacked, animations frozen, auto-print). Optional reference; you typically won't port this.

To preview: open `index.html` in any modern browser (needs internet only for Google Fonts). Click the nav to move between pages; scroll to trigger the animations.

---

## Suggested implementation order
1. Set up the project, fonts, and the **design tokens** (CSS variables / theme file).
2. Build the **layout** (navbar + footer) and the **Button / StatusPill / Card** primitives.
3. Build the **animation utilities** (scroll-reveal, count-up, tilt) as hooks/components.
4. Implement pages in order: Home → How It Works → Features → Pricing → Integrations → About → Careers → Privacy → Terms.
5. QA responsive breakpoints (920 / 680 / 860) and **reduced-motion** behavior.
6. Replace placeholders: Shopify App Store install URL, contact emails, legal entity details, and confirm the Turnaround Commerce stats/relationship copy.
