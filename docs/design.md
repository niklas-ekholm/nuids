---
version: alpha
name: NUI
description: A quiet, editorial design language — flat surfaces, two-tier text, ghost chrome, hairline structure, and a rem-based type ladder with even typographic color.
colors:
  surface: "#FDFDFD"
  content: "#000000"
  ui: "#AAAAAA"
  border: "#AAAAAA"
  surface-dark: "#000000"
  content-dark: "#AAAAAA"
  ui-dark: "#444455"
  border-dark: "#444455"
  accent: "#C05C2E"
typography:
  body:
    fontFamily: "-apple-system, 'SF Pro Text', 'Helvetica Neue', Arial, sans-serif"
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 140%
    letterSpacing: 0em
  h1:
    fontFamily: "-apple-system, 'SF Pro Text', 'Helvetica Neue', Arial, sans-serif"
    fontSize: 2rem
    fontWeight: 200
    lineHeight: 110%
    letterSpacing: 0em
  h2:
    fontFamily: "-apple-system, 'SF Pro Text', 'Helvetica Neue', Arial, sans-serif"
    fontSize: 1.66rem
    fontWeight: 250
    lineHeight: 110%
    letterSpacing: 0.01em
  h3:
    fontFamily: "-apple-system, 'SF Pro Text', 'Helvetica Neue', Arial, sans-serif"
    fontSize: 1.33rem
    fontWeight: 300
    lineHeight: 115%
    letterSpacing: 0.005em
  h4:
    fontFamily: "-apple-system, 'SF Pro Text', 'Helvetica Neue', Arial, sans-serif"
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 140%
    letterSpacing: 0.05em
  h5:
    fontFamily: "-apple-system, 'SF Pro Text', 'Helvetica Neue', Arial, sans-serif"
    fontSize: 0.66rem
    fontWeight: 550
    lineHeight: 120%
    letterSpacing: 0.15em
  h6:
    fontFamily: "-apple-system, 'SF Pro Text', 'Helvetica Neue', Arial, sans-serif"
    fontSize: 0.66rem
    fontWeight: 350
    lineHeight: 120%
    letterSpacing: 0.15em
  display:
    fontFamily: "-apple-system, 'SF Pro Text', 'Helvetica Neue', Arial, sans-serif"
    fontSize: 2rem
    fontWeight: 220
    lineHeight: 100%
    letterSpacing: 0em
  small:
    fontFamily: "-apple-system, 'SF Pro Text', 'Helvetica Neue', Arial, sans-serif"
    fontSize: 0.875rem
    fontWeight: 400
    lineHeight: 140%
    letterSpacing: 0em
  code:
    fontFamily: "'SF Mono', ui-monospace, Menlo, monospace"
    fontSize: 0.875rem
    fontWeight: 500
    lineHeight: 120%
    letterSpacing: -0.01em
rounded:
  none: 0px
  md: 8px
  pill: 999px
spacing:
  1: 0.25rem
  2: 0.5rem
  3: 0.75rem
  4: 1rem
  6: 1.5rem
  8: 2rem
  12: 3rem
  16: 4rem
  24: 6rem
components:
  title:
    textColor: "{colors.content}"
    typography: "{typography.display}"
  ghost-button:
    textColor: "{colors.ui}"
    typography: "{typography.small}"
    rounded: "{rounded.none}"
    padding: "0px"
  ghost-button-hover:
    textColor: "{colors.content}"
    typography: "{typography.small}"
    rounded: "{rounded.none}"
    padding: "0px"
  add-button:
    textColor: "{colors.ui}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: "0px"
  add-button-hover:
    textColor: "{colors.ui}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: "0px"
  text-input:
    textColor: "{colors.content}"
    typography: "{typography.small}"
    rounded: "{rounded.none}"
    padding: "4px 0px"
  search-field:
    textColor: "{colors.content}"
    typography: "{typography.small}"
    rounded: "{rounded.none}"
    padding: "4px 0px"
    width: 6rem
  tag:
    textColor: "{colors.content}"
    typography: "{typography.small}"
    rounded: "{rounded.pill}"
    padding: "2px 10px"
  inline-code:
    textColor: "{colors.content}"
    typography: "{typography.code}"
    rounded: "{rounded.pill}"
    padding: "1px 8px"
  table-header:
    textColor: "{colors.ui}"
    typography: "{typography.h6}"
    padding: "8px 16px 8px 0px"
  divider:
    backgroundColor: "{colors.border}"
    height: 1px
  timeline-bar:
    backgroundColor: "{colors.content}"
    typography: "{typography.h6}"
    height: 2px
  timeline-bar-selected:
    backgroundColor: "{colors.accent}"
    typography: "{typography.h6}"
    height: 2px
  timeline-today-marker:
    backgroundColor: "{colors.accent}"
    width: 2px
---

# NUI Design System

## Overview

NUI is a design language for a personal knowledge and project workspace — notes, timelines, trackers, and data views used daily in long, focused desktop sessions. It is specified platform-agnostically: these tokens and rules are the durable core, and each host (currently an Obsidian theme + plugin) binds them to its own variables without changing them. Five principles govern everything. **Flat surfaces** — no gradients or decorative shadows; structure comes from hairlines and spacing, not elevation. **Two-tier text** — readable content and workspace chrome use separate colors, so notes stay readable and the workspace stays quiet. **Ghost interactions** — controls carry no filled backgrounds; states change color only. **Hairline structure** — borders are thin rules, not frames around panels. **Progressive disclosure** — chrome stays hidden until the pointer enters its region. The anti-patterns: NUI must never become a colorful dashboard, and interactive chrome must never grow fills, frames, or shadows.

## Colors

The palette is exactly four semantic tokens plus an accent. **surface** is the flat background everywhere; **content** is body text, headings, bar labels, and any primary readable copy; **ui** is muted chrome — toolbar labels, axis ticks, metadata — allowed lower contrast because it is never content; **border** draws hairlines, grid lines, and input underlines. Light mode is near-white surface with black content and `#AAAAAA` chrome; dark mode is black surface with `#AAAAAA` content and `#444455` chrome — in each mode only the values change, surfaces stay flat. **accent** is not part of the four-token set: it is provided by the host (the user's accent setting) and the hex here (`#C05C2E`, burnt orange) is a reference default. Accent is spent only on selection, today markers, and interactive emphasis — never on default chrome. There is no semantic status palette (success/warning/error); state must never rely on color alone — use position, weight, or outline. Content on surface meets WCAG AA for body text.

## Typography

A rem-based ladder with body (1rem / 140% / 400) as the base, governed by one rule: **even typographic color**. As type gets larger, weight compensates by getting lighter — h1 is 2rem at weight 200, h2 1.66rem at 250, h3 1.33rem at 300 — so every level reads as the same shade of grey. The one exception is h6, which is considerably lighter and aligns to the typographic color of rules. h4 (1rem, tracked, uppercase) has its leading set so one h4 line matches a line of body copy; h5 and h6 (0.66rem, 0.15em tracking, uppercase) are the small caps pair — h5 is the bold version of h6, and h6 doubles as label, table header, embed title, timeline bar title, and kicker. **display** is the inline/view title: h1 size at weight 220 with 100% leading. **small** is the UI chrome size for toolbar labels and inputs (the source spec names the role without pinning a value; 0.875rem matches code). **code** is 0.875rem at medium weight with slightly negative tracking. The typeface is the host's native sans stack; blockquote ledes are the one departure — a bookish serif sized to the prose column rather than rem, used for opening ledes and pull quotes with no left rule or indent.

## Layout

Spacing runs on the Tailwind-aligned `--nui-N` rem grid (N × 0.25rem), with an 8px base unit as the suggested step for margins, gutters, and grid alignment. The core rhythm token is step 4 (1rem): block stack gap, paragraph spacing, and heading spacing all sit on it; step 8 (2rem) spaces chip columns, and step 24 (6rem) sizes fixed-width chrome like the search field. Text lives in a **readable column** — the default note body width — and data views may break out to the pane edge via the **full-bleed** pattern when a chart earns the width; breakout resolves against the pane, so sidebars are respected. Layout carries no palette: structural CSS never sets color values, which belong to the theme layer — that separation is what lets one spec serve multiple hosts and modes.

## Elevation & Depth

There is no elevation. Shadow frames are explicitly not used — flat surfaces only, in both modes. Separation comes from three border treatments: **hairline** (table columns, grid lines), **bottom rule only** (input underlines), and **pill outline** (tags, inline code) — never a frame around a panel. Ghost controls, toolbar labels, and embed chrome wrappers get no border, shadow, or fill under any circumstance. Depth of attention is handled by progressive disclosure instead: embed toolbars are invisible at rest (pointer-events off) and fade in over ~1800ms ease when the pointer enters the embed region. Motion elsewhere is minimal — instant or very short color transitions on controls, no bounce, scale, or decorative animation, and `prefers-reduced-motion` is respected.

## Shapes

The default shape is none: square corners and hairline rules everywhere structural — inputs, tables, grids, and timeline elements. `pill` (fully rounded outline, transparent fill) is the signature chip shape for tags and inline code. `md` (8px) exists for the rare contained block, such as a code block. Nothing in between: radius is not a dial to tune per component, and no element is both filled and rounded.

## Components

**title** is the display-scale view label, content-colored, left of every view header; controls pack right on the same baseline with one uniform gap between siblings, each control shrunk to its ink (the topbar rule: title left, control cluster right, add-button last). **ghost-button** is the core control — a plain label at small size in ui color with no fill, border, or shadow; hover promotes it to content color and nothing else changes. **add-button** is the one create affordance: a literal **+** at body scale, last in the control row, pinned to ui color even on hover so it never competes with content. **text-input** and **search-field** are underline-only fields — bottom rule in border color, placeholder in ui, no box chrome; the search field is fixed at 6rem with a trailing × clear that appears only when text is present (Escape clears). **tag** and **inline-code** are the pill-outline pair: transparent fill, border-token outline, small/code text. **table-header** is h6 tracked caps in ui color over hairline column borders with no outer frame. **divider** covers the rule variants: section rule, grid line, axis tick — all 1px border color. **timeline-bar** is a 2px content-colored rule titled in h6, becoming **timeline-bar-selected** (accent) when selected; **timeline-today-marker** is a vertical accent rule — with selection, the canonical accent uses. Tracker day cells mark today with a ring and completion with a filled cell — the only filled state in the system, and it is data, not chrome. Values are edited in place by **drag-to-edit** — scrub labels, bar drags, resize handles that update live with no modal confirmation — and large canvases navigate by **pan and zoom** (drag or scroll to pan, modifier-wheel or pinch to zoom). Interactive targets are ≥ 44×44px on touch where feasible.

## Do's and Don'ts

**Do**

- Keep typographic color even: every increase in font size comes with a decrease in weight; h6 alone drops lighter to match hairline rules.
- Keep two tiers of text: content color for readable copy, ui color for chrome at rest — hover may promote chrome to content.
- Keep controls ghost: state changes are color-only (ui → content), and the add-button stays pinned to ui even on hover.
- Spend accent only on selection, today markers, and interactive emphasis; let the host's accent setting define its value.
- Separate with hairlines — column rules, bottom rules, pill outlines — and space on the 0.25rem grid with 1rem as the block rhythm.
- Hide embed chrome until the pointer enters the region, then fade it in slowly (~1800ms); keep all other motion instant.

**Don't**

- Don't put fills, borders, or shadows on buttons, toolbar labels, or embed chrome — there is no filled button in NUI.
- Don't frame panels or add elevation shadows; flat surfaces only, in both light and dark.
- Don't add status colors or let color alone carry state — use position, weight, or outline.
- Don't set large headings in medium or bold weights, and don't skip the uppercase tracking on h4–h6.
- Don't open a modal for a value edit — scrub, drag, or edit inline instead.
- Don't animate decoratively: no bounce, no scale, no easing on scrubbed values, and honor reduced-motion.
