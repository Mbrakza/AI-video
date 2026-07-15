# Handoff: AI Video Generator — Landing Page

## Overview
Marketing landing page for "Reelframe," an AI video generation product targeting content creators, marketing teams, small businesses, and social media managers. Goal: communicate "generate high-quality AI video from text prompts in under 3 minutes" and drive signups.

## About the Design Files
The file in this bundle (`AI Video Generator Landing Page.dc.html`) is a **design reference built in HTML** — a working prototype showing intended look, layout, and interaction, not production code to copy verbatim. The task is to **recreate this design in the target codebase's existing environment** (React, Vue, Next.js, etc.) using its established component patterns, styling approach, and libraries. If no frontend framework exists yet in the target repo, choose the most appropriate one for a marketing site (e.g. Next.js + a CSS solution) and implement there.

Note: the HTML file uses a proprietary in-house templating syntax (custom tags like `<sc-for>`, `<sc-if>`, `{{ }}` bindings, a `<script type="text/x-dc">` logic block) — this is tooling specific to the design environment it was authored in, not a library available in your codebase. Treat it purely as markup/behavior reference; re-implement all logic (FAQ accordion, pricing toggle) natively.

## Fidelity
**High-fidelity.** Colors, typography, spacing, and copy are final-intent (though copy/company name "Reelframe" is placeholder and should be swapped for the real product name). Recreate pixel-perfectly using the target codebase's existing design system/libraries where one exists; otherwise implement the values below directly.

## Screens / Views
Single scrolling page, sections top to bottom:

1. **Nav** — sticky top bar, blurred translucent white background, bottom hairline border.
   - Left: 28×28px black rounded-square logo mark + "Reelframe" wordmark (700 weight, 18px).
   - Center: text nav links, 14.5px, color `oklch(38% 0.004 280)` — Features, Pricing, Templates, Reviews.
   - Right: "Log in" text link + solid black "Sign up free" pill button (11px/20px padding, 9px radius, white text, 600 weight 14.5px).

2. **Hero** — 2-column grid (1fr/1fr), 60px gap, max-width 1360px centered, ~110px/120px vertical padding.
   - Left column: small pill badge ("New: 4K generation now live" with green 6px dot) → H1 56px/700/-0.025em "Turn text into video. In under 3 minutes." (plain black, no gradient) → 18px subhead, muted grey, max-width 460px → button row (solid black primary "Generate free video", outlined secondary "▶ Watch demo") → star rating line "★★★★★ Trusted by 50,000+ creators" (stars in amber `oklch(55% 0.15 70)`).
   - Right column: rounded (20px) bordered video-preview panel, striped placeholder background (diagonal light-grey stripes), centered translucent white circular play button (70px), bottom-left monospace caption "video preview / product demo".

3. **Social proof bar** — centered, small uppercase monospace label "Trusted by teams at", row of 6 wordmark placeholders at 50% opacity.

4. **Features** — centered H2 "Everything you need to create" + subhead, 3-column grid of 6 cards in a single bordered/divided panel (1px hairline grid lines, 16px outer radius). Each cell: 40px rounded-square icon tile (light grey bg, black glyph), 17px/600 title, 14.5px muted description. Feature set: Text-to-video, AI voiceover, Brand kit, Fast rendering, Auto resize, Cloud library.

5. **How it works** — full-bleed light-grey rounded panel (28px radius). Centered H2 "From prompt to video". 3 steps in a row, each: 48px black circle with white step number, 16px/600 title, 14px muted description, "→" connector between steps (steps: Write a prompt → Customize → Export). Centered black CTA button below.

6. **Templates** — H2 "Start from a template" + "View all templates →" link, right-aligned on same row. Horizontal-scrolling row of 5 template cards (210px wide, 9:12 aspect striped placeholder thumbnail with monospace tag label, 14.5px/600 name below). Templates: Product Launch, How It Works, Behind the Scenes, Customer Story, Seasonal Sale.

7. **AI capabilities** — centered H2 "Powered by advanced AI". 3 alternating (zig-zag) rows, each a 2-column grid (image placeholder / text block), direction flips via CSS `direction` per row. Text block: 23px/600 title, 15.5px muted description, "Learn more →" link. Capabilities: Scene-aware generation, Voice & soundtrack matching, Style-consistent visuals.

8. **Pricing** — centered H2 "Simple pricing" + subhead. Pill toggle (Monthly / "Yearly — 2 months free") with white active-state background inside a light-grey track — **interactive**, switches all displayed prices. 3-column pricing cards: Free ($0/forever), Pro (highlighted — 2px accent-blue border, tinted background, "MOST POPULAR" black pill badge, black CTA button), Team ($79/mo or $65/mo yearly). Each card: name, large price (38px/700), billing period caption, checklist (blue ✓ + 14px item), full-width CTA button.

9. **Testimonials** — centered H2 "Loved by creators & teams". 3-column bordered/divided panel matching Features' grid style. Each cell: amber 5-star row, 15px italicized-feel quote, avatar circle (34px, plain light grey — no photo) + name (14px/600) + role (12.5px muted).

10. **FAQ** — centered H2 "Frequently asked questions", max-width 880px. Single bordered accordion list, 4 rows, each a button header (15.5px/600 question + rotating "+" indicator) that expands to reveal 14.5px muted answer. **Only one FAQ open at a time** (accordion behavior — opening one closes any other). First item open by default.

11. **CTA banner** — full-width solid near-black rounded panel (24px radius), centered white H2 "Ready to create your first AI video?", muted-light subhead, white pill button with black text "Generate free video", small reassurance caption "No credit card required".

12. **Footer** — 5-column grid (2fr : 1fr×4): brand block (logo + wordmark + one-line description) plus 4 link columns (Product, Company, Resources, Legal — 3 links each). Bottom bar: copyright text + Privacy/Terms links, separated by hairline border.

## Interactions & Behavior
- **Pricing toggle**: two-state (monthly/yearly). Toggling updates: active pill background/text color, all 3 plan prices, and the billing-period caption text ("per month" ↔ "per month, billed yearly"). Free plan price/period never changes.
- **FAQ accordion**: clicking a question toggles its open/closed state; only one question is expanded at a time (single-open accordion, not independent toggles). Chevron/plus icon rotates 45° when open.
- No other client-side state. All other elements are static content — no scroll animations, parallax, or modals in this pass.
- Hover states were not explicitly specified in the prototype; use standard subtle opacity/background shifts on buttons and links consistent with the rest of the target codebase's interactive elements.

## State Management
Minimal — two pieces of local UI state:
- `billing: 'monthly' | 'yearly'`
- `openFaqIndex: number` (index of currently expanded FAQ item, -1/null for none — though default is first item open)

No data fetching; all content in this prototype is static copy (see Assets/content below for exact strings, swap for real copy/CMS content as needed).

## Design Tokens

**Colors** (given as OKLCH; approximate hex alongside for convenience)
- Background (page): `#ffffff`
- Primary text / ink (near-black): `oklch(16% 0.004 280)` ≈ `#171717`
- Secondary/muted text: `oklch(42–48% 0.006 280)` ≈ `#5c5c5c`–`#6b6b6b`
- Tertiary/light muted text: `oklch(50–55% 0.006 280)` ≈ `#6f6f6f`
- Hairline borders: `oklch(0% 0 0 / .07–.09)` ≈ `rgba(0,0,0,0.07–0.09)`
- Light section background: `oklch(98% 0.003 90)` ≈ `#f7f6f5`
- Card/placeholder stripe backgrounds: `oklch(95% 0.003 90)` / `oklch(92% 0.003 90)` ≈ `#f2f1ef` / `#eae9e7`
- Accent (single accent color — used sparingly: pricing highlight border, checkmarks, hover links): blue `oklch(50% 0.14 264)` ≈ `#3f5eea`
- Success/status dot: green `oklch(60% 0.15 150)` ≈ `#3fae72`
- Star rating: amber `oklch(55% 0.15 70)` ≈ `#b8862e`

**Typography**
- Font family: `Inter` (400/500/600/700), monospace accents in `JetBrains Mono` (400/500) for small captions/tags.
- H1 (hero): 56px / weight 700 / line-height 1.08 / letter-spacing -0.025em
- H2 (section headers): 36px / 700 / -0.02em (30px for "Start from a template")
- Body/subhead: 16–18px / 400, muted color
- Card titles: 16–17px / 600
- Card body: 14–14.5px / 400, muted color
- Buttons: 14–16px / 600

**Spacing**
- Section vertical padding: ~70–120px
- Section horizontal padding: 56px
- Content max-width: 1200–1360px, centered
- Card padding: 28–32px
- Grid/flex gaps: 8px (tight groups) up to 56–70px (major layout gaps)

**Radius**
- Buttons/pills: 9–10px (rectangular), 100px (pill-shaped toggles/badges)
- Cards/panels: 14–20px
- Large panels (how-it-works, CTA banner): 24–28px
- Avatars/icon circles: 50%

**Shadows**
- Hero video panel: `0 24px 60px oklch(0% 0 0 / .1)` — soft, large, low-opacity

## Assets
No real images/icons used — this prototype uses **placeholder treatments only**:
- Video preview and template/capability visuals: diagonal-striped grey placeholder blocks with monospace caption text (e.g. "video preview / product demo") marking where real screenshots/video should be dropped in.
- Logo: plain black rounded-square swatch (no real logo/wordmark asset).
- Testimonial avatars: plain grey circles (no real photos).
- Icons: Unicode glyphs (✎ 🎙 ⬚ ⏱ ⇄ ☁, ▶, ✓, →, ★) — swap for the target codebase's icon system.

Replace all of the above with real brand assets, product screenshots/video, and an icon library before shipping.

## Files
- `AI Video Generator Landing Page.dc.html` — full page prototype (structure, styling, and the two interactive behaviors described above).
