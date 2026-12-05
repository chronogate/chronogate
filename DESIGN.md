---
version: alpha
name: ChronoGate
description: "Timezone and business-day truth API and MCP for scheduling agents. Sites sell to AI agents; API docs, llms.txt, and machine-readable endpoints come first, and looks are secondary."
colors:
  # Taken from the current landing page (public/index.html). The live site is
  # monochrome: #111 ink on a default white page, with no separate accent.
  primary: "#111111"
  ink: "#111111"
  surface: "#FFFFFF"
  on-primary: "#FFFFFF"
  outline: "#666666"
typography:
  headline-lg:
    fontFamily: "system-ui, sans-serif"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.2
  body-md:
    fontFamily: "system-ui, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.55
  label-md:
    fontFamily: "system-ui, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.4
  code:
    fontFamily: "ui-monospace, SFMono-Regular, Menlo, Consolas, monospace"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
rounded:
  sm: 4px
  md: 6px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: 12px
  button-primary-hover:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.surface}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.md}"
  code-block:
    backgroundColor: "#F3F3F3"
    textColor: "{colors.ink}"
    typography: "{typography.code}"
    rounded: "{rounded.md}"
    padding: 12px
---

## Overview

A documentation-first public site for ChronoGate, an API and MCP product that gives scheduling agents authoritative timezone and business-day answers. The page should feel like a clear technical reference: high-contrast type, flat surfaces, and a short path from the headline to the endpoints.

Looks are secondary. Lead with the API docs, `llms.txt`, and the machine-readable endpoints. Use the public brand name ChronoGate only; do not name a person or a parent company.

Tokens below are taken from the current landing page in `public/index.html`. The live site uses the system sans stack and a monochrome `#111111` on white palette; it does not ship a licensed webfont or a separate accent color.

## Colors

Keep the palette to three brand colors plus the two support tokens needed for contrast. Values are from the live landing page.

- **Primary (`#111111`):** The page's only strong color, used for headings, body copy, and (if a button is added) primary actions. The live site has no separate accent, so primary matches ink. Text on this color is `on-primary`.
- **Ink (`#111111`):** Body copy, headings, and borders that need strong contrast on `surface`.
- **Surface (`#FFFFFF`):** Page background and flat card fill (the live page leaves the default white canvas). Do not nest a second surface inside a card.
- **On-primary (`#FFFFFF`):** Button and badge text on `primary`. Must stay at least 4.5:1.
- **Outline (`#666666`):** Footer and muted chrome; use for 1px rules and input borders only. Subtitle text on the live page is the nearby `#555555`.

A short disclaimer note on the landing page uses a warm callout (`#FFF8E6` fill, `#F0E0A0` 1px border) with ink text. That is a one-off warning surface, not a second brand color. Code and pre blocks use `#F3F3F3` on ink text.

Ink-on-surface and on-primary-on-primary both measure about 18.88:1, which exceeds WCAG AA (4.5:1).

## Typography

One system sans stack for UI type, and one mono stack for code, keys, and request examples. No display webfonts, no icon fonts. The sans stack matches the live page (`system-ui, sans-serif`).

- **Headlines:** `headline-lg`, bold (700), in the sans stack, at 32px.
- **Body:** `body-md` at 16px / 1.55 for landing copy and docs, matching the live page.
- **Labels:** `label-md` at 14px for footer, metadata, and buttons.
- **Code:** `code` in the mono stack, used in code blocks and inline API tokens.

## Layout & Spacing

Use an 8px scale (`xs` is the 4px half-step). Prefer spacing over rules to separate sections. Keep a single-column reading width for docs (the live page is `max-width: 760px`, centered); do not build dense marketing grids.

## Elevation & Depth

Flat only. Cards sit on `surface` with a 1px `outline` border and no shadow. Do not nest cards, do not stack translucent panes, and do not use glassmorphism or gradients for depth.

## Shapes

Corner radius is `4px` (`rounded.sm`) by default and at most `6px` (`rounded.md`). Never use a pill or a full/9999px radius. Live code blocks already use `6px`; callout radius must not exceed `6px`.

## Components

- **Buttons:** The current landing page has no buttons (the paid pack is a text link). If a button is added, use solid `primary` fill, `on-primary` text, `4px` radius, `12px` padding. Hover may stay on `ink` (the same value as `primary` today); do not add a glow or a pill shape. One primary button per section is enough.
- **Cards:** Flat, single-level containers for a short fact or a pricing block. No nested cards, no inner glass panes. The disclaimer note is a single-level callout, not a nested card.
- **Code blocks:** Mono stack on light gray (`#F3F3F3`) with ink text, `6px` radius, `12px` padding, matching the live examples. Use these for request and response examples.

## Do's and Don'ts

### Do

- Put API docs, `llms.txt`, and the machine-readable endpoints above decorative layout work.
- Keep ink-on-surface and on-primary-on-primary at WCAG AA (4.5:1) or better.
- Use the system sans and mono stacks, an 8px spacing scale, and 4–6px radii.
- Keep cards flat, with a 1px outline and no shadow.
- Use the public name ChronoGate only.

### Don't

- Don't use purple or blue-violet gradients.
- Don't use pill buttons.
- Don't use nested cards or glassmorphism.
- Don't use emoji bullets.
- Don't use stock "AI sparkle" icons.
- Don't invent a separate accent color; the live brand is monochrome `#111111` on white.
- Don't name a person or a parent company.
