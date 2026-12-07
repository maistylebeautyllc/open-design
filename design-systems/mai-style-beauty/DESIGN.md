# Mai Style Beauty

> Category: Beauty & Wellness
> Warm, golden, and intimate: a hair, beauty, and wellness studio brand that pairs cream and champagne surfaces with wine-burgundy and antique-gold detailing. Covers both Mai Style Beauty LLC and its MaiRenew™ Consulting practice.

## 1. Brand Essence

Mai Style Beauty is a hair and beauty specialist studio; MaiRenew™ Consulting is its coaching and wellness practice. The brand promise is **"Return To YOU."**: helping women come back to themselves through beauty, confidence, wellness, and purpose.

- **Feeling:** a private salon at golden hour. Warm, unhurried, personal, quietly luxurious.
- **Personality:** confident without being loud; nurturing without being soft-focus; premium without being cold.
- **Mission line:** "Beauty. Confidence. Wellness. Purpose. Every experience. One mission."
- **Audience:** women seeking hair services, makeup artistry, skincare solutions, and wellness & care, and women seeking personal renewal through MaiRenew coaching.

## Logo

The master logo is `assets/logo.jpg` (640×640, circular lockup on cream). It combines the painted portraits, the "MAI STYLE BEAUTY LLC" wordmark, the "Hair & Beauty Specialist" line, the four service icons, and the MaiRenew™ Consulting "Return To YOU." tagline inside a gold-foil ring.

- Use the full circular logo for profile images, social avatars, hero badges, and print.
- Show it on cream (`--bg`) or ivory (`--surface`) only; never on burgundy, photos, or dark backgrounds.
- Keep clear space of at least 10% of its diameter on every side; do not crop the gold ring.
- Minimum display size 160px wide; below that, set the wordmark "MAI STYLE BEAUTY" in `--font-display` instead.
- Do not recolor, stretch, rotate, add shadows to, or redraw the logo.

## 2. Color

The palette comes straight from the logo: cream paper, champagne glow, espresso ink, wine-red hair highlights, and gold-foil linework.

| Role | Token | Value | Use |
| --- | --- | --- | --- |
| Cream | `--bg` | `#f7efe3` | Page background, the "paper" of every layout |
| Ivory | `--surface` | `#fffaf2` | Cards, inputs, booking panels |
| Champagne | `--surface-warm` | `#f0e2c8` | Feature bands, service tiles, quote blocks |
| Espresso | `--fg` | `#1c1512` | Headlines and body copy |
| Cocoa | `--fg-2` | `#4a3a30` | Lead paragraphs, secondary copy |
| Taupe | `--muted` | `#6f5d50` | Captions, helper text |
| Antique gold | `--meta` | `#7d5c1c` | Eyebrows, small caps labels, ornaments, dividers |
| Gold-foil line | `--border` | `#e2cfa9` | Hairline borders and frame rings |
| Wine burgundy | `--accent` | `#7a1f2b` | Primary actions ("Book now"), the word **YOU**, links, focus |

- Burgundy is the only action color. Use it for one primary CTA per view and for the emphasized word in the tagline.
- Gold is a *detail* color: thin rules, ornaments, eyebrow labels, icon strokes, frame rings. Never fill large areas with gold and never set body text in gold.
- Gold-foil sparkle (scattered dots, shimmer gradients) is allowed only in hero art, social graphics, and print — not behind running text or form controls.
- Text contrast: espresso on cream ≈ 16:1; burgundy on cream ≈ 9:1; antique gold ≈ 5.4:1 on cream and ≈ 4.8:1 on champagne (keep gold text at 12px+ and semibold or uppercase).

## 3. Typography

Three voices, mirroring the logo lockup:

1. **Engraved display** — `--font-display` (Cinzel / Trajan-style roman capitals, falling back to Cormorant Garamond and Georgia). Used for the wordmark, section titles, and service names. Set in uppercase or title case with open tracking (`--tracking-display: 0.04em`).
2. **Clean body** — `--font-body` (Jost / geometric sans). Used for paragraphs, UI labels, prices, and forms. Small labels are uppercase with `0.18em` tracking, echoing "HAIR & BEAUTY SPECIALIST".
3. **Signature script** — an optional flowing script (for example "Pinyon Script" or "Great Vibes") reserved for the tagline phrase *"Return To"* and short sign-offs. At most one script phrase per view, never below 28px, never for UI.

- Scale: 12 / 14 / 17 / 20 / 28 / 40 / 56 / 76 px.
- Headline weight 500–600 (engraved, not heavy). Body 400; labels 500.
- The tagline lockup is: script "Return To" + display serif "YOU." in burgundy, followed by a small gold ™ or heart ornament.

## 4. Layout & Composition

- **Centered, framed compositions.** The logo is a circle framed by a gold ring; layouts echo this with centered hero stacks, generous margins, and thin gold frame rules.
- Hero pattern: portrait photography on one side (warm-lit, burgundy hair tones), centered wordmark + specialty line + CTA on the other.
- Service grids use 4 columns (Hair Services, Makeup Artistry, Skincare Solutions, Wellness & Care) separated by thin vertical gold rules, each with a line icon above an uppercase label.
- Section rhythm: 120px desktop / 84px tablet / 60px phone. Max content width 1160px.
- Use symmetric whitespace before borders or shadows. Prefer one gold hairline divider with a small diamond or flourish at its center.

## 5. Imagery & Iconography

- Photography: warm golden-hour light, cream or blush backdrops, rich dark hair with burgundy highlights, natural skin texture, real clients over stock where possible.
- Illustration style: soft painted portraiture in the logo's style may be used for campaigns; keep it on cream.
- Icons: thin single-weight line icons (1.25–1.5px) in antique gold — a hair silhouette, a makeup brush, a serum bottle, a lotus. No filled or multicolor icons.
- Ornaments: small four-point sparkles, a centered diamond on a divider, a gold heart under the tagline. Use sparingly — one ornament per block.

## 6. Components

- **Buttons:** primary = burgundy fill, ivory text, pill or 12px radius, uppercase tracked label ("BOOK NOW"). Secondary = ivory fill with gold hairline border; hover turns border and text burgundy.
- **Service tile:** champagne surface, gold line icon, uppercase label, one-line description, price in body font.
- **Booking panel:** ivory card, gold ring, large radius (28px), soft raised shadow, inputs with gold borders and burgundy focus ring.
- **Testimonial:** champagne quote block, display-serif pull quote, client first name + service in gold small caps.
- **Badge / status:** small uppercase gold label with a dot ("NOW BOOKING", "NEW CLIENT SPECIAL").
- **Divider:** gold hairline with a centered diamond or sparkle.

## 7. Motion & Interaction

- Gentle and assured: 220ms enter, 140ms exit, ease `cubic-bezier(0.23, 1, 0.32, 1)`.
- Buttons lift 1px on hover; cards gain the raised shadow. No bounces, no spins.
- A slow shimmer across gold elements is allowed in hero art only, and must respect `prefers-reduced-motion`.
- Focus-visible always shows the burgundy focus ring.

## 8. Voice & Copy

- Speak to her directly, warmly, in second person: "Let's bring you back to you."
- Short, affirming sentences. Lead with how she will feel, then what the service is.
- Core vocabulary: renew, return, confidence, glow, care, ritual, purpose, yourself.
- Always write the trademarks as **MaiRenew™** and **Return To YOU.™**; the company name is **Mai Style Beauty LLC** (use "LLC" in footers and legal lines, not headlines).
- CTAs: "Book Your Appointment", "Begin Your Renewal", "Reserve Your Consultation".

## 9. Anti-patterns

- No cool grays, pure white (#ffffff) pages, or pure black text — everything stays warm.
- No neon, pastel pink, or millennial-blush palettes; burgundy and gold carry the color.
- No heavy/bold condensed sans headlines; the display voice is engraved and spaced.
- No more than one script phrase per view; never script for body, buttons, or forms.
- Do not fill buttons or large panels with gold, and do not set body copy in gold.
- No discount-store visual language (starbursts, red "SALE" stamps, crowded layouts).
