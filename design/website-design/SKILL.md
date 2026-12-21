---
name: website-design
description: Design and build distinctive, polished websites and landing pages that don't look AI-generated, then check them in a real browser. Use for new sites, redesigns, or reviewing a page's look, motion and polish.
---

# Website design

Goal: a site that looks like a specific team made it for a specific audience, not a template. Every choice should trace back to the brief.

## 1. Read the brief before touching code

Write down, in a few lines, before designing:
- **Who** visits, and the one thing they must understand or do in the first screen.
- **Kind of surface.** *Persuade* (landing page, portfolio, launch) earns boldness and a point of view. *Operate* (dashboard, app, docs) earns restraint, density and familiar patterns. Pick one; it sets how ambitious to be.
- **Fixed constraints**: existing brand, fonts, colors, stack, copy, accessibility needs. A pinned constraint beats your taste every time.
- **Real content**: use the user's actual words, products and images. Never invent testimonials, metrics, customers or features. Mark placeholders clearly.

If an existing site is being refined, keep its identity, copy and behaviour and change only what is in scope.

## 2. Choose one direction

Commit to a single concept you can say in one sentence (for example: "a printed field guide", "a quiet gallery wall", "a control room at night"). Derive from it:
- **Type**: one display face with character plus one readable text face (or one family used well). Build a scale with a clear ratio; body text 16-18px, 60-75 characters per line.
- **Color**: take it from the concept's materials and light, not from defaults. One dominant neutral, one ink, at most one accent used sparingly. Define light and dark values together if both are needed.
- **Layout idea**: one structural move that repeats with variation (an asymmetric grid, a strong left rail, oversized imagery, a running margin note).
- **Signature moment**: exactly one place where the design shows off (a hero interaction, a scroll-driven reveal, an unusual image treatment). Everything else supports it.

Put these into design tokens (CSS custom properties) first: color, type scale, spacing scale, radii, shadows, easing curves, durations. Components use tokens only.

## 3. Avoid the generic AI look

Treat each of these as a default to replace unless the brief asks for it:
- Purple-to-blue gradients, neon glows, glassmorphism everywhere, gradient-filled headline text.
- A hero of centered headline + subtitle + two buttons over a blurred blob.
- Rows of three identical cards with an icon, a bold title and two lines of text; cards inside cards.
- Small uppercase "eyebrow" labels above every heading; section numbers like 01 / 02 / 03 used as decoration.
- Big-number stat strips with made-up figures; logo walls of invented companies.
- Every section fading up the same way on scroll.
- Gray secondary text on colored backgrounds (tint it from the background hue instead).
- Emoji or mixed-style icons; use one consistent icon set at one stroke weight.

Instead: vary section rhythm and scale, let one element dominate each section, give whitespace a job, and make the first scroll explain the offer.

## 4. Motion with purpose

Before animating anything, ask how often the user will see it. Things seen many times a session (menus, tabs, toggles, keyboard actions) should be instant or nearly so; rare moments (first load, a completed task) can be expressive.

- Animate **transform** and **opacity** (plus clip-path, filter or mask when smooth); never `transition: all`, never width/height/top/left for movement.
- Entering and responding elements use an **ease-out** curve; reserve ease-in-out for things moving on screen. Avoid linear except for continuous loops.
- Durations: micro feedback 100-160ms, small UI 180-250ms, larger panels 250-400ms. Exits are a little faster than entrances.
- Nothing appears from nothing: start from a slightly smaller scale (about 0.95) and zero opacity, not scale(0).
- Popovers and dropdowns grow from their trigger; modals stay centred.
- Buttons respond to press (a subtle scale-down on `:active`). Hover effects only on devices that hover (`@media (hover: hover)`).
- Stagger lists lightly (30-60ms per item, capped) and keep animations interruptible.
- Always honour `prefers-reduced-motion`: replace movement with a short fade or nothing.

## 5. Craft details

- Contrast: body text at least 4.5:1, large text 3:1.
- Every interactive element has hover, focus-visible, active, disabled and (where relevant) loading, empty and error states.
- Shadows have an offset and a soft blur and share one light direction.
- More space above a heading than below it; tight groups, generous separation.
- Style the small browser surfaces: text selection, focus rings, link underline offset, scrollbars where appropriate, tabular numbers for figures.
- Images: real or properly licensed, consistent lighting and crop, explicit width/height or aspect-ratio to avoid layout shift, meaningful alt text.
- Semantic HTML, a logical heading order, keyboard reachable navigation, and a skip link on long pages.
- Responsive by design: check 375px, 768px, 1280px and 1440px+. Recompose for phones rather than just stacking.
- Performance: system or self-hosted fonts with `font-display: swap`, lazy-load below-the-fold media, no heavy libraries for effects CSS can do.

## 6. Verify in a real browser

Do not call it done from the code alone.
- If a browser tool (for example a Playwright MCP server) is available, open the page locally and take screenshots at phone, tablet and desktop widths. Otherwise ask the user to open it, or describe exactly what to check.
- Look for overflow, broken line breaks, awkward crops, low contrast, missing states and console errors. Tab through the page with the keyboard.
- Compare the weakest screen against the strongest and fix the weakest first. Batch fixes, then re-check.
- If a Figma connection is available and the user has a design file, read the frames and tokens from it and match them; flag any differences rather than silently changing the design.

## 7. Reviewing an existing page

Lead with the single biggest problem. Then list fixes as a table so each one reads across a row:

| Now | Change to | Why |
| --- | --- | --- |
| `transition: all .3s` | `transition: transform .2s var(--ease-out)` | Name the properties; `all` animates things you didn't mean to |

Finish with what was verified (and at which widths) and anything still unchecked.

## Rules

- The brief and the user's existing brand win over this guide.
- Never fabricate content, claims or data.
- Only use fonts, images and icons the user owns or that are openly licensed, and credit them where required.
- This skill needs no scripts, hooks or network calls of its own.
