# Programmatic production toolchain (code-based typesetting, no InDesign)

When there is no InDesign/Vellum/Atticus available and the manuscript is a **Word `.docx`**, a
book can be produced and print-verified entirely from code. This is the pipeline proven on
*Agony of a Srebrenica Mother* (5x8 KDP paperback). It is fast, scriptable, and — crucially —
**lets you SEE every page before delivery** instead of editing blind.

## The loop
```
edit .docx  --(python-docx)-->  export PDF  --(LibreOffice headless)-->  render pages  --(PyMuPDF)-->  inspect  -->  repeat
```
Always close the loop visually: after every change, convert to PDF, rasterise the pages, and look
at a contact sheet. Blind `.docx` edits mis-paginate; the render is the ground truth.

## Install once (Windows)
- `python-docx` — read/write the `.docx` (paragraphs, runs, sections, images, fields).
- **LibreOffice** — headless `.docx` -> PDF (renders Word fields, sections, page breaks faithfully).
- `PyMuPDF` (`import fitz`) — render PDF pages to PNG for inspection and to **measure element
  positions** (e.g. detect a heading sitting too low on a page). `pip install pymupdf`.
- `Pillow` — build contact sheets; also the raster cover pipeline (below).

## Commands that work
- **docx -> PDF** (use a throwaway profile dir so it runs while LibreOffice may be open):
  ```
  "C:/Program Files/LibreOffice/program/soffice.exe" --headless \
    -env:UserInstallation=file:///C:/Users/<you>/AppData/Local/Temp/lo_profile \
    --convert-to pdf --outdir "<out dir>" "<file>.docx"
  ```
- **Render + count pages / measure**:
  ```python
  import fitz
  d = fitz.open("book.pdf"); print(d.page_count, d[0].rect.width/72, d[0].rect.height/72)  # size in inches
  pix = d[i].get_pixmap(matrix=fitz.Matrix(150/72, 150/72))   # 150 DPI thumbnail
  # heading position on page (to catch orphans): span['bbox'][1] / page.rect.height
  ```

## Windows / environment gotchas (all hit this session)
- **`PYTHONIOENCODING=utf-8`** on every Python invocation — the console is cp1252 and unicode
  (em dashes, curly quotes, `©`, `°`) raises `UnicodeEncodeError` otherwise.
- **Pillow/FreeType cannot open a font from a very long path** (`OSError: cannot open resource`,
  ~260-char Windows limit). Fix: **copy the .ttf files to a short working dir** and load from there.
- **No poppler** on this machine, so the Read tool can't rasterise PDFs and `pdftoppm` is absent.
  Use **PyMuPDF** to render instead — do not reach for poppler.
- **Quote every path** — project paths contain spaces and non-ASCII em dashes (`—`).

## Interior structure operations (python-docx)
- **Page size**: `section.page_width/height = Inches(5)/Inches(8)` on *every* section.
- **Front matter & recto/verso**: page 1 prints as a **recto (right-hand)**; even pages are versos
  (left). Insert **blank pages** (empty paragraph + `page_break_before`) so the title, dedication,
  and each major opener land on a recto. Blank front-matter pages **also count toward the KDP
  24-page minimum** — a legitimate way to reach it. Keep front matter (title, blank, dedication,
  copyright, blank, epigraph) in an **unnumbered** section.
- **Page numbers (folios)** — the recurring trap: a `PAGE` field renders **differently in Word vs
  LibreOffice**. Build the field with an explicit *result run* and style **that run** (size, grey
  colour), e.g. `begin / instrText "PAGE" / separate / "1" / end`, each in a run whose `rPr` you set;
  for extra safety also set the `Footer` paragraph style. Keep folios **off the front matter**
  (number only sections after it) and **restart arabic at the body** via `w:pgNumType w:start="1"`.
  Keep them small and quiet (~9.5 pt, mid-grey), bottom-centre.
- **Vertical centring** of a lone page (dedication, closing quote): give it its own section and set
  `w:vAlign = center` on that section's `sectPr`.
- **Running heads**: they live in `section.header`. To remove them, clear the runs in
  `header`, `first_page_header`, and `even_page_header` on every section.
- **Heading orphans** (a subhead stranded at the bottom of a page): set `keep_with_next=True` on the
  heading, then **render, measure each heading's y-position, and add `page_break_before` only to the
  ones still sitting in the lower ~third** — a render-detect pass, not a blanket break-before.
- **Images**: `run.add_picture(path, width=Inches(w))`; portraits ~2.2-2.5", logos ~1.7-2.3" on a
  5x8 page (start smaller than instinct — full-width photos dominate a small trim).

## Raster cover fallback (Pillow, when no InDesign)
A full-wrap cover can be composited in Pillow at 300 DPI: vertical-gradient ground (build a 1xH strip
and resize — do not loop every pixel), letterpress/emboss type by drawing the string twice at +/-1 px
offsets (a light highlight and a dark shadow) under the fill, then export. **Fit the title to the
panel width** (auto-shrink the point size until it fits with margins) — text rendered on a 1500 px
panel silently clips if it overflows. Then see `kdp-cover-compliance.md` for the **CMYK-in-PDF
grayscale trap** and the colour-managed CMYK + RGB delivery.

## ISBN-13 — validate the check digit before printing
```python
def isbn13_ok(s):
    d=[int(c) for c in s if c.isdigit()]
    return len(d)==13 and (sum(x*(1 if i%2==0 else 3) for i,x in enumerate(d[:12]))+d[12])%10==0
```

## Delivery & versioning
- Deliver **both** the editable `.docx` **and** the exported **PDF** (PDF is what KDP ingests).
- **Bump the version number in the filename every revision** (`… v4 → v5`). Overwriting the same
  filename means the user keeps reviewing a **stale cached download** and reports bugs you already
  fixed — a real failure mode this session.
- Match the interior body face on the cover (e.g. Palatino) so the two read as one object.
