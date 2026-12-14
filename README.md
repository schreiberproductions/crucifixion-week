# The Final Week

Hand-built static page for `crucifixionweek.kayleenschreiber.com`. A
scroll-driven walk through the week before the crucifixion, told on a
hand-drawn map of Jerusalem. One HTML file, no framework, no build step —
what is in the repository is what gets served.

Initial concept and editing: Kimberly Japhet. Design and hand-drawn map:
Kayleen Schreiber. Coding: Claude AI. References for accuracy: *A Harmony of
the Gospels: The Life and Ministry of Jesus Christ* by Dan Dowd.

Dates and doctrine follow United Church of God chronology: Passover on
Nisan 14, a Wednesday crucifixion, three days and three nights in the tomb.

## Structure

```
index.html               The whole page: markup, styling and script
map-mask-v9.png          The inked map, 2000x2000, used as a CSS mask

fonts/                   Bodoni Moda, Work Sans, Inter (variable) + Spectral
fonts/OFL.txt            The four licences, as the OFL asks

CNAME                    crucifixionweek.kayleenschreiber.com
.nojekyll                Serve the files as they are; don't run Jekyll
```

## Local preview

```
python3 -m http.server 8732
```

Then open <http://localhost:8732/>. Append `?v=2` (then 3, 4...) when a browser
shows you a stale copy. The same address on `http://<your-LAN-IP>:8732/` works
from a phone on the same network, which is the only way to judge the narrow
layout honestly — it is a genuinely different page, not a reflow.

## Things worth knowing before changing anything

**The map is a mask, not a picture.** `#mapimg` is a block of ink colour with
`map-mask-v9.png` as its `mask-image`, so the drawing takes the page's own ink
colour and turns over with day and night without a second file. A mask is
rasterised at the element's own size, so the element is laid out at `MASK_K`
times the viewport and the transform divides by the same number — that is what
keeps the lines sharp at the closest stop instead of magnifying a screen-sized
raster three times.

**Every stop is one entry in `const E = [...]`.** Day, weekday, place, prose,
scriptures and an optional note. The counts in the summary are read from
`E.length` at run time, so adding a stop needs no number changed anywhere.
`MAP` holds each place's point on the sheet as a fraction of 1000 units; `LOC`
holds its lane in the weekday rail; `ROADS` holds the two roads traced off the
drawing, so the footprints follow her ink rather than cutting across country.

**Scripture is NKJV and was checked word for word** against the text, not
quoted from memory. The `V` marker on a citation records that. Inner
quotations use curly singles, because the card supplies the outer doubles.

**The fonts are self-hosted and deduplicated.** Google serves one variable file
per subset for Bodoni Moda, Work Sans and Inter, which is why three families
need only six files; Spectral has no variable cut, so its three styles are
separate. The `@font-face` rules live inline in `index.html` rather than in a
stylesheet of their own: an imported sheet cannot begin downloading the fonts
until it has itself arrived and been parsed.

`latin-ext` is declared before `latin` so the browser picks each by
`unicode-range` rather than by order. A reader who meets no accented character
never downloads the `-ext` files at all.

**The page carries a `noindex` tag** while it is out for review, and
deliberately no `robots.txt` `Disallow`. A crawler told not to fetch the page
never reads the tag, and can still list the URL if someone links to it; letting
it fetch and be told `noindex` is what actually keeps it out. Remove the tag in
`index.html` when the page is meant to be found.

**Nothing is minified or generated.** Edit `index.html` directly, reload, push.
GitHub Pages serves `main` from the root.
