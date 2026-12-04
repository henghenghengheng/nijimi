# Nijimi

A PDF annotator that runs entirely in the browser. Pressure-, speed- and
tilt-sensitive pens, typed notes and shapes, flattened back into the PDF
as vector paths on export.

Or a whiteboard: a canvas with no edges, cut into pages on export.

滲み — the way ink spreads into paper.

## Running it

One file, no build step, no server code. Open `index.html` over HTTP
(GitHub Pages, any static host, or `python3 -m http.server`).

Opening it as a `file://` URL mostly works, but the browser withholds
`crypto.subtle` outside a secure context, so documents are identified by
a weaker fallback key. Serve it over HTTPS for normal use.

## Working with several documents

Open as many PDFs as you like: each gets a tab under the top bar. Tabs
switch documents; the ✕ on a tab, or **Close** in the bar, closes one.
Closing never discards anything — the ink is already in storage, and the
document stays in the recent list.

Only the active document is held in memory. Switching re-opens the other
one from storage, which is why a switch takes a moment on a long PDF.

The strip survives a reload: the tabs come back and the document you had
in front reopens where you left it. Only ids and names are written down,
and each is checked against storage first — anything you have since
removed is quietly dropped from the strip. Close everything and a reload
lands on the start screen, as it should.

## Whiteboard

**Board** in the top bar, **New whiteboard** on the start screen, or the ▢
beside the tab strip. It behaves like any other document — its own tab, its
own ink in storage, restored on reload — but there is no PDF behind it and
no edge to reach.

It is not a huge canvas. The canvas is exactly the size of the window; the
viewport is an offset and a scale, and panning moves the offset. That is
what makes it boundless: a canvas big enough to feel infinite would be
hundreds of megabytes at any useful zoom, while this is a few numbers.

Two fingers (or a scroll wheel) move around, ⌘-scroll zooms at the cursor,
the hand tool drags, **Fit** brings everything you have drawn back into
view. Board points run with y downward, like the screen; the flip into PDF
space happens only at export.

### Exporting a board

**Export PDF** opens a sheet with three ways to cut it, and draws the cuts
on the board behind the sheet so you can see what you will get:

| | |
|---|---|
| One page | a single page the size of what you drew, whatever that is |
| Split, actual size | A4 or Letter pages tiled over the board, ink at its real size |
| Fit the width, then split | scaled so the whole width lands on one page, then tiled downward |

A stroke that crosses a cut is drawn whole on both pages rather than
clipped, so it bleeds a little past the margin on each — which is what you
want if you are taping the sheets back together.

## How a stroke is built

The first tablet session showed five separate faults, and the engine was
rebuilt around them. In order of how the ink is made:

1. **Input.** Coalesced pointer samples are taken at full rate, then
   position is low-pass filtered with a factor that is *bounded* — the
   first version let it reach 1 on a fast stroke, which is no filtering
   at all, so every sample showed as a corner.
2. **Opening pressure.** A pen reports anything between 0 and full on
   contact, and 0 while hovering. The opening width is the average of
   the first six samples rather than the first reading, which is the
   trick perfect-freehand uses to avoid fat starts. The speed estimate
   is seeded at a writing pace, so a velocity-driven pen does not open
   at its widest just because it has not moved yet.
3. **Resampling.** Points are respaced evenly and smoothed with a 1-2-1
   pass, endpoints pinned.
4. **Width.** Pressure, then a rate limit (radius cannot change faster
   than the pen travels, which kills lumps from one bad reading), then
   the two tapers.
5. **Tapers and caps.** `taperIn` and `taperOut` are arc lengths in
   points, eased in with `t(2-t)` and out with a cubic. A taper of 0
   means that end gets a real round cap swept as an arc instead of the
   butt cap the first version drew.
6. **Corners.** A turn sharper than a right angle rounds the outside and
   pinches the inside to the centre line, so the two sides cannot cross
   and fill as a blob.
7. **Filling.** The closed outline is drawn as quadratics through the
   midpoints of its edges, on canvas and in the exported PDF alike.

### The faint chisel on the fountain pen

A Kakuno has a round nib and no factory stub, so in principle it writes the
same width in every direction. In practice it does not quite, and the reason
is not the grind: pressing spreads the two tines, and tines can only spread
**across the slit**. So the width pressure adds lands on one axis. A stroke
running along the slit picks it up in full; a stroke running across it hardly
at all. The slit lies along the pen, which for a right-handed grip points up
and slightly right, so the fat direction is the downstroke.

`chisel` is the fraction of the pressure-driven width that is made
directional (`NIB_DEG` is the direction that writes widest). At `.45` the
fountain pen measures 1.13× between its widest and narrowest axis at full
pressure and 1.04× at a light touch — present on some strokes, absent on
others, never a stub. The isotropic part of the width is untouched, and every
other pen has `chisel` 0, which measures dead flat at all twelve angles
tested.

Worth recording: an attempt to *measure* this off a published writing sample
of the same nib did not work. Running the same distance-transform analysis on
the printed labels in the image — type, which should show little or nothing —
reported a **larger** anisotropy (1.30×) than the pen samples did (1.08× and
1.19×). The method was measuring itself. The model above comes from the
mechanism, not from that data.

## The icon

`icon.svg` is drawn heavier than the lockup inside the app, and deliberately.
A favicon is read at 16px, where the lockup's `r=7.4` core came out as a four
pixel speck on a near-white tile — the file was loading fine, it just looked
like an empty tab. The core is now `r=15` with two stronger bleed rings, which
holds its shape down to 16px. The top bar draws its mark at 19px and uses the heavier drawing too; the 46px
lockup on the start screen keeps the fine one.

There is no SVG favicon link, and the honest version of why is worth writing
down, because the obvious story turned out to be unprovable.

Safari drew its grey letter-"G" placeholder for this page across several
builds. Removing the SVG link did not fix it. Opening the *same* page at a URL
Safari had never seen did — the icon appeared immediately. **Safari keys its
icon record by page URL, and a reload does not refresh it**, so once it
decides a page has no icon that verdict outlives any amount of markup fixing.
That alone could account for everything observed, which means the SVG may
have been innocent all along; the two changes are confounded and I cannot
separate them. The SVG link stays out anyway — PNG and ICO are universal and
nothing is lost by not offering one.

So if an icon looks wrong after a change, suspect the browser's record before
the markup, and test on a URL it has no record for (`?x=1` will do).

The icons are `icon-32.png`, `favicon.ico` (16/32/48), `icon-192.png`,
`apple-touch-icon.png` at 180, and `mask-icon.svg` for pinned tabs.
`icon.svg` survives in the web manifest, where it is harmless.

One gap is outside this repo: `https://<user>.github.io/favicon.ico`, the
root path browsers probe by convention, is a 404 — it belongs to the root
Pages repo, not this one. A file there would be a backstop for every project
page under it.

## Help

A `?` in the bottom-right of the start screen opens the documentation, and so
does the `?` key. It lives inside the start screen, so it is gone the moment a
document is open and never sits over a page.

Bleed is a spread in points under the stroke, not a scale factor. As a
scale factor it put a grey copy 55% wider underneath, which reads as a
drop shadow rather than ink in paper.

## Colours

Four pen colours and four highlighter colours to start with. The dashed
`+` at the end of the swatches mixes another one in the system colour
picker: it joins whichever set the current tool belongs to, and is kept
in this browser (up to twelve of each). Right-click a mixed colour to
remove it.

Mixed colours belong to you, not to the document — they are stored in
`localStorage`, so a PDF you send someone carries the ink, not the
palette.

## Full screen

**F**, or the expand button in the bar. Esc comes back. The whole app
goes, rail included, and the fitted zoom is recalculated for the larger
window.

## Paper

Washi or sumi, and nothing else. The first visit takes its cue from the
system's light/dark setting; after that the choice is yours and stays
put, whatever the system does.

## Where the toolbar sits

The four-way switch in the top bar moves the tool rail to the top, bottom,
left or right edge, and the choice is remembered. Below 620px wide the
rail is always docked along the bottom, within thumb reach, so the switch
is hidden there.

## Pens

| | |
|---|---|
| Fountain | a Pilot Kakuno M as the reference: a firm steel round nib, so the line barely swells with pressure — the character is in the wet edge, the short tapers and a faint directional grain (below) |
| Fineliner | crisp and near-constant, with a slight taper on and off so it is not perfectly digital |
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
