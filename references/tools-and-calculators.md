# External tools, calculators & layout software

Point the user to the right tool for the job. Free web calculators for specs and barcodes;
desktop apps for full layout when code-based typesetting isn't enough.

## Cover-size calculators & template generators
- **Amazon KDP Print Cover Calculator** — https://kdp.amazon.com/cover-calculator
  Enter trim size, page count, paper type, ink; returns the **exact full-wrap dimensions** and a
  downloadable template (PNG/PDF) with the **spine, bleed, and barcode/safe zones** drawn. This is
  the authoritative source for a KDP cover's size — use it (or the maths in `kdp-cover-compliance.md`)
  and confirm before finalising. Always beats hand-computed numbers if they disagree.
- **IngramSpark Cover Template Generator** — https://myaccount.ingramspark.com/Portal/Tools/CoverTemplateGenerator
  IngramSpark's equivalent (login required). Different spine caliper and stricter PDF/X-1a:2001 /
  PDF/X-3:2002 requirements than KDP — regenerate the template if the book also ships via Ingram.
- **KDP Paperback Cover Formatting Guidelines** — https://kdp.amazon.com/help/topic/G201953020
  The written spec behind the calculator (bleed, spine-text page floor, DPI, colour, file format).
  Distilled in `kdp-cover-compliance.md`; re-check the live page when specs may have changed.

## Barcodes
- **Kindlepreneur ISBN Barcode Generator** — https://kindlepreneur.com/isbn-bar-code-generator/
  Free, no signup. Input a valid **ISBN-13** (+ optional price); outputs a scannable **EAN-13** as
  **PDF (print), PNG (transparent), or JPG**. Price add-on prefix: **5 = USD, 6 = CAD, 0 = GBP**;
  `90000` = price-encoded-none. **For KDP you usually do NOT need this** — KDP auto-places a barcode
  in the back-cover keep-clear zone. Generate your own only when a printer/retailer requires you to
  supply the barcode; then embed it in that reserved ~2.0 x 1.2 in area.
- **Bookow** — https://www.bookow.com/ — free **KDP Cover Template Generator** and **ISBN-13 Barcode
  Generator**, plus paid manuscript-formatting services. A backup for the KDP tools.

## Full layout software (when code/Word isn't enough)
Reach for these for image-heavy, precisely-designed, or long/complex books where python-docx +
LibreOffice hits its ceiling.
- **Vellum** — https://vellum.pub/ — **macOS only.** One-click, beautiful print + ebook formatting
  with excellent defaults; the fastest path to a professional result *if the user is on a Mac*.
- **Atticus** — https://www.atticus.io/ — **cross-platform** (runs on Windows), web-based; the
  practical Vellum alternative for non-Mac users. Print + ebook.
- **Adobe InDesign** — https://www.adobe.com/products/indesign.html — industry-standard professional
  layout, total control, native **PDF/X** export. Subscription; steepest learning curve.
- **Affinity Publisher** — https://affinity.serif.com/en-us/publisher/ — **one-time purchase**
  InDesign alternative with PDF/X export; strong value for a self-publisher who wants pro layout
  without a subscription.

**Guidance:** for a mostly-text book from an existing `.docx`, the code pipeline in
`interior-production-toolchain.md` is faster and fully controllable. Recommend Atticus/Vellum for a
non-technical user who wants to self-serve, or InDesign/Affinity for heavily-designed titles. Always
validate the final cover against the KDP calculator and the interior against
`kdp-cover-compliance.md` before upload.
