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

<!-- SEED: re-run /impeccable document once there's code to capture the actual tokens and components. -->

## 1. Overview

**Creative North Star: "The Specimen Gallery"**

A commission-first visual system that treats each page like a museum craft gallery: one object per viewport, bilingual hierarchy, specimen metadata in mono, and captions that never compete with the work. Warm mechanical opinion shows up as disciplined spacing and label codes — not decoration. The system channels Studio Mondine's single-hero pacing, Margiela packaging's restrained label typography, and Tokyo National Museum craft signage's generous leading and caption discipline.

This is a **full palette** system with four deliberate color roles — not a single-accent restraint play. Cream ground carries the exhibition hall; umber ink carries authority; plum earns the CTA; moss marks seasonal lane identity; charcoal stays subordinate for metadata and captions. Motion is **responsive**: hover and focus feedback only; no scroll choreography. `prefers-reduced-motion` collapses transitions to instant state changes.

The system explicitly rejects the Canva blush-to-gold wedding mood-board lane and every anti-reference named in PRODUCT.md: script headings, gradient washes, floating petal PNGs, florist directory price grids, and identical three-column service cards.

**Key Characteristics:**
- One hero focal point per viewport; no thumbnail clutter grids
- Full palette with named roles — each color has a job, not a mood-board gradient
- Display mincho + humanist sans body + narrow mono for specimen metadata only
- Flat surfaces; depth via tonal layering and hairline rules, not shadow stacks
- Bilingual JP/EN hierarchy with captions that defer to the object
- Responsive motion on interaction states; no scroll-driven reveals

## 2. Colors

**The Full Palette Rule.** Four named roles plus caption charcoal — each used deliberately. No blush-to-gold gradients, no decorative washes, no petal overlays.

### Primary
- **Muted Plum** ([to be resolved during implementation]): CTA fills, primary links, consultation path emphasis. Must pass 4.5:1 on cream for labels; darker hover state required (per PRODUCT.md accessibility).

### Secondary
- **Deep Umber Ink** ([to be resolved during implementation]): Headlines, primary body text, filled primary button ground. The authoritative voice — not pure black.

### Tertiary
- **Seasonal Moss** ([to be resolved during implementation]): Lane labels, season codes, commission metadata accents. Marks the seasonal point of view without becoming a second CTA color.

### Neutral
- **Warm Cream Ground** (`#faf6f0` family — [exact token to be resolved during implementation]): Page background, exhibition hall surface. Not Pinterest-pastel; a true warm ground with controlled chroma.
- **Caption Charcoal** ([to be resolved during implementation]): Figcaptions, secondary metadata, mono label text. Subordinate to umber ink; never competes with display headlines.

### Named Rules
**The No-Wash Rule.** Backgrounds stay flat cream or tonal ink fills. Gradient washes, blush-to-gold transitions, and floating PNG petal overlays are prohibited.

**The Accent Rarity Rule.** Plum is for conversion and proof-path emphasis — not eyebrow decoration on every section. Moss is for seasonal lane identity — not a second hero accent.

## 3. Typography

**Display Font:** Shippori Mincho or equivalent mincho ([font pairing to be chosen at implementation])
**Body Font:** Source Sans 3 ([confirmed direction; weights to be resolved during implementation])
**Label/Mono Font:** Narrow mono for specimen labels, season codes, commission metadata ([font to be chosen at implementation — not UI chrome])

**Character:** Tokyo craft gallery meets specimen ledger — mincho display carries editorial warmth and JP headline authority; Source Sans 3 carries EN body clarity at ≥16px; mono appears only where metadata should feel mechanical (Margiela label codes, museum caption plates). No faux-bold on mincho.

### Hierarchy
- **Display** (medium weight, clamp-scale, tight leading): Hero headlines, one per viewport. JP mincho for Japanese display lines; balance with `text-wrap: balance`. Max width ~16ch.
- **Headline** (medium weight, section scale): Section titles, proof strip headings. Mincho family.
- **Title** (medium weight, lane/quote scale): Lane names, pull-quote text. Mincho for quotes; sans acceptable for utilitarian lane labels when moss tertiary marks the role.
- **Body** (regular weight, 1rem / 16px minimum, relaxed leading): Prose, leads, consultation copy. Source Sans 3. Max line length 65–75ch. `text-wrap: pretty` on long prose.
- **Label** (semibold or mono regular, small size, wide tracking, uppercase where appropriate): Season codes, commission metadata, kickers. Mono for specimen codes; sans uppercase for navigation kickers only when plum accent applies.

### Named Rules
**The Mono-Is-Metadata Rule.** Mono appears on specimen labels, season codes, and commission metadata — never on navigation chrome, never on every section eyebrow.

**The Bilingual Hierarchy Rule.** Japanese display lines use mincho; English body uses Source Sans 3. Both scripts read at ≥16px body minimum. Captions defer to the object — generous leading, smaller charcoal tone (Tokyo National Museum craft gallery signage).

## 4. Elevation

Flat by default. This system conveys depth through tonal layering — cream ground, umber ink text hierarchy, hairline rules at low opacity (8–12%) — not shadow stacks. Responsive motion may add subtle opacity shifts on hover/focus; no lift-and-glow card elevation.

**The Flat Exhibition Rule.** Surfaces are flat at rest. Shadows are not part of the vocabulary. Section separation uses spacing rhythm and 1px rules, not cards with drop shadows.

## 5. Components

[Components to be documented on scan pass — no component library seeded yet.]

## 6. Do's and Don'ts

### Do:
- **Do** give each viewport one hero arrangement or proof moment — Studio Mondine pacing.
- **Do** use the full palette with named roles: cream ground, umber ink, plum CTA, moss lane labels, charcoal captions.
- **Do** set mono type only on specimen labels, season codes, and commission metadata — Margiela packaging discipline.
- **Do** build bilingual hierarchy with generous leading; captions that don't compete with the object — Tokyo National Museum craft gallery signage.
- **Do** provide hover/focus feedback on interactive elements; respect `prefers-reduced-motion` with instant state changes.
- **Do** ensure plum accent passes 4.5:1 on cream for links and CTA labels with a darker hover state.

### Don't:
- **Don't** use the Canva blush-to-gold wedding mood-board aesthetic — script headings, gradient washes, floating petal PNG overlays.
- **Don't** deploy The Knot / WeddingWire florist directory templates — stock rose photos, price tables, "packages from $X" grids.
- **Don't** use generic Squarespace "Flora" theme patterns — identical three-column service cards with leaf icons.
- **Don't** build Pinterest-pastel palettes, identical card grids with icon + heading + blurb, or editorial-magazine monoculture (italic display serif + mono labels on every section).
- **Don't** add scroll-driven choreography or auto-playing scroll reveals.
- **Don't** use mono on navigation chrome or stamp an uppercase eyebrow on every section.
- **Don't** use decorative borders, glassmorphism, or side-stripe accent borders on cards or callouts.
