# ASP-DAC Authors Atlas

**Open the atlas: https://zebozebo702.github.io/ASP-DAC_atlas/**

A map of the people of **ASP-DAC (the Asia and South Pacific Design Automation Conference)**,
the main conference on electronic design automation in Asia and the Pacific, held every January
since 1997 (the first one was in August 1995).

- Every circle is a person who wrote a paper at ASP-DAC.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's ASP-DAC papers and co-authors.
Type a name or a word of a title in the search box.

## What is inside

The atlas has the papers of all 31 ASP-DAC conferences from ASP-DAC 1995 (1st) to ASP-DAC 2026 (31st).
There was no ASP-DAC in 1996. ASP-DAC 2002 (7th) was held together with VLSI Design 2002 in Bangalore,
with one book of proceedings for both, so all papers of that book are in. ASP-DAC 2027 (32nd, Tokyo)
is named in the list of conferences but has no papers in the atlas yet.
The exact numbers of the current build are in [`data/stats.json`](data/stats.json).

## Where the data come from

- **Papers and authors**: from **dblp**, the computer science bibliography (https://dblp.org/db/conf/aspdac/):
  every paper of the proceedings with its authors, read from the dblp XML dump (https://dblp.org/xml/).
  `tools/import_dblp.py` turns it into one text file per year in [`data/programs/`](data/programs/).
  Panels and keynotes are marked as such and counted apart from the papers.
- **What dblp lacks**: the paper counts of every year were compared once with OpenAlex
  (https://openalex.org/) and Crossref (https://www.crossref.org/). 47 items of the proceedings
  that dblp does not list (mostly ASP-DAC 1997, and invited talks of 1998 and 1999) were added from
  Crossref; each programme file says how many. Papers of the CHDL'95 conference, printed in the same
  book as ASP-DAC 1995, are left out.
- **Dates and places** of the conferences: the list of past conferences on the ASP-DAC site
  (https://www.aspdac.com/aspdac2022/history/index.html), the dblp records of the proceedings,
  and the ASP-DAC 2027 site (https://www.aspdac.com/aspdac2027/).
  They are in [`data/workshops.yaml`](data/workshops.yaml).

## How a person is found

dblp gives every author an id of their own and keeps people with the same name apart
("Gang Li 0001", "Gang Li 0015"). The atlas follows dblp exactly: one dblp person is one circle,
and the circle links to the person's dblp page. If dblp is wrong (one person split in two, or two
people joined), the fix is a line in [`data/people.yaml`](data/people.yaml). Even better, tell dblp,
so that every user of dblp gets the fix.
A few authors of the items added from Crossref are not in dblp; they are shown by name only.

## Not in yet

- ASP-DAC 2027 (January 2027).
- Sessions, session chairs and most keynotes (dblp lists the papers only).
- Affiliations.

## One of several conference atlases

This atlas is built with the same tools and the same data format as the other conference atlases
(for example the [IWLS Authors Atlas](https://github.com/ZeboZebo702/IWLS_ATLAS)). Every build also writes
[`docs/exchange.json`](docs/exchange.json) in the shared format described in
[`CONFERENCE-ATLAS.md`](CONFERENCE-ATLAS.md), so that a combined atlas can follow one person
across conferences.

## Files

| File | What it is |
|---|---|
| `data/atlas.yaml` | settings of this atlas: name, links, texts of the page |
| `data/programs/aspdac<year>.txt` | the papers of one conference ([format](data/programs/README.md)) |
| `data/workshops.yaml` | number, year, dates and place of every ASP-DAC |
| `data/people.yaml` | fixes to dblp, and the dblp id of every person |
| `data/authors.csv` | one line per person: name, papers, co-authors, group |
| `data/papers.csv` | one line per paper |
| `data/layout.json` | positions of the circles (kept between builds) |
| `docs/index.html`, `docs/atlas.js` | the web page (served by GitHub Pages) |
| `docs/exchange.json` | all data in the shared format of the conference atlases |
| `tools/` | the scripts below |

## Building it again

```
pip install -r requirements.txt
python3 tools/import_dblp.py dblp-aspdac.tsv extra-aspdac.tsv 1995 1997 1998 ... 2026   # the papers
python3 tools/check_atlas.py           # are the data files correct?
python3 tools/build_atlas.py           # build docs/atlas.js, docs/exchange.json, data/*.csv, data/stats.json
python3 tools/build_atlas.py --layout  # the same, with new positions for everyone
```

The page uses [vis-network](https://visjs.github.io/vis-network/) for the drawing.

## Visit counter

The page counts visits with [GoatCounter](https://www.goatcounter.com/). It sets no cookies and
stores no personal data: only the page, the site a visitor came from, the country, the browser
and the screen size.
