# Les Singuliers et Nouveaux Portraicts... (1588)

The [draft TXT gallery](https://hideftextiles.github.io/sjonabok-data-vinciolo1588/) contains 57 draft grids from 31 pages. The first-pass report covers all 80 scan pages. Candidate grid fit and motif boundaries still need review.

Federico de Vinciolo designed the patterns. Part I is reticella. The first pass targets the part II counted net embroidery. The Archive scan sometimes includes several originals on one scan page.

[Scan and copy IDs](books/scans.csv) identify each physical copy and its scan. [Chart source links](books/chart_sources.csv) attach readings to the source page. Future scans of this edition can be added to the same tables using a different scan ID.

We read the [Internet Archive scan](https://archive.org/details/Vinciolo1588SinguliersMET) through its page download endpoint, generally requesting scale 4. The [coverage ledger](metadata/coverage.json) records actual resolutions, exclusions and reader results. The [Sjónabók woodcut reader](https://github.com/HiDefTextiles/Sjonabok/tree/6b4f3183406563617712e04dfdfea71b070d9821/books/woodcut.py) produced counted-grid candidates. The chart ledger identifies the layout per grid.

Public-domain designs. Met Open Access source images (CC0). [Holding institution record](https://www.metmuseum.org/art/collection/search/358422).

## A06 comparison

The gallery pairs the first-pass reading of Archive page n74 with the TXT
transcription of chart A06 from *Vinciolo—36 Years* (printed page 10). The
[edition index](https://archive.org/details/Vinciolo36Years3/page/n63/mode/1up)
identifies this chart as folio R iii j of the Met's 1588 copy. The horse, rider
and border agree visually. The two readings have different grid dimensions
and have yet to be aligned and checked cell by cell. The reference TXT uses
the packed-grid reader with one stray caption cell cleared.

The gallery overlay uses a provisional one-column alignment, based on the
best overlap between the two grids. It highlights extra and missed filled
cells within the shared area. The modern TXT remains a draft reference.

## Use the edition index to find candidate matches

With PyMuPDF installed and a local copy of the 2016 PDF, run:

```sh
python sjonabok/books/vinciolo_index.py Vinciolo36Years3.pdf \
  --edition '1588 MET' --witnesses books/vinciolo36_witnesses.csv
```

The output maps chart IDs to historical folio references, keeping qualifiers
such as verso, upper and lower. The witness file records scan pages and panels
already located. Omit `--edition` to list the index's other edition references.
A candidate folio or a located panel still needs a corresponding TXT grid
before it can be listed as a pair in `books/comparisons.csv`.

The panel review added separate TXT readings from visible counted regions on
n48, n50, n51, n57–n59, n62 and n72. The [coverage ledger](metadata/coverage.json)
records panel bounds and reader settings, along with sections that need further
segmentation or mark review. On n62, p1 is the lower panel and p2 is the upper panel.

The side-by-side gallery compares 30 visually matched charts from the 2016
*Vinciolo—36 Years* reconstruction. A03 and A04 use motif-specific crops of n51.
A05 and RC04 use provisional two-section overlays. A05 changes offset after
row 22 and RC04 after row 13. The original rulings still need checking at
those boundaries.

The reading for n71 is split into an upper band (RC12) and a lower band
(RC13). The S21 reference is the left chart on its reconstruction page.
RC07 is shown alongside its reference with the cell alignment still pending.

The S12 and S13 comparison grids are centre crops of the archived n67 and n65
digitisations. The full plate readings remain available. The S22 comparison
uses the complete chart on printed p. 44. See [component references](books/component_references.csv)
for the separately published frames and centres associated with S21 and S22.

The second review added 15 visually confirmed references. For matches inside
a larger reading, the gallery uses a motif crop and the coverage ledger
records its zero-based cell bounds on the original grid. M11 is a visual
match with no verified edition folio. The P06 and RC14 comparisons show
both grids without a difference overlay pending closer alignment. The
comparison table records review scores and the extracted PDF grid IDs.

## Licence

The grids, previews and metadata in this repository are released under the
[Creative Commons Attribution 4.0 International licence (CC BY 4.0)](LICENSE).
Credit: *Helga Ingimundardóttir, Háskóli Íslands (HiDef Textiles)*, and name the
source shown above.

The source manuscript or book is in the public domain. Photographs and scans of it
are not covered by this licence: they keep the terms of the institution that holds
them, as stated above.
