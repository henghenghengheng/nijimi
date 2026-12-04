# Nijimi

A PDF annotator that runs entirely in the browser. Pressure-, speed- and
tilt-sensitive pens, typed notes and shapes, flattened back into the PDF
as vector paths on export.

滲み — the way ink spreads into paper.

## Running it

One file, no build step, no server code. Open `index.html` over HTTP
(GitHub Pages, any static host, or `python3 -m http.server`).

Opening it as a `file://` URL mostly works, but the browser withholds
`crypto.subtle` outside a secure context, so documents are identified by
a weaker fallback key. Serve it over HTTPS for normal use.

## Pens

| | |
|---|---|
| Fountain | pressure and tilt, with a soft bleed at the edges |
| Fineliner | crisp, near-constant width |
| Pencil | 0.6 mm lead, 3B–4B: pressure changes tone, not width |
| Brush | wide dynamic range, long tapers |

Tools are keys `1`–`6`; press `1` again to cycle pens. `[` and `]` change
size, `⇧` constrains shapes, `⌘Z` undoes, `⌘S` exports, `⇧⌘S` saves an
editable copy.

## Where your files live

PDFs and annotations are stored in the browser's IndexedDB, on your
device only. Nothing is uploaded. Storage is per-origin, so documents
opened on one host do not appear on another — and clearing website data
erases the lot, which is what the backup below is for.

## Keeping work across devices

Three ways out of the single-browser box, in increasing order of effort:

**Editable export** (`⇧⌘S`). An ordinary annotated PDF anywhere else,
but it carries two attachments: `nijimi.json`, the strokes with their
pressure intact, and `nijimi-source.pdf`, the document before any ink.
Reopened here, Nijimi loads the clean source and restores the strokes
live, so re-exporting never draws the same ink twice. Costs about twice
the file size.

**Synced working file** (Chrome and Edge only). *Sync to file…* points
the document at a file you choose — put it in iCloud Drive or Google
Drive — and Nijimi rewrites it as you draw, debounced to a pause rather
than a stroke. Opening the same file on the other machine picks up
whichever side's strokes are newer. Safari has no `showSaveFilePicker`,
so the control is hidden there.

**Library backup.** *Back up library* writes every stored document and
its ink into one `.nijimi` file — a plain, uncompressed zip you can open
in Finder. *Restore…* merges it back, keeping whichever copy of each
document's ink is newer.

## Export

Ink, shapes and text are written into the PDF as vector paths and real
text — the original page content stays selectable. The built-in
Helvetica has no CJK glyphs, so typed Japanese stays in the app and the
export says so rather than writing `?`. Handwritten strokes are
unaffected.

## Third-party

[pdf.js](https://mozilla.github.io/pdf.js/) renders pages;
[pdf-lib](https://pdf-lib.js.org/) writes the export. Both load from
cdnjs at pinned versions.
