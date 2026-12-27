---
name: ib-pebble-cut-font
description: "Asset-usage skill for Pebble Cut, a chunky relaxed hand-painted gouache display font by intobrand (42 glyphs: A-Z, 0-9, & . ! ? - /). Use when applying Pebble Cut webfont (.woff2/.ttf) or standalone single-letter SVGs to brand headlines, packaging, posters, badges, and web hero sections."
---

# Pebble Cut — Brand Display Font Usage Skill

Pebble Cut is a chunky, relaxed, hand-painted gouache all-caps display font (`42` glyphs: `A–Z`, `0–9`, `& . ! ? - /`; lowercase `a–z` automatically maps to uppercase). Includes `38` optical kerning pairs in both OpenType `GPOS` and TrueType `kern` tables.

## Using the finished files

The standalone Skill contains usage rules. Download the Source ZIP at https://intobrand.design/pebble-cut-source.zip for the paths below.
- `assets/fonts/pebble-cut.ttf` — Desktop font for Figma, Illustrator, Keynote, and print.
- `assets/fonts/pebble-cut.woff2` — Compressed webfont for websites and interactive apps.
- `assets/glyphs/` — 42 standalone single-color closed-path SVGs (`A.svg`–`Z.svg`, `0.svg`–`9.svg`, `ampersand.svg`, `period.svg`, `exclam.svg`, `question.svg`, `hyphen.svg`, `slash.svg`) for monograms, badges, drop caps, and typographic patterns.

## Mandatory Usage Rules
1. **Display-Only Minimum Size**: Use at `>= 48px` (web) or `>= 36pt` (print). **Never** use for body paragraphs, UI labels, or captions.
2. **Line Height & Tracking**: Set tight display line-height (`0.95` to `1.10`) and neutral-to-slightly-tight tracking (`-0.01em` to `+0.02em`).
3. **High-Contrast Pairing**: Pair with warm flat editorial surfaces (e.g., `#253B30` forest green + `#F6F2DE` cream, or `#F8F5ED` off-white + `#1A1E1C` ink / `#CC4834` terracotta). Pair body copy with a clean geometric or humanist sans-serif (e.g., Inter, Plus Jakarta Sans).
4. **Do Not Invent New Glyphs**: The Source ZIP contains verified static font files and 42 standalone SVGs. Do not attempt to synthesize unsupported characters or scripts in this style.

## Web Integration (`@font-face`)
```css
@font-face {
  font-family: 'Pebble Cut';
  src: url('./assets/fonts/pebble-cut.woff2') format('woff2'),
       url('./assets/fonts/pebble-cut.ttf') format('truetype');
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

.brand-hero-title {
  font-family: 'Pebble Cut', sans-serif;
  font-size: clamp(3rem, 7vw, 6.5rem);
  line-height: 1.02;
  letter-spacing: 0.01em;
}
```
