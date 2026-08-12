---
name: Hanazono Atelier
description: Boutique Tokyo flower atelier — seasonal ceremony florals, corporate gifting, and subscriptions with editorial restraint.
colors:
  primary:
    name: Deep Teal
    hex: "#175558"
  secondary:
    name: Slate Fern
    hex: "#587570"
  tertiary:
    name: Clay Coral
    hex: "#C9534C"
  neutral:
    name: Cool Stone
    hex: "#E9EBEA"
typography:
  heading:
    family: Cormorant Garamond
    weight: 600
  body:
    family: Source Sans 3
    weight: 400
---

<!-- SEED: established with the user before implementation; re-run /impeccable document once there's code to capture the actual tokens and components. -->

## Overview

**Creative North Star.** One focal arrangement per viewport — gallery pacing over thumbnail clutter. Seasonal asymmetry, not Instagram symmetry; proof before pitch. The atelier sells craft through restraint, not mood-board noise.

**Surfaces.** Two modes carry this product:
- **Persuade** — the marketing site: weddings, corporate gifting, subscriptions, and the consultation path.
- **Experience** — the commission gallery: one hero arrangement per viewport, exhibition pacing.

**Movement.** The landing page moves on state change only — responsive feedback without ambient motion. The portfolio stages entrances and drives sequences on scroll.

**References.** Aesop's product-page discipline, Kinfolk's editorial warmth, Monocle's typographic clarity.

**Anti-reference.** Must never read as Dropbox — no generic SaaS blue, flat file-storage UI, or corporate product chrome.

## Colors

**The Full Palette Rule (leading surface: persuade).** Four named roles, each deliberate — primary, secondary, tertiary, and neutral all on duty across the marketing surface.

Picked from the `zinc-dawn` visual cue; palette edited in the picker to the values below.

| Role | Name | Hex |
|---|---|---|
| Primary | Deep Teal | `#175558` |
| Secondary | Slate Fern | `#587570` |
| Tertiary | Clay Coral | `#C9534C` |
| Neutral | Cool Stone | `#E9EBEA` |

**Per-surface color strategy:**
- **Persuade:** Full palette — all four roles visible across landing sections.
- **Experience:** Restrained — one saturated color carries 30–60% of each viewport; keep the rest neutral.

## Typography

**Pairing.** Cormorant Garamond (display) + Source Sans 3 (body). Exhibition-level serif presence with a humanist sans workhorse — editorial warmth without sacrificing scan-friendly guidance.

**Type scale.** Major third (`1.250`): each heading step is 1.25× the last. Base size and exact step values `[resolved at implementation]`.

## Layout

**Composition.** Balanced — pages hold a clear grid scaffold while leaving room for a focal arrangement per viewport.

**Section separation.** Open space across both surfaces — negative space carries the separation; no dividers between sections.

## Elevation & Depth

- **Persuade:** Soft lift — cards and CTAs sit slightly above the ground.
- **Experience:** Flat — the arrangement is the subject; the interface recedes.

## Shapes

- **Persuade:** Slightly soft corners — gentle curves on cards and buttons.
- **Experience:** Sharp corners — exhibition frames and gallery chrome stay crisp.

## Do's and Don'ts

**Do:**
- One focal point per viewport; let a single arrangement carry the screen.
- Earn the consultation with proof (partner quotes, seasonal POV, studio story) before the booking CTA.
- Use every icon from **Lucide** (ISC, https://lucide.dev) — no mixed icon sets.
- Respect `prefers-reduced-motion`; no auto-playing scroll reveals on the marketing surface.

**Don't:**
- Generic wedding-florist templates: stock rose grids, price tables, "packages from $X."
- Canva mood-board aesthetic: blush-to-gold gradients, script fonts on every heading, floating petal overlays.
- Pinterest-pastel palettes, identical three-column service cards, or editorial monoculture (italic display + mono labels everywhere).
- Dropbox-style SaaS chrome: flat blue product UI, file-storage metaphors, corporate dashboard density.
