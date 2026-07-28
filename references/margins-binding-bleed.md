# Margins, gutter, binding, creep, bleed, and safe zone

> KDP conventions; confirm against the current template.

## Margins are functional buffers
They give thumbs somewhere to rest, room to annotate, frame the text block, and protect content from trimming and binding. Minimum printer margins are not the best visual margins.

## Gutter (inside margin) scales with page count
The binding curve swallows the inner edge; thicker books curve more. Use **mirrored margins** so left (verso) and right (recto) pages reflect each other — without this, alternating pages print into the spine.

KDP minimum inside margin by page count:

| Page count | Minimum inside margin |
|-----------|----------------------|
| 24-150 | 0.375 in |
| 151-300 | 0.5 in |
| 301-500 | 0.625 in |
| 501-700 | 0.75 in |
| 701-828 | 0.875 in |

Outside margins: KDP minimum 0.25 in (non-bleed), 0.375 in (bleed). IngramSpark advises ~0.5 in general safety including page numbers and headers.

### House margins
- **8.5 x 11 workbook**: inside 0.75-0.9 in (use the upper end — writing near the gutter is uncomfortable), outside 0.55-0.7 in, top 0.6-0.75 in, bottom 0.7-0.85 in.
- **6 x 9 reading book (200-300 pp)**: inside 0.6-0.7 in, outside 0.5-0.6 in, top 0.65-0.75 in, bottom 0.7-0.85 in.

## Binding methods
- **Perfect binding** (paperbacks/hardcover interiors): milled and glued; needs the substantial gutters above.
- **Wire-O / spiral** (workbooks, cookbooks): lies flat but the holes consume the inner edge — add ~0.19 in (5 mm) extra binding-edge safety.
- **Saddle stitch** (<~48-60 pp booklets): folded and stapled; introduces creep (below).

## Creep (saddle-stitch only)
Nested folded sheets push inner pages outward; the face-trim then removes more from inner pages, thinning their outer margins and clipping edge elements.

Total creep = ( (Total Pages / 4) - 1 ) x paper caliper

Compensate with a graduated margin offset that shifts the inner pages' live area toward the spine (imposition software / template handles this).

## Bleed
Extend edge-touching artwork **0.125 in (3 mm) past trim on top, bottom, and outside** — **not** the binding edge. So 8.5 x 11 becomes an 8.625 x 11.25 in PDF page (6 x 9 -> 6.125 x 9.25; 7 x 10 -> 7.125 x 10.25). An element must either stop clearly inside the safe area **or** run fully through the bleed — never just slightly past trim. Use bleed only where needed (chapter art, full-page illustration, colour backgrounds, edge photos, children's edge artwork); most prose and B&W workbook interiors are cleaner and cheaper non-bleed.

## Safe zone
Keep all vital content — text, folios, key subjects — **>=0.25 in (6 mm) inside the trim** so guillotine tolerance (often 1/16-1/8 in) cannot amputate it.
