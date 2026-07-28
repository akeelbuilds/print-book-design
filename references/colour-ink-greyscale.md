# Colour, ink, greyscale, and contrast

## CMYK reality
Print is subtractive CMYK ink on reflective paper; screens are additive RGB light. CMYK's gamut is smaller, so neon/electric RGB colours cannot reproduce and shift duller. Specify colour as **CMYK percentages, never hex**. Continuous tone is simulated by halftone dots. Use ICC profiles and calibrated proofing to predict conversion.

## Prepress Image Handling & CMYK Conversion
- **Convert Before Layout**: When handling raw RGB photos or illustrations, always convert them to CMYK *before* placing them into the layout software. This prevents unexpected out-of-gamut color shifts during the final PDF export.
- **ICC Profiles**: Use a standardized ICC profile for the conversion. For Amazon KDP and most POD printers, **US Web Coated (SWOP) v2** or **GRACol** are safe bets unless the printer explicitly requests Fogra39.
- **Resolution**: All raster images must be placed at an effective resolution of **>= 300 PPI** at their final printed size. Line art and 1-bit monochrome images should be >= 600 PPI (ideal 1200 PPI) to prevent jagged edges.

## Two blacks
- **Standard black = 100% K (0/0/0/100)**: mandatory for all body text, small type, barcodes, fine lines. Four-colour small text shows a coloured halo on any registration error.
- **Rich black**: for large solid backgrounds, heavy borders, big display only. Layer colour under the K, e.g. **60C/40M/40Y/100K** (IngramSpark's recommended build; 100% K for text at 24 pt and below). Watch **Total Ink Coverage** — keep under the printer's limit (IngramSpark ~240%; others 240-300%). Never 400% (100/100/100/100) or registration black — it smears, sticks, and won't dry.

## KDP colour options
- **Standard colour** (lighter white paper): high-page-count books with fewer images, cost-sensitive. **Requires a minimum of 72 pages.**
- **Premium colour** (heavier white paper): image-heavy books needing sharpness/richness. **Requires a minimum of 24 pages.**
- **Black ink** on white/cream/eligible groundwood. **Requires a minimum of 24 pages.**
Colour books print on white paper; standard colour is paperback-oriented. Because colour raises unit cost, decide it during pricing, not after design.

Practical mapping: **B&W** for puzzle/writing workbooks, teacher resources, text-led books; **standard colour** for long textbooks using colour mainly for navigation; **premium colour** for children's/illustrated/photographic books.

## Full-colour discipline
Colour must aid comprehension or engagement, not merely decorate. Use for meaningful diagrams, maps, categories, navigation, age-appropriate appeal. A disciplined palette: one dominant brand colour, one secondary, one accent, neutral greys, black text. Don't give every chapter a different bright colour unless it serves navigation.

## Greyscale / the B&W twin
A colour design can collapse in greyscale: distinct hues (red vs blue) can share the same lightness and merge into one grey, destroying charts.
- Engineer **tonal separation** from the start: **>=15-30% difference in lightness/saturation** between adjacent elements.
- Build a controlled tonal system: 100% K primary text; 70-80% K secondary headings; 35-50% K borders/secondary; 10-20% K background panels. Test physically — presses/papers render light tints differently; keep lightest useful tint ~K10-15.
- **Convert images to greyscale yourself** (adjust contrast/brightness); don't let the printer auto-convert colour photos.
- Replace colour-coded categories with patterns, line styles, direct labels, or symbols.
- Keep write-in pages light on ink; avoid dark, ink-heavy artwork on the reverse of writing activities. Heavy one-sided coverage may need heavier paper.

## Contrast / accessibility
Although WCAG is a digital standard, its thresholds are a good conservative test for print: **~4.5:1 for normal text, ~3:1 for large/bold text**. Never convey meaning by colour alone. Dark high-density ink on a high-reflectance background reads best; avoid pale grey text and low-contrast reversed type. Check with colour-blindness simulation (deuteranopia/tritanopia) in prepress.
