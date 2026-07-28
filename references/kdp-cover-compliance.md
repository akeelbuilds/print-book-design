# KDP cover compliance (full-wrap paperback)

> Authoritative figures below follow **Amazon KDP's** current paperback cover spec. KDP can change
> specs — confirm against the live KDP cover calculator/template for the exact book. Never fabricate
> a number; if unsure, state the convention and tell the user to verify.

The KDP **cover** is uploaded as **one single PDF** containing back + spine + front as a continuous
full wrap (this is separate from the interior PDF). Get every item below right and the file passes
KDP pre-flight and prints as intended.

## 1. Full-wrap dimensions (the math)

```
Cover width  = bleed + back-cover width + spine width + front-cover width + bleed
Cover height = bleed + trim height + bleed
```

- **Bleed = 0.125 in (3.2 mm)** on all four outer edges (top, bottom, and both outer sides). The
  spine has no bleed.
- Back and front cover width each = the book's **trim width**.
- **Worked example — 5 × 8 in, 24 pp, cream:**
  spine = 24 × 0.0025 = **0.06 in**;
  width = 0.125 + 5 + 0.06 + 5 + 0.125 = **10.31 in**;
  height = 0.125 + 8 + 0.125 = **8.25 in**.
  At 300 DPI that is **3093 × 2475 px**.

## 1b. Hardcover (Case Laminate) dimensions

Hardcovers require more complex math because the cover must wrap around heavy boards and fold into a hinge. **Do not use paperback math for hardcovers.**

```
Cover width = wrap/bleed + back board + hinge + spine width + hinge + front board + wrap/bleed
Cover height = wrap/bleed + board height + wrap/bleed
```

- **Wrap/Bleed = 0.59 in (15 mm)** on all four outer edges. This is much larger than paperback bleed because it folds *over* the board to the inside.
- **Hinge = 0.39 in (10 mm)** on both sides of the spine.
- **Board Width = trim width - 0.0625 in**. (Example: A 6x9 book has a 5.9375 in board width).
- **Board Height = trim height + 0.25 in**. (Example: A 6x9 book has a 9.25 in board height).
- For Case Laminate, confirm precise board and hinge measurements using the KDP/IngramSpark Cover Calculator, as board thickness limits vary.

## 2. Spine width formula (by paper)

`spine width (in) = page count × per-page caliper`

| Paper / ink | Per-page caliper (in) |
|---|---|
| Black ink, **white** paper | 0.002252 |
| Black ink, **cream** paper | 0.0025 |
| **Standard** colour | 0.002252 |
| **Premium** colour | 0.002347 |

- **Recompute the spine and re-export the cover whenever the interior page count or paper changes.**
- **Spine text:** KDP allows spine text only at **≥ 79 pages**, and needs ≥ 0.0625 in (1.6 mm) clear
  on each side of the text plus ≥ 0.0625 in variance around the fold. Below that, the spine is
  **background only** (no text). English spine text reads top-to-bottom (rotate 90° clockwise).

## 3. Safe area, bleed, and text

- Keep all **live text and essential art ≥ 0.125 in inside the trim** (KDP minimum). House practice:
  use a **0.25 in safe margin** for comfort.
- Background art must **extend fully into the 0.125 in bleed** on the outer edges — no white slivers
  at the trim.
- **Minimum font size 7 pt** for any text on the cover. At 300 DPI, points = pixels × 0.24 (so 7 pt
  = ~29.2 px; use ≥ 30 px). Check the smallest captions/credits/dates.

## 4. ISBN / barcode keep-clear

- KDP places the barcode automatically in the **lower-right of the back cover**. Reserve a clear
  area **~2.0 × 1.2 in**, positioned **≥ 0.25 in from the trim edges**, with nothing important in it.
- **Do not print your own barcode box or placeholder** on the upload file unless the user supplies
  their own barcode — leave the area blank (or, on a dark cover, KDP overlays a white box itself).

## 5. Colour and the PDF that actually displays

- **Resolution: 300 DPI minimum** at final size (line art 600+).
- **File: one flattened PDF**, correct wrap size, **no crop/registration/bleed marks**, no layers/
  transparency, fonts embedded (moot if the art is rasterised). Max 650 MB (aim ≤ 40 MB).
- **Colour mode:** KDP **recommends CMYK and says to avoid RGB**, but KDP **accepts RGB** and
  converts on their end. Choose deliberately:

  **The CMYK-in-PDF grayscale trap (important):** if you export a CMYK PDF whose image is stored as
  a **CMYK JPEG**, many lightweight viewers (Windows Preview, browser PDF tabs, some Mac viewers)
  **cannot render CMYK and show it grey**. The file is fine and prints in colour; the *viewer* can't
  display it. It renders correctly in **Adobe Acrobat** and in **KDP's own online previewer**.

  **Recommended delivery — ship both:**
  1. **CMYK PDF** = the KDP upload. Convert with a real **colour-managed profile** (ICC), e.g. US Web
     Coated (SWOP), not a naïve library conversion (naïve CMYK desaturates/wanders). In Pillow:
     `ImageCms.profileToProfile(img, sRGB, SWOP_profile, renderingIntent=0, outputMode='CMYK')`.
  2. **RGB PDF** = a viewing copy so the user (and reviewers) can see the colour in any viewer. KDP
     also accepts this if they'd rather upload it.
  Label both clearly (…CMYK.pdf / …RGB.pdf) and tell the user to preview the CMYK in Acrobat / the
  KDP previewer.
- Body/interior small type is 100% K; large solid blacks use a rich black build within the ink limit
  (see `colour-ink-greyscale.md`). Covers may use full CMYK colour.

## 6. Page-count and trim gates

- **Minimum page count**: 72 pages for Standard Colour, 24 pages for Premium Colour and Black & White. Must be an even final page count.
- 5 × 8, 6 × 9, 8.5 × 11, etc. are standard KDP trims; a book **wider than 6.12 in or taller than
  9 in** is a **large-trim** (higher POD cost). See `formats-trim-paper.md`.

## 7. KDP cover pre-flight checklist

Run before handing over any cover:

- [ ] Wrap size = bleed + back + spine + front + bleed  ×  bleed + trim height + bleed (numbers shown).
- [ ] Spine width recomputed from **current** page count × correct paper caliper.
- [ ] Spine text only if ≥ 79 pp; otherwise background-only.
- [ ] Background bleeds fully to all outer edges; no white slivers.
- [ ] All live text ≥ 0.125 in inside trim (0.25 in house safe); nothing vital in the barcode zone.
- [ ] Smallest text ≥ 7 pt.
- [ ] Barcode area ~2.0 × 1.2 in reserved, lower-right back, ≥ 0.25 in from trim, left clear.
- [ ] 300 DPI; single flattened PDF; no crop marks; ≤ 650 MB.
- [ ] Colour delivered as colour-managed **CMYK** (upload) **+ RGB** (viewing); CMYK previewed in
      Acrobat/KDP previewer, confirmed in colour.
- [ ] Physical proof ordered and inspected (spine centring, cover alignment, colour shift, barcode).
      **The PDF is not the product.**
