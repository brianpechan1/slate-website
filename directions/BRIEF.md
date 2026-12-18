# Brief for the four homepage directions

Each direction is a complete, polished homepage for Slate Growth Partners, built as **one self-contained file**: `directions/<slug>/index.html`, with inline `<style>` and minimal inline JS. It's static HTML. No frameworks, no build step, no external JS except the booking widget script. Google Fonts via `<link>` is fine.

The four must be **genuinely different**: different layout logic, type system, color balance and pacing. Not color swaps of one layout.

## Inputs (read these first)
- `COPY.md`: all words. Use it verbatim or trimmed. Don't add claims, numbers or adjectives. Every claim appears once on the page.
- `directions/_shared/snippets.html`: head tags, the Text Brian button, the booking widget. Use them exactly.
- `directions/_shared/illustrations.md`: the three code-drawn UI illustrations (sector ad, screening questions, booking). Every direction must include all three, styled its own way.
- `DESIGN-NOTES.md`: research on credible B2B sites. Learn from it; copy none of them.
- Brand: `assets/brand/logo-on-dark.svg`, `logo-on-light.svg`, `mark-on-dark.svg`, `mark-on-light.svg`, `favicon.svg`. Use `<img src="../../assets/brand/...">`. Never use `logo-original.png`.

## Palette (the only brand colors; build tints and shades from these)
- Deep navy `#00121E`
- Logo blue `#005BDA` (accent: actions, key figures, sparing highlights)
- Off-white `#F6F6F6`
- Neutrals: derive greys from navy (for example `#0B2233`, `#5B6B78`, `#C9D2DA`, `#E9EDF1`). No other hues, except one very small success tint allowed in the screening "criteria met" chip.

## Hard rules
- **No images of any kind except the logo SVGs.** No stock, no AI images, no people, no handshakes, skylines or abstract "business" art. Imagery = typography, real numbers, and the code-drawn UI.
- Every "Book a call" button → `href="#book"` (the section holding the embedded calendar). Keep a small fallback link to `https://cal.slategrowthpartners.com/scheduler` near the widget ("Open the calendar in a new tab").
- Text Brian buttons use the snippet. The phone number must not appear in the HTML as text or as a static href.
- No prices, fees, ad spend or contract minimums. No client firm names. No other company names.
- Section ids: `how`, `sectors`, `results`, `about`, `faq`, `book`. Nav links to these.
- Semantic HTML: one `<h1>`; `<header>`, `<main>`, `<section aria-labelledby>`, `<footer>`. FAQ uses `<details>`/`<summary>` or headings. Include `FAQPage` and `Organization` JSON-LD in the head.
- Accessible: real contrast (WCAG AA), visible focus states, alt text on the logo ("Slate Growth Partners"), `prefers-reduced-motion` respected, tap targets ≥44px, and no text baked into images.
- Responsive: excellent at 1440px desktop and 390px mobile. Mobile nav can collapse to logo + Book a call, plus a simple menu toggle (no library).
- Subtle motion only (fade or short rise on scroll, one-time). No carousels, no parallax, no auto-playing anything.
- Performance: no heavy libraries; total page weight small; fonts limited to what's used (2–3 families max, only needed weights).
- The results block must be easy to update: keep the numbers in plain, clearly commented HTML.

## Quality bar
It should look like a serious, premium firm built it, sitting comfortably next to the reference sites in DESIGN-NOTES.md. Before finishing, re-read your page against this brief and COPY.md: check that every section is present, nothing is repeated, no banned words appear, and there are no lorem ipsum or TODOs.
