---
name: Hanazono Atelier
description: Editorial Tokyo atelier surfaces — plum accent, warm cream ground, Shippori Mincho display with Source Sans 3 body.
colors:
  ink: "#2a2118"
  cream: "#faf6f0"
  accent: "#8b4a6b"
  plum-muted: "#a66b88"
typography:
  display:
    fontFamily: "Shippori Mincho, Hiragino Mincho ProN, Yu Mincho, Georgia, serif"
    fontSize: "clamp(2.75rem, 3.5vw + 1.25rem, 4.5rem)"
    fontWeight: 400
    lineHeight: 1.15
  body:
    fontFamily: "Source Sans 3, system-ui, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "Source Sans 3, system-ui, sans-serif"
    fontSize: "14px"
    fontWeight: 600
    lineHeight: 1.35
  caption:
    fontFamily: "Source Sans 3, system-ui, sans-serif"
    fontSize: "12px"
    fontWeight: 400
    lineHeight: 1.6
rounded:
  sm: "4px"
  md: "8px"
  lg: "16px"
spacing:
  2xs: "0.25rem"
  xs: "0.5rem"
  sm: "0.75rem"
  md: "1rem"
  lg: "1.5rem"
  xl: "2rem"
  2xl: "3rem"
  3xl: "4rem"
  gutter: "clamp(1.25rem, 5vw, 3.5rem)"
  section: "clamp(3rem, 8vw, 5.5rem)"
  section-pad: "clamp(2rem, 5vw, 3.5rem)"
---

# Design System: Hanazono Atelier

Body at 16px, labels at 14px, captions at 12px. Display headings use fluid clamp.

Spacing runs on a 4pt scale (`--space-2xs` through `--space-3xl`) with fluid tokens for page gutters and section rhythm: wide gap above each section rule (`--space-section`), tighter inset below it (`--space-section-pad`). Tight groupings inside sections, generous separations between them.
