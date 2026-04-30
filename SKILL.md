# Ziflow Design System — Skill

How to build new artifacts that feel like Ziflow.

## Setup
1. Link `tokens.css` first.
2. Load Inter (400/500/600/700) and Bricolage Grotesque (400/500/600/700) from Google Fonts.
3. Wrap your root in `class="zf"` to inherit body type and color.

## Type rules
- **Headings, hero copy** → Bricolage Grotesque. Use `.zf-h1` … `.zf-h5` or matching tokens.
- **Body, controls, data** → Inter. `.zf-body`, `.zf-body-sm`, `.zf-body-lg`.
- **Never italicize** in product. Use Semi&nbsp;Bold (600) for emphasis.
- **Tabular numbers** — set `font-feature-settings: "tnum"` on counts and timestamps.

## Color rules
- Ink is **Midnight `#0C294E`**, not black.
- One **Ziflow Blue** primary action per view. Reserve gradient (`--zf-gradient-bvp-h`) for marketing CTAs and the logomark only.
- Surfaces: white card on `#F4F6FA` canvas. Borders are `#E5E7EF` — never pure black.
- Status colors: blue (in review), green (approved), amber (changes), red (rejected), violet (round/version), pink (new).

## Spacing
- 4-px grid. Stick to 8 / 12 / 16 / 24 / 32 / 48 / 64 / 80.
- Card padding: 20–24. Section gap: 32–56. Page top: 64–80.

## Components
- `.zf-btn--primary` (one per view), `--secondary`, `--ghost`, `--danger`, `--gradient` (marketing only).
- `.zf-input` / `.zf-textarea` — 3 px focus ring is non-negotiable.
- `.zf-badge--{blue|green|amber|red|violet|pink}` with a `.zf-dot` for status pills.
- `.zf-avatar` defaults to brand gradient on initials.
- `.zf-tabs` for inline tabs; `.zf-card` for default surfaces.

## Proofing patterns
- **Annotation pin** — 28 px droplet, `border-radius: 50% 50% 50% 4px`, rotated −45°, number rotated +45°. Color follows comment author or status.
- **Comment rail** — list of 14 px items, 12 px avatar, threaded replies indented with a 2 px left border.
- **Approval bar** — Midnight surface, primary CTA on the right, ghost CTA in white at 18% alpha for the secondary action.

## Voice
- Lead with the verb. "Approve this version", not "Click to approve".
- Numbers, not adjectives. "12 reviewers", not "many reviewers".
- Second person. "Your team is waiting…", not "Stakeholders are awaiting…".
- Drop please/kindly/sorry. Be useful, not apologetic.

## Logo
- Full lockup whenever ≥ 96 px wide. Below that, mark-only.
- Mark gradient runs **pink → blue, top to bottom**. Only the mark uses the gradient.
- Wordmark sits in **Midnight on light**, **white on dark**. Never gradient.
- Clear space = one terminal stroke (≈ 0.18× mark height) on every side.

## Don'ts
- No italics in product chrome.
- No drop shadows on the logomark.
- No gradient backgrounds for full pages — gradient is a brand moment, not wallpaper.
- No emoji in product chrome (only in user-generated content).
- No new color values — extend tokens, don't invent hex codes.
