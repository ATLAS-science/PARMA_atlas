# PARMA-DITAM (PARMA) Authors Atlas

**Open the atlas: https://atlas-science.github.io/PARMA_atlas/**

A map of the people of **PARMA-DITAM (PARMA), the Workshop on Parallel Programming and Run-Time Management Techniques for Many-core Architectures**: a workshop on programs for chips with many processors, and on sharing the work between the processors while a program runs. Since 2014 it is held jointly with DITAM, the Workshop on Design Tools and Architectures for Multicore Embedded Computing Platforms.

- Every circle is a person who took part in PARMA-DITAM (PARMA).
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at PARMA-DITAM (PARMA).
Type a name or a word of a title in the search box.

## Where it meets

PARMA-DITAM (PARMA) has its own organizers. Its first three editions met with ARCS; since 2013 it meets with the HiPEAC conference.

| Host | Conference | Years in this atlas |
|---|---|---|
| ARCS | International Conference on Architecture of Computing Systems | 2010, 2011, 2012 |
| HiPEAC | International Conference on High Performance, Edge and Cloud Computing | 2014, 2015, 2016, 2017, 2018, 2020, 2021, 2022, 2023, 2024, 2025, 2026 |

## Where the data come from

- The papers come from dblp (https://dblp.org/db/conf/arcs/, https://dblp.org/db/conf/hipeac/). Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- **Not complete yet**: the editions of 2013 and 2019, and the organizers of the first years.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
