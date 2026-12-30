---
name: SafeCompress PDF
description: Crisp navy-and-cobalt utility landing page system for a privacy-first Chrome PDF extension.
colors:
  ink: "#152D4C"
  primary: "#0056B3"
  paper: "#F6F9FF"
  muted: "#52657E"
  line: "#DCE5F1"
  white: "#FFFFFF"
typography:
  display:
    fontFamily: "'Segoe UI', Arial, sans-serif"
    fontSize: "clamp(46px, 5.1vw, 68px)"
    fontWeight: 650
    lineHeight: 1.04
  body:
    fontFamily: "'Segoe UI', Arial, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.65
  mono:
    fontFamily: "Consolas, monospace"
    fontSize: "11px"
    fontWeight: 400
    lineHeight: 1.4
rounded:
  md: "12px"
  lg: "24px"
  pill: "100px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.white}"
    rounded: "{rounded.md}"
    padding: "14px 23px"
---

# Design System: SafeCompress PDF

## Overview
**Creative North Star: "Local Instrument Panel"**

Clean document-paper ground (`#F6F9FF`), deep navy ink (`#152D4C`), and high-contrast cobalt (`#0056B3`) with zero cloud hype, inline heading icons, and clear visual illustration of local PDF processing.

## Colors
- **Navy Ink** (`#152D4C`): Headings, dark contrast card, and CTA panel.
- **Cobalt Primary** (`#0056B3`): Buttons and interactive links (`>= 6.6:1` contrast).
- **Ice Paper** (`#F6F9FF`): Primary page ground.

## Typography
System sans stack (`'Segoe UI', Arial, sans-serif`) with `text-wrap: pretty` and a minimum `11px` functional label floor.

## Layout
`min(1160px, calc(100% - 64px))` centered container with 2-column Hero, 3-column feature row, 4-step workflow, and 2-column FAQ layout.

## Elevation & Depth
Flat hairline surfaces (`1px solid #DCE5F1`) and neutral shadows (`rgba(15, 23, 42, 0.14)`).

## Shapes
`24px` (`--radius`) section cards, `12px` buttons, `100px` nav pill CTA.

## Components
- **Feature Cards (`.feature-card`):** Inline icon + `<h3>` header (`.feature-head`), never stacked square icon tiles.
- **Primary Button (`.button-primary`):** `#0056B3` fill with `#FFFFFF` text (`#004494` on hover).

## Do's and Don'ts

### Do:
- **Do** maintain `>= 4.5:1` contrast on all buttons, links, and nav CTA hover states.
- **Do** pair icons inline alongside headings.

### Don't:
- **Don't** place uppercase kickers above `h1`/`h2` or stack square icon tiles above headings.
