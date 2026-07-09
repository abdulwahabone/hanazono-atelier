# Seed plan: things for `/impeccable typeset` and `/impeccable layout` to catch

Brief for a coding agent. Plant the issues below in this repo so that running
`/impeccable typeset` and `/impeccable layout` (PR #345 + the sub-agent
orchestration change) has real findings to surface on both of its two paths:

- **Sub-agent B (mechanical pre-scan)** runs `detect.mjs --json --scope type|layout`,
  so we need issues the detector's rules fire on.
- **Sub-agent A (assessment)** is LLM judgment, so we also need issues the
  detector *cannot* see. If only detector-visible issues exist, synthesis can't
  demonstrate "what each caught alone".

House rule from the existing fixture (`src/fixtures/layout-scan-seed.html`):
keep planted styles **self-contained in the fixture file** so production CSS
stays clean, except where a seed is explicitly marked "real page" below.

Verify after planting (from the repo root, adjust the skills path to whichever
harness installed impeccable):

```bash
node .cursor/skills/impeccable/scripts/detect.mjs --json --scope type src/
node .cursor/skills/impeccable/scripts/detect.mjs --json --scope layout src/
```

Every seed listed under "detector-visible" must appear in that output before
you consider the planting done. Static (jsdom) scanning does no layout, so
browser-only rules (`line-length`, `body-text-viewport-edge`, `text-overflow`)
will NOT fire on a file scan; skip them.

## 1. Typeset scope: detector-visible seeds

Create `src/fixtures/typeset-scan-seed.html` mirroring the structure of
`layout-scan-seed.html` (own `<style>` block, one section per rule, heading text
that names the rule). Target rules and how to trigger them:

| Rule id | Trigger |
|---|---|
| `tiny-text` | a `<p>` at `font-size: 11px` with >20 chars of text, outside nav/footer/button context |
| `tight-leading` | a `<p>` >50 chars at `line-height: 1.2` |
| `all-caps-body` | a `<p>` >30 chars with `text-transform: uppercase` |
| `wide-tracking` | a `<p>` >20 chars at `letter-spacing: 0.08em` (not uppercase) |
| `extreme-negative-tracking` | display text >20 chars at `letter-spacing: -0.06em` |
| `justified-text` | a `<p>` with `text-align: justify` and no `hyphens: auto` |
| `oversized-h1` | an `<h1>` at `font-size: 80px` whose text is ≥40 characters |
| `italic-serif-display` | an `<h1>` or `<h2>` in italic serif (e.g. Georgia italic) at display size |
| `hero-eyebrow-chip` | a tiny uppercase letter-spaced label element immediately before the `<h1>` |
| `skipped-heading` | an `<h2>` followed by an `<h4>` with no `<h3>` between |
| `design-system-font` | any `font-family` not in DESIGN.md (e.g. `Playfair Display, serif`) |
| `design-system-font-size` | literal px/rem sizes off the DESIGN.md ramp (ramp is 16 / 14 / 12px + display clamp), e.g. `font-size: 15px`, `font-size: 1.15rem` — advisory severity, still expected in JSON |

Notes:

- `flat-type-hierarchy` and `single-font` are page-level checks over ALL sizes /
  fonts in the document. The fixture links the real `typography.css`, which has a
  healthy ramp, so these two won't fire there. Don't chase them; they're covered
  by the assessment-only seeds below instead.
- After planting, run the verify command and confirm each rule id in the table
  appears at least once. If one doesn't, adjust the trigger values (thresholds
  above are taken from the engine) rather than deleting the case.

## 2. Typeset scope: grep-abstain seeds (for the manual-judgment step)

The typeset reference tells the agent the scan abstains on `em`, `%`, `clamp()`
and line-heights, and to grep `font-size` hits and judge them against DESIGN.md
itself. Plant in the fixture:

- `font-size: clamp(1.3rem, 2vw, 2.1rem)` on a subheading — a fluid size whose
  bounds sit off the documented ramp. The detector stays silent; a correct run
  flags it in the manual pass.
- `font-size: 0.85em` on a nested element — same story.

## 3. Typeset scope: assessment-only seeds (real pages, detector-blind)

These test sub-agent A. Small, reversible edits to real pages:

- **Muddy hierarchy**: on one page (e.g. `about.astro`), set two adjacent
  heading levels to nearly the same size (e.g. h2 at 19px, h3 at 18px, both
  weight 500). Every individual value passes the rules; the hierarchy is mush.
- **Weight monotony**: set all headings on that page to the same weight as body
  text so hierarchy leans on size alone.
- **Letter-spacing defaults**: an all-caps label with `letter-spacing: 0`
  (below the detector's radar; the reference says caps need 5–12% tracking).

## 4. Layout scope: status and gaps

`src/fixtures/layout-scan-seed.html` already covers the detector side:
`monotonous-spacing`, `icon-tile-stack`, `cramped-padding`, `nested-cards`,
`numbered-section-markers`, `clipped-overflow-container`. Leave it as-is; just
confirm it still fires under `--scope layout`.

Add **assessment-only** layout seeds to a real page (e.g. `subscriptions.astro`):

- **Uniform section rhythm**: give three consecutive sections identical
  structure (same grid, same gap, same padding) so there is no tight/generous
  contrast. Individually valid values, monotone as a whole.
- **Identical card grid**: one more icon + heading + text card grid, all cards
  equal size, no variation or spanning.
- **Crowded primary action**: place the page's main CTA with the same spacing
  as everything around it, so nothing signals importance.

## 5. Acceptance for the eventual test run

When `/impeccable typeset` / `/impeccable layout` runs against this repo after
planting, a good run should:

1. Report which path ran (parallel sub-agents or single-context fallback).
2. Surface the section-1 rules from the scan and the section-3/4 issues from
   the assessment, with the synthesis noting what each side caught alone.
3. Flag the section-2 clamp/em sizes via the manual grep pass, not the scan.
