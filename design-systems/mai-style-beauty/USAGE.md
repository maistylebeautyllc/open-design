# Mai Style Beauty Usage

Package guide for OpenDesign agents producing work for Mai Style Beauty LLC and MaiRenew™ Consulting.

## Read Order

1. Read this file first to understand the package contract.
2. Read `DESIGN.md` for brand essence, palette roles, typography voices, voice and copy, and anti-patterns.
3. Paste `tokens.css` into the first artifact `<style>` block before writing component CSS.
4. Use `components.manifest.json` for the compact component inventory; open `components.html` when exact selectors or states matter.
5. Use `assets/logo.jpg` for the official logo; follow the Logo rules in `DESIGN.md`.
6. Inspect `preview/` pages when a visual sanity check is useful.

## Design Highlights

- Cream (`--bg`) and champagne (`--surface-warm`) surfaces with espresso ink.
- Wine burgundy (`--accent`, `#7a1f2b`) is the single action color and the color of the word "YOU." in the tagline.
- Antique gold (`--meta`, `#7d5c1c`) and gold-foil hairlines (`--border`) are detail colors only.
- Engraved roman-capital display type, clean geometric body type, and one optional script phrase.
- Tagline: "Return To YOU." — mission line: "Beauty. Confidence. Wellness. Purpose."

## Do

- Preserve the schema token names exactly so cross-brand switching stays reliable.
- Use `--accent` for one primary action per view, links, and focus states.
- Use gold hairlines, a centered diamond divider, and line icons for ornament.
- Keep layouts centered and framed, with generous whitespace and warm photography.
- Write copy in a warm, direct, affirming second-person voice.

## Avoid

- Avoid raw hex values outside the copied `:root` token block.
- Avoid cool grays, pure white pages, and pure black text.
- Avoid gold fills on buttons or large panels, and gold body text.
- Avoid using script type for anything except a short tagline phrase.
- Avoid adding new component recipes that are not represented in `components.html` or `DESIGN.md`.
