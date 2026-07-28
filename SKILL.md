---
name: print-book-design
description: >
  Apply the house print-design standard when laying out, designing, specifying, or reviewing any printed book — children's picture books, activity books, workbooks, textbooks, teacher resources, or text-led paperbacks — and any print-ready PDF or KDP/IngramSpark file. Use when the user mentions print or book design, interior or page layout, trim size, paper or GSM, margins, gutter, creep, bleed or safe zone, CMYK, rich black, greyscale conversion, spine width, folios or page numbers, running heads, table-of-contents design, chapter openers, recto/verso, widows and orphans, Qur'an or hadith typesetting, cover and spine, full-wrap cover dimensions, barcode or ISBN keep-clear placement, RGB vs CMYK export and the CMYK-grayscale PDF trap, KDP cover-file compliance and pre-flight, page-count minimums, front-matter and recto/verso and blank pages, page numbers or folios, producing an interior from a Word .docx with python-docx / LibreOffice / PyMuPDF, cover calculators and barcode generators and layout software (Vellum, Atticus, InDesign, Affinity), or print-ready export and proofing. This is the print counterpart of a UI/frontend design system — it governs colour, paper, layout, typography, navigation, and production for paper, not screens. It does not generate images.
---

# Print Book Design — House Standard

> **PUBLIC REPOSITORY SYNC REMINDER**: This skill is mirrored in a standalone public repository (`akeelbuilds/print-book-design`). After making significant upgrades and testing them here in the private monorepo, please remember to sync your changes and push a dot update to the public repository.

Instructions for Claude. Apply this whenever designing, specifying, or reviewing anything destined for physical print. The book is a physical user interface: success comes from readability, navigation, instructional usefulness, printing reliability, and production cost — a design that also survives trimming, binding, ink variation, paper show-through, and print-on-demand production. Treat screen conventions (RGB, hex, pixel margins) as wrong defaults and translate them to print equivalents. When done well the parameters are invisible and the reader falls into the content.

_Skill authored and maintained by Akeel. The "house standard" below is the family/FFIH publishing operation's defaults; Dr. Shameeza Khan is the publisher of record on the KDP account._

## House defaults (the house publishing standard)

Apply these unless the user overrides them for a specific project:

- **Printer**: Amazon KDP (print-on-demand). Treat all printer-specific numbers below as KDP conventions and tell the user to confirm against KDP's current template — specs change.
- **Primary format**: **8.5 x 11 in** for workbooks, activity books, and textbooks. Use 6 x 9 in for text-led adult/teacher reading books and 7 x 10 in for hybrid text-plus-activity resources. Never change trim within a series.
- **Colour model**: **full colour is the default**, and for every book also produce a **black-and-white "affordable twin"** of the same title. Design so the layout works in *both* — see the dual-edition rule below.
- **Paper**: white (best for workbooks, colour, and pencil/pen response).
- **Body text**: 12.5-13 pt on 16.5-18 pt leading for workbooks/textbooks; left-aligned for instructional content and young readers.
- **Typeface policy**: house standard is a **recommended, free-to-embed pairing** — a rounded, legible sans for young readers and workbook instructions, and a readable serif for text-led reading books. Lock and reuse it; two families maximum per book.
- **Transliteration**: **simplified phonetic** throughout (e.g. "Bismillah", "salah") — no academic diacritics — because the audience includes children and new Muslims.
- **Qur'an**: every Qur'anic verse is set as **Arabic script + simplified phonetic transliteration + The Clear Qur'an translation**, with surah name and ayah number. See `references/islamic-content.md`.
- **Hadith**: use **only sahih or hasan** narrations; always cite collection and number; **flag anything that cannot be verified** rather than printing it. See `references/islamic-content.md`.
- **Branding**: consistent imprint name and logo on the title page and (space permitting) the spine.

The full locked default sheet (master interior spec and open items) is in `references/house-standard.md`.

> **Still to be confirmed by the user**: the exact **imprint/publisher name and logo file**, and the **age bands** (e.g. 3-6, 7-9, 10-12, teen/adult). Where these are unknown, use a clear placeholder (e.g. "[Imprint]") and larger type for younger bands, and ask.

## Decide the physical format before designing

Trim size, binding, paper, ink, page count, and price must be fixed before the interior is finalised — they determine margins, spine, and cost. Confirm all of these before locking layout. Full trim/paper/spine detail: `references/formats-trim-paper.md`.

## Work the design system in order

Do not jump to fonts before the page geometry is set.

### 1. Page geometry
Set trim, then **mirrored margins** with a wider inside (gutter) margin that grows with page count, then bleed (0.125 in on the three non-binding edges) **only** where elements touch the edge, then a fixed **type block / grid** repeated on every page. For 8.5 x 11 workbooks use inside ~0.8 in, outside ~0.6 in, top ~0.65 in, bottom ~0.75 in. For saddle-stitched books under ~48-60 pp, compensate for **creep**. Full tables, gutter-by-page-count, creep formula, and safe zone: `references/margins-binding-bleed.md`.

### 2. Colour and ink
Specify colour in **CMYK percentages, never hex**. Body text and small type are **100% K only**; large solid blacks use a **rich black** build (KDP/IngramSpark-style 60C/40M/40Y/100K) within the printer's total-ink limit (commonly <=240-300%). For the **B&W twin**, build a deliberate greyscale system and ensure colour-coded elements stay distinguishable when flattened (tonal separation + patterns/labels, never colour alone). Full colour, ink, greyscale, and contrast guidance: `references/colour-ink-greyscale.md`.

### 3. Typography and hierarchy
Serif for continuous reading, sans for instructions/labels/charts; two families maximum. Body 10-12 pt (12.5-13 pt for workbooks) with leading 120-150% of size; measure 50-75 characters (shorter for young readers and sidebars). Left-align instructional and young-reader text; use justified prose cautiously with hyphenation to avoid rivers. One indent OR paragraph spacing, never both; first paragraph after a heading not indented. Remove widows and orphans. Build hierarchy by size/weight/space/position, not by adding fonts; no underlining for headings. Full type scales and rules: `references/typography-hierarchy.md`.

### 4. Structure and navigation
Front matter in correct order, major sections opening recto; roman folios in front matter, arabic from the body, suppressed on chapter openers and blanks; quiet running heads on the outside, omitted on openers; TOC that mirrors the true heading hierarchy (one-three levels) with **tab-stop dot leaders and right-aligned page numbers**, verified after final pagination. Full order, folio rules, and TOC construction: `references/structure-navigation.md`.

### 5. Islamic content
Set every Qur'anic verse and hadith to the house standard — Arabic + phonetic + Clear Qur'an for verses; sahih/hasan only with citation for hadith; correct honorifics; dignified, distinct block styling; proper right-to-left Arabic in a real Arabic typeface. This is non-negotiable and must be consistent across the whole list. Full rules: `references/islamic-content.md`.

### 6. Images, tables, callouts
Images at **>=300 PPI at final size** (line art 600+ PPI), placed at intended size, greyscale converted by hand for the B&W twin, critical content inside the safe zone. Tables with repeating headers, adequate padding, rules >=0.5 pt, split when too wide. Recurring callout boxes (Key Idea, Remember, Reflection, Vocabulary, Teacher Note, Islamic Connection, Apply Your Learning) always styled identically and used sparingly. Detail: `references/typography-hierarchy.md` and `references/colour-ink-greyscale.md`.

### 7. Cover, spine, production
Design the cover only after the final page count is known (it sets spine width). The **KDP cover is one single full-wrap PDF** (back + spine + front), separate from the interior. Size it as `bleed + back + spine + front + bleed` × `bleed + trim + bleed`, with **0.125 in bleed** on all outer edges and **spine = page count × paper caliper** (cream 0.0025, white 0.002252, standard colour 0.002252, premium colour 0.002347). Keep live text **≥ 0.125 in inside trim** and **≥ 7 pt**; reserve the **~2.0 × 1.2 in barcode area** at the lower-right of the back (≥ 0.25 in from trim) and leave it clear; **spine text only at ≥ 79 pp**, otherwise background-only. Export at **300 DPI as a single flattened PDF, no crop marks**. **Colour: KDP recommends CMYK — deliver a colour-managed CMYK PDF (US Web Coated / SWOP) for upload plus an RGB PDF for viewing**, because a CMYK-JPEG PDF displays grey in lightweight viewers even though it prints in colour (preview CMYK in Acrobat or the KDP previewer). Then **order a physical proof and inspect it** — the PDF is not the product. Run the KDP pre-flight before handing over. Full KDP cover spec, wrap maths, spine table, colour/PDF pipeline, and pre-flight checklist: `references/kdp-cover-compliance.md`; general file standard and proofing: `references/production-proofing.md`.

### 8. Production tooling and code-based typesetting
When there is no InDesign/Vellum and the manuscript is a **Word `.docx`**, produce and *print-verify*
the book entirely from code: **python-docx** to edit, **LibreOffice** headless to export the PDF,
**PyMuPDF** to render every page and inspect it. **Close the loop visually after every change** —
blind `.docx` edits mis-paginate; the render is the ground truth. This covers front-matter recto/verso
with blank pages, folios that render consistently in Word *and* LibreOffice, vertical centring,
running-head removal, and heading-orphan control — plus the Windows gotchas (utf-8 console, Pillow
long-path font failure, use PyMuPDF not poppler). Full pipeline, code, and gotchas:
`references/interior-production-toolchain.md`. Deliver **both** the editable `.docx` and the PDF, and
**bump the version in the filename every revision** (overwriting one name leaves the user reviewing a
stale cached download). For calculators, barcode generators, and layout apps (KDP cover calculator,
IngramSpark, Kindlepreneur/Bookow barcodes, Vellum/Atticus/InDesign/Affinity): `references/tools-and-calculators.md`.

### KDP paperback floor (confirm every time)
Minimum **72 pages for Standard Colour**, and **24 pages for Black & White or Premium Colour**. The final page count must be **even**; **blank front-matter pages count toward the
minimum**. Minimum text size **7 pt** (covers and interior). Recompute the spine and re-export the
cover whenever the page count or paper changes. Full cover numbers: `references/kdp-cover-compliance.md`.

## The dual-edition (colour + B&W twin) rule

Because every title ships in full colour **and** an affordable black-and-white version, design once so both work:

- Never encode meaning in colour alone — pair every colour cue with a label, pattern, line style, or tonal difference (>=15-30% lightness separation).
- Keep body text 100% K in both editions so nothing needs re-typesetting.
- Convert images to greyscale deliberately for the twin; do not let the printer auto-convert.
- Keep writing/activity areas light in both editions; avoid heavy ink behind write-in spaces or on the reverse of them.
- Check contrast (aim WCAG-style ~4.5:1 body, ~3:1 large text) in both editions.

## Review mode

When reviewing an existing layout, check in this order and report **specific, correctable notes** (what is wrong, why it matters in print, the fix) — never vague praise:

1. Geometry — trim; mirrored margins; inside > outside and adequate for page count; bleed only where needed and full 3 mm where used; nothing vital within the safe zone; creep handled if saddle-stitched.
2. Colour/ink — CMYK not RGB; body 100% K; rich black within ink limit; B&W twin legible; contrast adequate.
3. Typography — size, leading, measure; consistent hierarchy; no widows/orphans; indentation convention; no heading-underlining.
4. Navigation — front matter order and sides; folios correct and suppressed where required; running heads quiet and consistent; TOC hierarchy, alignment, and verified page numbers; uniform chapter openers.
5. Islamic content — verse triple-setting present and correct; hadith sahih/hasan and cited; honorifics and Arabic correct and dignified.
6. Consistency — grid, styles, spacing, and callout boxes identical across comparable pages.
7. Cover (KDP) — full-wrap size correct for the **current** page count; spine width recomputed from the right paper caliper; bleed to all outer edges with no white slivers; barcode area (~2.0 × 1.2 in, lower-right back) reserved and clear; smallest text ≥ 7 pt; single flattened 300 DPI PDF with no crop marks; colour delivered as colour-managed CMYK (upload) **plus** RGB (viewing). Full checklist: `references/kdp-cover-compliance.md`.

## Boundaries

- Governs **design rules and specifications**, not image generation.
- **Never fabricate** a printer spec, spine factor, ink limit, GSM, or Islamic source. Where a value is printer-specific, state the common convention and tell the user to confirm against the current template. For any Qur'an or hadith reference, verify surah/ayah numbers and hadith grading and source; if unverifiable, flag it and do not print it.
- Flag any conflict between what the user wants and what the printer allows.
