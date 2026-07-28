# Cover, spine, print-ready file, and proofing

## Cover and spine
Design the cover only after the **final interior page count** is fixed — page count x paper caliper sets the spine width (KDP/IngramSpark provide templates). Front-cover hierarchy: title, central promise/visual, subtitle, series/audience, author, imprint. The title must read at online **thumbnail** size.
- **KDP full-wrap:** the KDP cover is **one single PDF** (back + spine + front) sized `bleed + back + spine + front + bleed` × `bleed + trim + bleed` with **0.125 in bleed** all outer edges. For the exact KDP cover spec — wrap maths, spine-caliper table, safe area, 7 pt minimum, barcode keep-clear, colour/PDF pipeline, and pre-flight checklist — see **`kdp-cover-compliance.md`**.
- **Spine**: title, author, imprint mark if space allows; don't crowd it. **KDP allows spine text only at ≥ 79 pages** (IngramSpark ≥ 48); below that keep the spine background-only. Leave ≥ 0.0625 in safety around any lettering. English spine text reads **top-to-bottom** (rotate 90 deg clockwise).
- **Back cover**: concise reader-focused description, audience, benefits/outcomes, brief author credibility, imprint, and a reserved **barcode area** — KDP **~2.0 x 1.2 in**, lower-right, ≥ 0.25 in from trim; leave it clear (KDP overlays the barcode).
- **Finish**: gloss = stronger/darker artwork, common for textbooks, children's, non-fiction; matte = understated, common for novels.

## Print-ready file standard (cross-platform master)
- One complete **interior PDF**, **single pages** (not spreads).
- Correct trim; bleed applied **only where required**; **no crop or registration marks**.
- **All fonts embedded** (including the Arabic face).
- Images **>=300 PPI** at final size; transparency flattened/handled.
- Colour converted to the printer's spec/profile. For **KDP** the cover is best delivered as a **colour-managed CMYK PDF** (US Web Coated / SWOP) for upload **plus an RGB PDF** for viewing — a CMYK-JPEG PDF displays grey in lightweight viewers though it prints in colour (preview CMYK in Acrobat / the KDP previewer). KDP also accepts RGB. See `kdp-cover-compliance.md`.
- Cover supplied as a **separate single full-wrap PDF** (back + spine + front), flattened, 300 DPI, no crop marks, ≤ 650 MB.
- No accidental blank pages; **even** final page count (**KDP minimum 24 pp**); nothing outside the page boundary.
- IngramSpark requires PDF/X-1a:2001 or PDF/X-3:2002; KDP also expects embedded fonts and retained resolution.

## Physical proofing is mandatory
The PDF is not the product — the printed book is. Order a printed proof and inspect: trim accuracy; gutter comfort; text size; ink density; colour shift; photo quality; show-through; writing space; pencil/pen and highlighter performance; page curl; cover alignment; spine centring; barcode placement; stray blanks; headers/folios; and whether any content disappears into the binding. For workbooks, **actually do several activities** in the proof — write near the gutter, erase pencil, highlight, and check the reverse side. Also proof the **B&W twin** separately.
