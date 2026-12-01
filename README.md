# Ten Great Novels

A TEI edition of *Ten Great Novels: Suggestions for Clubs and Private Reading* (ed. Jenkin
Lloyd Jones, Seventh Thousand, Chicago: Charles H. Kerr & Company, 1891), a survey in
which 72 correspondents replied; 70 of them named the novels they would recommend (the
remaining two responses contain only mentions).

Reading edition: <https://temporal-communities.github.io/ten-great-novels/index.html>

## Published files

All files listed below are available at
`https://temporal-communities.github.io/ten-great-novels/`.

Counts differ between derivatives: the edition contains 72 responses; the GraphML contains
the 70 correspondents who cast at least one vote; the place data cover 71 correspondents
with an identified place (the anonymous response has none).

The GraphML has 143 work nodes, one for every work that receives at least one vote in the
letters. The printed ranking contains 144 distinct works, as reflected in the page's
statistics. The difference comes from two works in the printed ranking that receive no
vote in any of the letters (*Fathers and Sons* and *The Nabob*, both listed under "One
Vote Each") and one work counted as a vote that does not appear in the printed ranking
(*Christie Johnstone*, which Mrs. Isabel C. Barrows adds to her ten titles in letter 5:
"and do let me throw in").

| File |  |
|----|----|
| `ten-great-novels.xml` | the TEI file |
| `ten-great-novels.graphml` | the votes as a bipartite network (70 correspondents, 143 novels, 700 edges) for Gephi, Cytoscape or NetworkX; nodes carry Wikipedia sitelink counts, QRank and, for novels, the number of Goodreads ratings, with collection dates documented per attribute (see below) |
| `correspondents.geojson` | the 30 different places the correspondents wrote from, with the number of correspondents per place; coordinates from Wikidata |
| `query.rq` | the SPARQL query behind the map link, ready to paste into the Wikidata Query Service (QLever) |
| `schema.jsonld` | schema.org metadata describing the edition and the data, also embedded in the page |
| `novels-authors-metadata-enriched.tsv` | one row per novel with Wikidata and Goodreads identifiers, plus Wikipedia sitelink counts, QRank and the number of Goodreads ratings |
| `respondents-metadata-enriched.tsv` | one row per correspondent with Wikidata identifier, gender, dates of life, Wikipedia sitelink counts, QRank and the date and URL of the letter's first publication |

## Sources in this repository

| File |  |
|----|----|
| `data/ten-great-novels.xml` | the TEI edition: the primary source for the derived files |
| `data/novels-authors-metadata-enriched.tsv` | one row per novel, keyed by Wikidata Q-id: title, language, publication year, votes and mentions, author, author's gender, Goodreads id, and the enrichments (see below) |
| `data/respondents-metadata-enriched.tsv` | one row per correspondent (72, in the order of the letters): TEI id, name, Wikidata Q-id, gender, birth and death dates, the enrichments, and where the letter was first printed (see below) |
| `xslt/tei2html.xsl` | XSLT 1.0 stylesheet producing the reading edition |
| `build.sh` | rebuilds the page and derived data files |
| `scripts/consistency.py` | checks the internal consistency of the annotation; exits non-zero on errors |
| `scripts/build_wdqs.py` | writes `query.rq` and the link to the Wikidata Query Service (QLever) |
| `data/places-coordinates.tsv` | coordinates of the correspondents' places (Wikidata Q-id, name, latitude, longitude), fetched from Wikidata once and kept here so that the build works offline |
| `scripts/tei_places.py` | shared helper that counts the correspondents per place, used by `build_wdqs.py` and `geojson_export.py` |
| `scripts/build_images_query.py` | writes one Wikidata image query (P18) per group (`images-authors.rq`, `images-novels.rq`, `images-correspondents.rq`) and the matching `images-<group>-url.txt` with two links to the Wikidata Query Service (QLever): line 1 runs the query and shows only the result (used on the page), line 2 opens the query in the editor; queries are built from the two metadata tables; only items with images are shown, and items with multiple images may appear more than once; the generated files are not published |
| `scripts/geojson_export.py` | writes `correspondents.geojson` and the geojson.io link |
| `scripts/tei2graphml.py` | writes the bipartite network of correspondents and votes, enriched from the two metadata tables |
| `scripts/extract_jsonld.py` | writes `schema.jsonld` from the metadata embedded in the page |
| `assets/favicon.svg` | site icon, copied to the root of the published site |
| `requirements.txt` | Python dependencies (lxml) |
| `CITATION.cff` | citation metadata |
| `.github/workflows/pages.yml` | checks, builds and deploys on every push to `main` |
| `.github/workflows/release.yml` | on a version tag (e.g. `1.0.0`): checks that the tag matches the version in the TEI header, builds and publishes a GitHub release with the data files |

### Columns of `novels-authors-metadata-enriched.tsv`

| Column |  |
|----|----|
| `novel_qid` | Wikidata Q-id of the novel, the key used in the TEI file |
| `novel_title` | title as given in Wikidata |
| `novel_language` | original language |
| `novel_publication_year` | year of first publication, in EDTF (`1795/1796`, `0170~`) |
| `novel_vote_count` | votes in the letters (`ana="#vote"`) |
| `novel_mention_count` | mentions in the letters (`ana="#mention"`) |
| `author_qid` | Wikidata Q-id of the author |
| `author_name` | name of the author |
| `author_gender` | gender of the author, as recorded in Wikidata (`female`, `male`, `unknown`) |
| `novel_goodreads_id` | Goodreads work id (`https://www.goodreads.com/work/editions/<id>`); empty where no single Goodreads record exists |
| `novel_wikipedia_sitelinks` | number of Wikipedia sitelinks of the novel's Wikidata item |
| `author_wikipedia_sitelinks` | number of Wikipedia sitelinks of the author's Wikidata item |
| `novel_qrank`, `author_qrank` | [QRank](https://qrank.toolforge.org/) of the Wikidata item; empty where the item has no QRank entry |
| `novel_goodreads_ratings` | number of ratings the work has received on Goodreads (not the average star rating); empty where there is no Goodreads record |
| `…_retrieved` | one column after each of the five enrichments above: the time (UTC, ISO 8601) at which that value was collected; if the value is empty but a time is given, the item was checked at that time and no value was found (see below) |

### Columns of `respondents-metadata-enriched.tsv`

| Column |  |
|----|----|
| `respondent_number` | running number, in the order of the letters |
| `respondent_id` | `xml:id` of the correspondent in the TEI file (`voter-…`), also the node id in the GraphML file if the correspondent cast at least one vote |
| `respondent_name` | name as given in the edition |
| `respondent_qid` | Wikidata Q-id; empty where the correspondent is not identified |
| `respondent_gender` | `female`, `male` or `unknown` |
| `respondent_birth_date`, `respondent_death_date` | dates from Wikidata, as far as known |
| `respondent_wikipedia_sitelinks` | number of Wikipedia sitelinks of the Wikidata item; empty where the correspondent has no Wikidata id |
| `respondent_qrank` | QRank of the Wikidata item; empty where the item has no QRank entry or the correspondent has no Wikidata id |
| `respondent_wikipedia_sitelinks_retrieved`, `respondent_qrank_retrieved` | time (UTC) at which the value was collected |
| `respondent_letter_first_printed` | date of the periodical issue in which the letter was first printed |
| `respondent_letter_first_printed_url` | link to that issue |

### Enrichments

The columns for Wikipedia sitelink counts and QRank were added with the [Canon
Curator](https://github.com/temporal-communities/canon-curator), which crawled the data on
21 September 2026.

The number of Goodreads ratings (a count of ratings, not the average rating of one to five
stars) was not retrieved automatically. On 21 September 2026, the work page of each novel
with a Goodreads id was opened individually in a browser and saved locally, and the number
of ratings was then extracted from the saved page. The pages were saved and analysed for
the purposes of scientific research (Section 60d in conjunction with Section 87c(1) no. 5
of the German Copyright Act, UrhG). The saved pages are not part of this repository.

Each collected value carries its own retrieval time in the neighbouring `…_retrieved`
column; for the number of Goodreads ratings, this is the time at which the page was saved.
Sitelink counts, QRank and rating counts change over time, so the values are a snapshot
and are not updated by the build.

Missing enrichment values are distinguished by the presence or absence of a retrieval time
in the neighbouring `…_retrieved` column. An empty QRank value with a retrieval time means
that the item was looked up and has no QRank entry. An empty Goodreads rating count
without a retrieval time means that the novel has no Goodreads id (this applies only to
"One of the Barchester Set"). For the anonymous correspondent, both the Wikipedia sitelink
count and QRank are empty and have no retrieval time, since there is no Wikidata item to
look up.

In `ten-great-novels.graphml` the same values are attached to the nodes. The day of the
collection is stated once per attribute, in the `<desc>` of its `<key>` declaration (e.g.
"QRank of the novel's Wikidata item; …; collected 2026-09-21, Canon Curator"), not on each
value:

    <node id="work_Q102461080">
      <data key="label">Fredrika Bremer: The Neighbors (1837)</data>
      <data key="node_type">work</data>
      <data key="wikidata_id">Q102461080</data>
      <data key="novel_wikipedia_sitelinks">1</data>
      <data key="novel_qrank">0</data>
      <data key="novel_qrank_log10">0</data>
      <data key="novel_goodreads_ratings">116</data>
      <data key="novel_goodreads_ratings_log10">2.0682</data>
      <data key="language">Swedish</data>
    </node>

Novel nodes have `novel_wikipedia_sitelinks`, `novel_qrank`, `novel_qrank_log10`,
`novel_goodreads_ratings` and `novel_goodreads_ratings_log10`; correspondent nodes have
`respondent_wikipedia_sitelinks`, `respondent_qrank` and `respondent_qrank_log10`. A
missing sitelink count is omitted from the node (this concerns only the anonymous
correspondent, who has no Wikidata item).

Missing QRank values and Goodreads rating counts are treated differently, so that nodes
can be sized by them (e.g. in Gephi, which skips nodes without the attribute instead of
making them smallest): the node gets `0`. This applies to every item without a QRank
entry, to the anonymous correspondent and, for the Goodreads rating count, to "One of the
Barchester Set", which stands for a series and has no single Goodreads record. For these
nodes, zero is a placeholder for missing data, not a measurement. A Goodreads rating count
of zero can also be an observed value; the two cases are distinguishable in the TSV but
not in the GraphML. Both metrics span several orders of magnitude, so the corresponding
nodes also carry logarithmically transformed values (`…_qrank_log10` and
`novel_goodreads_ratings_log10`), calculated as log10(1 + value). Size nodes by the log10
attributes for a readable scale. (The novel in the example has no QRank entry.)

Author names are included in the work labels, but author-specific enrichment attributes
exist only in the TSV, since authors are not nodes of the network.

The build products are not kept under version control: `index.html`, `schema.jsonld`,
`query.rq`, `correspondents.geojson` and `ten-great-novels.graphml` are generated on every
push to `main` and published to GitHub Pages.

## Building locally

Requires Python 3, `xsltproc` (Debian/Ubuntu: `apt install xsltproc`; on macOS, check
availability with `xsltproc --version`) and the Python packages listed in
`requirements.txt`:

    python3 -m pip install -r requirements.txt
    python3 scripts/consistency.py data/ten-great-novels.xml
    sh build.sh

To collect the files as they will be served by GitHub Pages and preview the site locally:

    sh build.sh site
    python3 -m http.server 8000 -d _site

The site is then available at <http://localhost:8000/>.

The counts come from the TEI file; the coordinates for the map come from
`data/places-coordinates.tsv`, a table of Wikidata Q-id, name, latitude and longitude
(P625) for every place a correspondent wrote from. Places missing from the table are
fetched from the Wikidata API and added to it, so the build needs network access only when
coordinates are missing from the cache (e.g. after a new place has been annotated); commit
the table when it changes. To refresh the coordinates, delete the file and build again. If
a fetch is needed and Wikidata cannot be reached, the build still succeeds and the page
simply omits the GeoJSON link.

Every push to `main` runs the same steps in GitHub Actions and deploys the result to
GitHub Pages.

## Tools

The TEI edition was encoded and annotated using the `<oXygen/>` XML Editor 28.1.

The tooling in `xslt/` and `scripts/` was drafted with Claude (Anthropic) in September
2026 and is maintained by the editor.

The website is a single static page in HTML5 and CSS, generated from the TEI file with
XSLT 1.0 (`xsltproc`); it embeds schema.org metadata as JSON-LD and uses no JavaScript.
The derived files are produced with Python (`lxml`), the Wikidata map and image links
encode SPARQL queries for the Wikidata Query Service (QLever), and the network and the
places are exported as GraphML and GeoJSON. The website was also drafted with the
assistance of Claude (Anthropic) in September 2026.

## Licence

The encoding and annotation are released under [CC0 1.0
Universal](https://creativecommons.org/publicdomain/zero/1.0/). The 1891 text itself is in
the public domain.
