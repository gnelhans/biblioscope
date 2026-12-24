# BiblioScope 0.99991 – Student Manual

BiblioScope is a browser-based tool for exploring bibliographic data from Web of Science, Scopus and OpenAlex. You can describe a set of publications (output per year, journals, authors, countries, keywords), study how the publications cite each other (local citation analysis and historiographs), and draw science maps: bibliographic coupling, co-citation, co-authorship and keyword co-occurrence networks.

BiblioScope is a single HTML file. Nothing is installed and your data never leaves your computer.

---

## Contents

1. Getting started
2. Exporting data from the databases
3. Loading data
4. The tabs at a glance
5. Networks: building a science map
6. The Historiograph
7. Indicators and the Open Sources Augmenter
8. Editing the collection
9. Saving, exporting and continuing later
10. Interpreting the results
11. Exercises
12. Troubleshooting
13. Glossary
14. Licence and how to cite BiblioScope

---

## 1. Getting started

1. Open <https://gnelhans.github.io/biblioscope/> in an up-to-date browser (Chrome, Edge, Firefox or Safari). To work offline, download the file `index.html` from <https://github.com/gnelhans/biblioscope> (or `biblioscope0992.html` if you were given that file) and open it by double-clicking.
2. Everything runs in your browser; your data files are not uploaded anywhere.
3. The start screen asks for data files. See section 2 for how to get them.

**Good to know**

- The file works offline. Only the world map needs an internet connection, to download country borders.
- Your collection is saved automatically **in this browser on this computer**. Another browser or computer starts with an empty collection. Use *Export* to move your work (section 8).
- **☀ Light / ☾ Dark** in the header switches between a dark and a light grey interface. Only the colours change; settings, zoom and selections stay as they are. The choice is remembered in this browser.

---

## 2. Exporting data from the databases

BiblioScope needs the **cited references** of each publication for citation analysis, bibliographic coupling and co-citation. Always include them when exporting.

| Database | Export format | What to choose |
|---|---|---|
| Web of Science | Plain text (`.txt`) | *Full Record and Cited References* |
| Scopus | CSV (`.csv`) | Tick *References* (and preferably all bibliographic fields, abstracts and keywords) |
| OpenAlex | CSV from the web interface, or JSON | Choose *Add all* among the columns (or at least *Work ID* and *Cites*). Then run the CSV file through the Open Sources Augmenter, task *Resolve cited references* (section 7.1), so that the references get authors, years and titles |

Tips:

- The databases limit how many records you can export at a time. Export large result sets in several parts. BiblioScope can read several files at once and also `.zip` archives.
- You can mix sources, for example a Web of Science file and a Scopus file on the same topic. Duplicates are removed (section 3).
- Write down your search string, database, date and number of hits. You will need this to describe your method.

---

## 3. Loading data

1. Click **Select Files** (or **Select Folder**), or drag the files onto the start screen.
2. Choose **Duplicate matching** before loading if you combine sources:
   - **DOI only** – merges only records with identical DOIs. Most conservative.
   - **Balanced** – DOI, or identical title confirmed by a shared author surname or a publication year within ±2.
   - **Fuzzy** – as Balanced, plus nearly identical titles. Catches more variants but may occasionally merge different publications.
3. After loading, the header shows the number of records, files, the year range and the number of records per database (a merged record counts for each database it comes from). Click a database to list its records.
4. The *Preview* tab shows the box *Sources, files and merged records*: records per database, only there and also in other databases, all combinations, the files read and the deduplication. Every number can be clicked.

**Harmonised names.** Journals are joined into one entry per journal by ISSN (print and electronic) and by the same name regardless of case and punctuation; the variants that were joined are listed in *Preview* → *Source names merged*. If two different journals were joined through an ISSN, click *Separate* next to one name; it is then kept apart and all statistics are recomputed. *Join again* undoes this. The choice is saved with the collection. Journals, organisations and document types that a database gives in capitals only (or lower case only) are shown with capital initials, and OpenAlex language codes ("en", "zh") are shown as language names.

**Merged records.** When the same publication is in several databases, the records are merged. Automatically, each field takes the most complete value, with Web of Science before Scopus before OpenAlex when they are equally complete; keywords, subject categories and organisations are combined from all versions. In the record view, *Show what each database holds* shows what each database has (title, authors, addresses and countries, source, abstract, keywords, funding, open access, citations, number of references) and where they differ. *Use* takes one database's value for that record. Under *Take from* in *Preview* a database is chosen per group of fields for the whole collection, e.g. addresses from Web of Science; records without that value keep the automatic one. A choice for one record comes before the collection's choice, and your own edit (*Edit*) is not overwritten. References are never switched, as their format and matching depend on the database. Report in your method section if you changed the automatic choices.

**New Upload** (top right) starts over. Loading new files replaces the saved collection, so export first if you want to keep it.

---

## 4. The tabs at a glance

| Tab | What it shows |
|---|---|
| **Overview** | An overview in five parts: *Summary* (key figures, publications per year, document types, citation distribution, world map), *Sources & Authors* (most productive journals, authors, institutions and countries), *Subject Map* (subject categories and research areas), *Keywords* (keyword cloud and most frequent keywords) and *Most Cited* (most cited publications, with a ↗ link). |
| **Preview** | Sources, files and merged records: records per database and combinations, files read, deduplication and a choice of database per field; journal names that were joined, with the option to separate them. |
| **Collection** | The records as a list. Filter, sort, open a record, add or edit records. Statistics by author, journal, year, document type, language, affiliation and country. |
| **Networks** | Science maps (section 5). |
| **Historiograph** | How the publications in the collection cite each other over time (section 6). |
| **Cited Refs** | All cited references, how often they are cited in the collection, and whether they are part of the collection. Click the number under *Recs* to see which records cite the reference. Each reference has a link to its DOI (↗ DOI) or, without a DOI, a Crossref lookup and a Google Scholar search (see below). |
| **Comparison** | Two organisations, affiliations with subdivision (department), countries, authors, open access statuses, sectors, funders, funder types, SDGs or year intervals side by side (*Side A* and *Side B*). *Show: Numbers / Shares* switches between counts and values relative to each side's size (shares of its publications or cited references, averages per publication), which is fairer when the sides differ in size. |
| **Indicators** | Open access, Agenda 2030 (SDGs), sectors of the authors' organisations, funders and funder types, and citation indicators (incl. FWCI and RCR where available) by group (section 7). |

Click a record anywhere to open its details. The **↗** link next to a title (in *Collection*, *Overview → Most Cited* and the record view) opens the DOI, or the Web of Science, Scopus or OpenAlex record when there is no DOI; as a last resort it searches Google Scholar.

**Finding cited works without a DOI.** Many cited references, especially books and older articles, have no DOI in the export. In *Cited Refs*, click **🔍 Find DOI** next to a reference, or **🔍 Find DOIs on this page** for up to 50 at a time. BiblioScope asks Crossref (internet needed) and marks a DOI as *found* only when the first author and the year match, together with the volume or page, or, for books, the words of the abbreviated title. Otherwise it shows the candidates and which details matched, so you can judge for yourself. **Scholar** opens a Google Scholar search for the reference. Found DOIs are kept only while the page is open and are not yet used in the analyses.

**Following citations within the collection.** Wherever an **LCS** number is underlined (in the *Collection* list and in the record view), click it to list the records in your collection that cite that record. From that list you can open a record or follow its LCS further, which lets you trace a line of citations step by step.

---

## 5. Networks: building a science map
The settings in the tabs (analysis, unit, thresholds, sorting and the like) are kept when you switch tabs and come back. They are reset when a new data set is loaded.


The *Networks* tab builds a network in five steps: choose an analysis, choose a unit, set thresholds, choose a layout and adjust the clustering.

### 5.1 Analysis

| Analysis | Two nodes are linked when … | Link strength |
|---|---|---|
| **Bibliographic coupling** | they cite the same references | number of shared references |
| **Co-citation** | they are cited together by publications in the collection | number of publications citing both |
| **Co-authorship** | they share publications (or authors) | number of shared publications |
| **Keyword co-occurrence** | they occur in the same publication | number of publications |

Bibliographic coupling relates publications by their *sources* and is good for mapping current research fronts. Co-citation relates *cited works* by how later research uses them together and is good for mapping a field's intellectual base.

**Co-authorship and self-citations (0.9998).** Co-authors share all the references of their joint papers, so in bibliographic coupling two co-authors look strongly related even if they never cited the same work separately. With *Bibliographic coupling*, the setting **Co-authorship** next to the thresholds offers:

- *All links* (default, as before).
- *Ignore records written by both*: authors A and B are coupled only by references that A cites in a record without B and B cites in a record without A. For organisations and countries the same rule applies to records they share.
- *Only record pairs with no shared author* (strict): a shared reference counts only when it is cited by two records that have no author in common.
- At document level, both choices remove links between records that share an author.

With *Co-citation*, the setting **Self-citations** can exclude author self-citations: a reference is left out for a citing record when its first author is also an author of that record. The line above the map tells how many were left out.

Authors are matched on surname and first initial, without accents and punctuation ("Garfield, E", "GARFIELD E." and "Eugene Garfield" are the same; "Nees Jan van Eck" and "van Eck NJ" too). Two different people with the same surname and initial are therefore treated as one.

### 5.2 Unit

*Document*, *Author*, *Source* (journal), *Affiliation* and *Affiliation with subdivision* (affiliation with department). Not every unit is available for every analysis. Affiliations are read from the address field with a simple rule, so check the labels.

### 5.3 Thresholds

As in VOSviewer, thresholds decide which nodes are included:

- **Min. documents** – the minimum number of publications in the collection behind a node.
- **Min. citations** – the minimum number of citations: the sum of the records' citations in the database (Times Cited).
- **Max. nodes** – at most this many nodes are shown (10–2000), the largest first. Above about 500 nodes the layouts take noticeably longer (Stress majorization: about 11 seconds for 2000 nodes; VOS-inspired longer).

With **co-citation** the fields have other names, because the nodes are cited works, authors or sources rather than records:

- **Min. citing records** – how many records in the collection cite the node, that is its number of citations *within the collection* (as VOSviewer's minimum number of citations of a cited reference, author or source).
- **Min. GCS** (only for co-citation of documents) – the cited work's citations in the database (Times Cited). Only cited works that are themselves records in the collection have this number, so a value above 0 leaves out all other cited works. For co-citation of authors and sources there is no such count, and the field is hidden.

Type a value and press Enter (or leave the field); the value is checked only then, so that for example 50 can be typed without the field jumping. The arrows change the value at once; Esc restores the previous value.

The status line shows how many nodes pass the thresholds and how many nodes and links are shown. Start strict (for example *Min. documents* 3–5 for authors) and relax the thresholds gradually. Large networks are hard to read and slower to draw.

**Show** decides which of the selected nodes are drawn: *Main component* (the largest group of nodes linked to each other; the default, as in VOSviewer), *All components* (every node with at least one link), or *All nodes (incl. unlinked)*, where nodes without links are placed on a ring around the network. The status line tells how many connected components there are, how large the largest is, and how many nodes lack links.

### 5.4 Layout

| Layout | Character | Settings |
|---|---|---|
| **ForceAtlas2** | Force-based layout as in Gephi. Clear clusters. | *Attraction* (pulls linked nodes together), *Repulsion* (pushes all nodes apart), *Gravity* (pulls towards the center) |
| **VOS-inspired** | Uses the same principle as VOSviewer. Recommended for comparisons with VOSviewer maps. | *Normalization* (association strength is VOSviewer's default), *Attraction* and *Repulsion*: exponents of the distance in the VOS quality function, not strengths. Hence whole numbers, and attraction must be greater than repulsion. VOSviewer uses 2 and 1 and gives −2 to 2 as typical values; BiblioScope accepts whole numbers from −10 to 10 and shows a note outside −2 to 2 (the algorithm would accept fractions too, but whole numbers keep maps comparable with VOSviewer). Lower values spread the map more evenly; higher values give tighter groups. |
| **Stress majorization** | Distances on screen follow the shortest paths in the network. Good overview of the overall structure. | *Use link strength* (strong links count as short paths), *Weight exponent α* (2 = accurate neighbourhoods, default; 0 = accurate overall shape), *Iterations* |
| **Force (classic)** | The animated layout from earlier versions. | none |

*Stress majorization* is the default layout, and links are drawn curved by default (*Link shape*); labels scale with node size by default. A short description of the chosen layout is shown in the panel just below *Layout*. With *Nodes as spheres* (under *Nodes and labels*) the nodes are drawn as shaded spheres.

All layouts except *Force* are computed once and then drawn. The VOS-inspired layout can take a few seconds for networks with several hundred nodes; the page does not respond meanwhile.

**Reading the map:** nodes close to each other are strongly related. Node size reflects the number of publications. Line width reflects link strength. Colours show clusters (section 5.5).

### 5.5 Clusters

BiblioScope groups the nodes into clusters of strongly linked nodes, following the same principle as VOSviewer. Each cluster gets its own colour, and links within a cluster are drawn in that colour. Below the map, a legend lists each cluster with its size and its three largest nodes; hover over a row to see all members.

- **Cluster resolution**: a higher value gives more and smaller clusters; a lower value gives fewer and larger clusters. Default 1.
- **Min. cluster size**: smaller clusters are merged into the cluster they are most strongly linked to.
- Nodes without links are not clustered and are shown in grey.

Clustering does not depend on the layout. A cluster is a suggestion, not a fact: try a few resolutions and see which clusters remain stable. Name a cluster only after opening some of its publications.

### 5.6 Navigating and adjusting

At the top you choose which network is built (*Analysis*, *Unit*, thresholds). How it is drawn is set in the panel to the right of the map, in the groups *Display*, *Layout*, *Clusters*, *Colours*, *Nodes and labels* and *Positions*.

- **Zoom:** scroll. **Pan:** drag the background. **Reset zoom:** double-click.
- **Node size by**: the number of documents/occurrences (default), or one of the metrics under *Network statistics* (see 5.7).
- **Node size** and **Label size**: make all nodes or all labels larger or smaller.
- **Scale labels with node size** (on by default): labels follow the node size, so large nodes get larger text. *Label size* is the base size and scales all labels. The size is *Label size* × the square root of the node's radius relative to the median node, limited to 0.7–2.2 times *Label size*.
- **Hide labels of smallest** (0–90 %): hides the labels of the smallest nodes. When the nodes are equally large, those with the fewest links are hidden first. A selected node and, with *Highlight links*, its neighbours keep their labels.
- **Color by**: *Cluster* (default), publication year or a network metric.
  - *Median publication year*: the median year of the records behind the node. The median is not affected by a few very old or very new records, unlike the mean.
  - *Mean publication year*: the mean, as VOSviewer's *average publication year*, for comparisons.
  - In co-citation the records behind a node are the *citing* records, so the year shows when the node is cited. For *Unit = Article* there is also *Publication year of the cited work*, the cited work's own year.
  - The colour scale runs from the 5th to the 95th percentile of the node values, so single extreme nodes do not set the scale. Grey node: no value.
- **Cluster palette** and **Colour scale**: choose colours. *Okabe–Ito*, *Tol Bright* and *Tol Muted* (clusters) and *Viridis* and *Cividis* (years and metrics) can be told apart also with the most common forms of colour blindness. The colour-blind safe cluster palettes do not repeat colours: clusters beyond the palette's number of colours are grey. The cluster palette also applies in the *Historiograph*.
- **Click a node:** a box opens at the top right of the map.
  - If the node is a document in the collection, it shows the reference (authors, year, title, source, citations), a *DOI ↗* link to the article at the publisher and *Open record*.
  - If the node is a cited reference that is not in the collection, it shows the reference and, if available, the DOI link.
  - For other nodes (authors, journals, organisations, keywords) it shows the number of records and citations, and *Records* (in co-citation *Citing records*) lists the records.
  - *Highlight links* dims everything except the node's links and neighbours. Clicking a neighbour then moves the highlight there; clicking the background removes it.
  - *⬇ Report* (shown while a node is highlighted) downloads a small HTML report: a picture of the highlighted part of the map, the data set and map settings (records, years, sources, analysis, thresholds, number of nodes, links and clusters), and the selected node and each neighbour with link weight and cluster. Documents get their full reference with DOI link, LCS and GCS; authors, journals, organisations and keywords get their number of records and their ten most cited records. Open the file in a browser; it can be printed to PDF.
- **Link shape**: straight lines, arcs, or *Bundled by cluster*: each link is drawn through the centres of its nodes' clusters, so links between the same two clusters run together (hierarchical edge bundling, Holten 2006). Bundling makes the main connections between clusters easier to see but hides which individual nodes are linked.
- **Strongest links per node**: *All*, or keep only each node's 1, 2, 3, 5 or 10 strongest links (a simple backbone). A link is kept if it is among the strongest for either of its nodes. Strength follows *Link width by* (association strength when chosen, otherwise the number of shared items).
- **Links shown** (slider, 1–100 %): shows only the strongest share of the links that remain, strongest first. The layout and the clusters are still computed from all links; only the drawing changes. Links of a highlighted node are always shown.
- **Link width by**: the number of shared items (shared references, co-citations, co-occurrences or shared records), *association strength* (the link's strength relative to the nodes' total link strength; shows unexpectedly strong links between small nodes) or equal width. The width follows the square root, from the weakest to the strongest link shown.
- **Move a node:** drag it.
- **Nudge a node:** click it (it gets a gold outline), then use the arrow keys: 2 px per press, 10 px with Shift.
- **Remove overlap** (slider, 0–100 %): pushes overlapping nodes apart. At 0 % the layout is shown as computed; at 100 % no circles overlap, which with large nodes spreads the map out. Values in between reduce the worst overlaps while keeping the shape of the map. The slider always starts from the computed layout (plus your own moves), so it can be moved back.
- **Reset positions**: undoes all manual moves and sets *Remove overlap* to 0 %.
- **Full screen**: shows the network on the whole screen. Leave with the button or Esc.

Manual moves are lost when you change the analysis, thresholds, layout or a layout setting (not when you change clustering, node size or label size). Adjust the map last, just before taking a screenshot.

### 5.6b Matrix view

Above the map, **View** switches between *Map* and *Matrix*. In the matrix each row and each column is a node, and the cell where two of them meet is coloured by the link between them (darker = weaker, yellow = stronger; square-root scale, with the top at the 95th percentile of the cells). The matrix draws every link without overlap, so it stays readable for dense networks where the map becomes a tangle of lines. It uses all links, also those the map leaves out for speed.

- **Rows and columns**: *Nodes*, or *Clusters (aggregated)*: one row per cluster, where a cell sums the links between two clusters and the diagonal holds the links inside each cluster.
- **Order** (nodes): *Cluster, related nodes together* (default): clusters largest first, and inside each cluster every next row is the node most strongly linked to the rows just before it, so strong links gather near the diagonal. Also *Total link strength*, *Name (A–Z)* and *Median year*.
- **Fit to window**: on, the whole matrix fits the window; when the rows are too narrow for their labels, only cluster numbers (C1, C2 …) are shown. Off, every row gets room for its label and the matrix scrolls.
- **Cell value** (the same setting as *Link width by* on the map): the number of shared items, association strength (relative to the nodes' or clusters' total link strength; at cluster level, values above 1 mean more links than expected) or presence only.
- *Strongest links per node* and *Links shown* hide weak cells in the same way as on the map.
- **Hover** a cell for both nodes, the link weight and the association strength; hover a row label for the node.
- **Click** a row or a cell to open the node's box (as on the map); *Highlight links* dims all rows and columns except the node's own.
- **⬇ PNG** saves the matrix as an image; **⬇ CSV** saves the values shown as a table (rows and columns in the order shown).

How to read it: a dense square block on the diagonal is a coherent cluster. Coloured cells far from the diagonal are links between clusters; a row with many coloured cells across all blocks is a node that connects the field.

### 5.6c Landscape view

**View: Landscape** turns the map into a terrain. Each node adds its weight (*Node size by*) to a smooth surface around its position in the layout, so regions with many heavy nodes close together become hills and empty regions valleys (kernel density, as in VOSviewer's density view). The landscape uses the same layout and manual moves as the map.

- **Colour by**: *Density* (colour scale from low to high) or *Clusters (cluster density)*: each cluster's share of the density gets its colour, and brightness shows the total density (as VOSviewer's cluster density view).
- **Kernel width**: how far each node's weight spreads, as a share of the map radius. Small values give many sharp peaks, large values a few broad hills.
- **Contour lines**: lines of equal density at equal steps (every fifth line thicker, as on a topographic map), or none.
- **Hill shading**: light from the upper left, so slopes and peaks stand out.
- **Show nodes as dots**, and **Labels**: the heaviest nodes are labelled first, and a label that would overlap an earlier one is skipped.
- **Weight scale**: *Square root* (default), *Linear* or *Logarithmic*. With linear weights one very large node (for example a classic author in co-citation) can flatten the rest of the landscape.
- The colour scale is topped at the 99th percentile of the surface, so a single peak does not decide the colours of everything else.
- Click a label or a node to open its box. **⬇ PNG** saves the landscape as an image (twice the screen resolution).

### 5.6d Territories view

**View: Territories** divides the map into regions. Each node gets the area that is closer to it than to any other node (a Voronoi cell), and the cells of one cluster together form its territory. White lines mark the borders between clusters, and each territory is named.

- **Cluster names**: *Characteristic keywords* (default): author keywords and Keywords Plus that are much more common among the records behind the cluster's nodes than among all other records; the first name of each cluster is kept unique. *Most frequent keywords*, or *Largest nodes*.
- **Reach**: how far a cell may extend from its node, as a share of the map radius. Small values show the shape of each group; larger values close the gaps.
- **Show nodes as dots**, **Show links (faint)** and **Node labels** (none by default, so that the cluster names stand out).
- **Node size by** sets the weights used to place the names.
- The territories follow the layout. VOS-inspired and ForceAtlas2 place clusters apart and give compact territories; Stress majorization follows path lengths and can split a cluster into several parts. The name is then placed in the largest part, and moved if it would overlap another name.
- Click a cell to open its node. **⬇ PNG** saves the view as an image.

### 5.6e Comparing two groups, time animation and uncertainty (map)

**Group A vs B.** *Color by: Group A vs B (comparison)* colours every node by how much more it belongs to one group than the other. *Compare by*: *Period* (a slider sets the last year of group A), *Database* (merged records count for every database they came from), *Country*, *Journal* or *Document type*, with *Group B* either another value or *All other records*. The colour is d = (pA − pB)/(pA + pB), where pA is the node's records in A divided by all records in A (likewise for B), so a small group is not drowned by a large one: purple = mostly A, light grey = equal, orange = mostly B (ColorBrewer PuOr, safe for colour blindness). Dark grey: no records in either group. The node box shows the counts. At document level every node is one record, so nodes are simply A or B; the comparison is most informative for authors, journals, cited works and keywords.

**Time animation.** Below the map (and below the landscape, territories and matrix), tick *Time animation*. In the *Landscape* the surface grows with the nodes present, and the colour scale stays at the level of the final year, so early years look sparser; in *Territories* the cells are redrawn for the nodes present (the names use all years); in the *Matrix* the rows and their order stay fixed and only the links between nodes present are shown. The layout stays fixed while the year changes: a node appears from the first year with a record behind it (in co-citation, the first citing record), and its size grows with its records up to the year (*Cumulative*) or within the last 1–10 years (*Window*). Links are shown between nodes that are visible. *▶ Play* steps through the years (*Slow*, *Normal*, *Fast*); drag the slider to go to a year. With *Node size by* set to a metric, sizes follow the metric and only the appearance follows time.

**Uncertainty.** *Run bootstrap* (panel group *Uncertainty*) asks how much the map would change with slightly different data. Each run draws every link weight from a Poisson distribution with the observed weight as mean, reclusters with the same settings and, with *Also positions*, recomputes the layout and turns it onto the map. On the map, a **dashed ring** marks nodes whose cluster-mates change between runs (wider = less stable; stability is the mean Jaccard similarity of a node's cluster-mates, 1 = always the same), and a **soft disc** shows how far the node moves. The panel gives mean stability, the number of nodes below 0.7 and the median spread; *Color by: Cluster stability* colours the nodes by stability. Note: links of weight 1 disappear in about a third of the runs, so sparse networks (many weak links) look uncertain; and inside a dense group a node's exact place is arbitrary, so large discs there are expected. 20 runs take about a second for 150 nodes with Stress majorization or ForceAtlas2, longer with VOS-inspired.

### 5.7 Network statistics

Below the cluster legend, *Network statistics* describes the map that is shown (after *Show*, the thresholds and *Max. nodes*). Hover over a figure or a column heading for its definition.

**Summary:** nodes, links (all links, also those not drawn), density, average degree and average weighted degree, components, the size of the largest component, diameter and average path length (counted in links), average clustering coefficient, transitivity, and the modularity Q of the clusters in the map.

**Node table:** one row per node with cluster, *degree* (number of linked nodes), *weighted degree* (sum of link strengths, VOSviewer's *total link strength*), *betweenness* (share of shortest paths between other nodes that pass through the node), *closeness* (harmonic: mean of 1/distance to all other nodes), *eigenvector* centrality, *PageRank* and the local *clustering coefficient*. Click a heading to sort. Click a row to select the node in the map; a node clicked in the map is highlighted in the table. *⤓ CSV* downloads the whole table.

**Link weights:** *Ignore* treats every link as 1. *Use link strength* treats a strong link as a short distance (1 / link strength) for betweenness and closeness, and lets strong links carry more weight in eigenvector and PageRank.

The metrics describe the structure of one map. They change with every choice behind the map, and they are exploratory: a node with high betweenness in a coupling map is a publication that bridges groups of references in this collection, not a better publication.

---

## 6. The Historiograph

The historiograph (after Garfield's HistCite) shows the publications in the collection on a time axis, with arrows for citations between them.

- **LCS** (local citation score): how many publications *in your collection* cite the publication.
- **GCS** (global citation score): citations in the whole database.
- **LCR** (local cited references): how many of the publication's references are in your collection.

Choose which publications to show (*Top GCS*, *Top LCS*, *Top Linked*, *Top PageRank*, *Top Authority*, *Top SPC* or *Main path*, see 6.1–6.3) and the number of publications (*Top N*). Click a publication to open its DOI or database record. A publication with high LCS but modest GCS is central to *your* topic even if it is not widely cited elsewhere.

**Citation flows between authors, journals, countries and institutions.** Under *View* you can also show how citations flow between *Authors*, *Journals*, *Countries*, *Institutions* and *Institutions with Subdivision* (department). Each node is a unit, and each arrow shows how many records of one unit cite records of another. Citations within the same unit are not drawn. Institutions are read from the address field in the same way as in *Networks*.

**Choosing and drawing the units (0.9995).** The row *Select* decides which units are shown; *N* sets how many (5–100):

- *Top Records* (default; most records in the collection), *Top LCS* and *Top GCS* (the sum of the records' local or global citations), *Top Linked* (LCS + LCR).
- *Top Cited in flow*: most citations received from other units, counted in the flow between all units (not only those shown).
- *Top PageRank*: largest PageRank in the flow between all units.
- *Main path*: the units of the records on the main path (section 6.1), and only the main-path citations between them. *Search* chooses global, local forward or key-route search as for records.

The row *Display* changes the drawing:

- **Layout**: *Force* (as before) or *By year*: each unit is placed at a year, earliest at the top, like the historiograph of records.
  - **Year**: *First year* (default; the unit's first publication year in the collection) or *Median year* of its records. The median can mislead for units active over a long period, such as a journal with records from 2003 to 2025.
  - **Span (first–last year)** (on by default): each unit is drawn as a capsule from its first to its last publication year, with the node at the chosen year.
- **Node size**: records, LCS, GCS or PageRank (in the flow shown).
- **Colour**: distinct colours (as before), *Clusters* (the flow shown, treated as undirected, clustered as in *Networks*) or *Year (as placed)* (Viridis or the scale chosen in *Networks*).
- **Links**: *Arrows*, *Tapered* (wide at the citing unit, narrow at the cited) or *Plain lines*; **Shape**: straight or curved.
- **Min. citations per arrow**: hides arrows that carry fewer citations; the units stay.
- **Exclude author self-citations**: leaves out every citation where the citing and the cited record share at least one author (matched as in section 5.1). A paper by A and C citing a paper by A and B then adds nothing to the flow: neither A → B nor C → A or C → B. The citation lists under the network follow the same choice, and the label tells how many citations were left out.

Hover a node for its records, LCS, GCS, years (first–last, median) and PageRank. The metrics table also has LCS, GCS and first, last and median year.

- **Click a node** to list, below the network, every citation behind it: *Cited by (incoming)* shows citations to the unit, *Citing (outgoing)* citations from it. Rows marked *within* are citations between two records of the same unit.
- *⬇ CSV* above the table saves the citations as a file, with author, year, title, source and DOI of the citing and the cited record.
- **Click an arrow** to list the citations from one unit to the other.
- Each row shows the units on both sides, the **citing record** and the **cited record**, each with its LCS, GCS, LCR and CR and a ↗ link to the DOI or database record. Click a title to open the full record on top of the page (references, LCS and so on); close it with *✕ Close* or Esc, and the network and table are as you left them. Click the background of the network to clear the selection.
- When two units cite each other, the two arrows are drawn side by side so that each can be clicked.
- Below the network, a **metrics table** lists for each unit its records, citations received and given (the sum of the arrow values), in- and out-degree (how many other units cite it / it cites), PageRank along the citation flow, the sum of LCS and GCS and the median publication year. Click a row to select the unit.

### 6.1 Main path analysis

Choose the filter **Main path** to show the main path of the citation network instead of the *Top N* publications (Hummon & Doreian 1989; for HistCite historiograms, Lucio-Arias & Leydesdorff 2008). Each citation is weighted by its *search path count* (SPC): the number of paths that run through it from a *source* (a publication that cites no other publication in the collection) to a *sink* (a publication not cited within the collection). The main path follows the heaviest citations and is read as the backbone of how the topic developed in the collection.

- **Global**: the path(s) from a source to a sink with the largest total SPC.
- **Local forward**: starts at the heaviest citation from a source and keeps following the heaviest citation onwards.
- **Key-route**: starts at the *k* heaviest citations anywhere in the network and extends each of them in both directions (Liu & Lu 2012).

Arrow width shows SPC; hover over an arrow for the value. The line above the graph states the size of the citation network, the number of sources, sinks and paths. If publications cite each other (for instance two papers from the same year), the citation from the later to the earlier one is left out so that paths can be counted; the number left out is reported.

### 6.2 Clusters: finding the most relevant studies

The publications are grouped into clusters by who cites whom within the collection (direct citation), with the same method as in *Networks*. All publications and citations are used, not only those drawn. Publications without citations to or from the collection are not clustered (grey).

- **Resolution** and **Min. size** work as in *Networks*: a higher resolution gives more and smaller clusters; smaller clusters are merged into the cluster they cite or are cited by most.
- **Colour**: by cluster (default) or as before (cited locally or not).
- **Node size**: LCS (default), GCS, PageRank, Authority or SPC.
- **Links**: *Arrows* (default; arrowhead at the cited publication), *Tapered* (each link is wide at the citing publication and narrows towards the cited one, which is easier to read when many links overlap) or *Plain lines*.
- **Show**: all clusters or one cluster. With one cluster, *Top N* is taken from that cluster, and *Main path* is computed within the cluster.

Below the graph, a card for each cluster gives its size, years, the number of citations within the cluster and from other clusters, its most characteristic keywords, and its three **key records**, ranked by the measure chosen under *Filter* (SPC for *Main path*). Click a card to show only that cluster; click a title to open the record.

A practical way to find the most relevant studies: look at the cluster cards with *Top LCS* (most cited within the collection), then *Top PageRank* (cited by publications that are themselves cited) and *Top SPC* (on many citation paths); publications that recur are central to the collection. Then show one cluster at a time with *Main path* to follow how that line of work developed. Name a cluster only after reading some of its publications.
*⬇ Clusters (CSV)* and *⬇ Key records (CSV)* save the cluster cards and the key records as files.


### 6.3 Record metrics

Below the historiograph, a table gives for every publication: LCS (in-degree), LCR (out-degree), GCS, *PageRank* (high for publications cited by publications that are themselves cited), HITS *authority* and *hub* (a hub cites many authorities, as a review does), *SPC* (source–sink paths through the publication, and their share of all paths) the cluster, and whether it is on the main path. When one cluster is shown, the table lists only that cluster. Show *On the main path*, *With local links* or *All* publications, sort by any column, open a record by clicking its title, and download the table as CSV.

All of these depend on which publications the collection contains: a main path in a collection of 300 papers is the main path of those papers.

---

## 7. Indicators: open access, Agenda 2030, sectors, funders and citation impact

The *Indicators* tab describes the collection with information that the databases add to each record. Each section shows how many records the values are based on. The values describe the collection and are not measures of quality.

**Open access.** One status per record: diamond, gold, hybrid, bronze, green or closed (in that order, as Unpaywall does). Web of Science, Scopus and OpenAlex use different labels; BiblioScope maps them to these. Diamond (no fees for authors or readers) is only given by OpenAlex. A record without an open access value in Web of Science or Scopus counts as closed. The chart shows the statuses per year.

**Agenda 2030 (SDGs).** The Sustainable Development Goals come from OpenAlex, which assigns them automatically from title and abstract. Web of Science and Scopus exports contain no SDGs; use the Open Sources Augmenter (section 7.1) to add them. Different SDG classifications disagree considerably, so read the counts as "what this classifier finds".

**Sectors.** Each author organisation is assigned a sector: higher education, research institute, healthcare, government, company, nonprofit or independent. OpenAlex records (and augmented records) use the organisation types in ROR; Web of Science and Scopus addresses are classified from words in the name (Univ, Hosp, Minist, Acad Sci, Co Ltd …), which is approximate. The table shows records per sector, records with only that sector and with other sectors, and the largest organisations; below it, the most common combinations of sectors and the sectors per year. Unclassified organisations can be given a sector by hand (kept in your browser).

**Funders.** Funders come from Web of Science (FU), Scopus (Funding Details) and OpenAlex. Spelling variants are merged. The funder type (government/public agency, international/EU, private foundation/charity, university/research organisation, company) is not in any export and is assigned from the name; check the types in the table and change them where needed. Records without funding information are not necessarily unfunded.

**Citation indicators by group.** For a chosen grouping (open access, sector, cross-sector collaboration, funding, funder type, SDG or source database) the table gives records, median and mean citations, share uncited, median LCS and, where available, the OpenAlex FWCI (field-weighted citation impact; 1 = world average for the same subfield, year and type), the share in the top 10 % and the NIH relative citation ratio (RCR). Look at the coverage (n) before comparing groups, and prefer medians and top-10 % shares to means.

Every figure, bar, bar segment and table row in the tab can be clicked to list the records behind it; click a record in the list to open it.

The same groupings (open access, sectors, funders, funder types, SDGs) are available in *Comparison*.

### 7.1 The Open Sources Augmenter

The Open Sources Augmenter (<https://gnelhans.github.io/biblioscope/augmenter/>, or the file `open-sources-augmenter.html`) is a separate page with two tasks. Load the exported files, choose a task and run; only identifiers (OpenAlex IDs, DOIs, PubMed IDs) are sent to the services.

**Resolve cited references** (OpenAlex files only, CSV or JSON). The Augmenter fetches the full records by their *Work ID* and looks up every cited work (authors, year, title, source). The result is an OpenAlex JSON file that is loaded in BiblioScope **on its own**; co-citation, bibliographic coupling, cited references and the historiograph then work as for Web of Science data. RCR and OpenAIRE values can be added in the same run.

- Export from the OpenAlex web interface as CSV and choose *Add all* among the columns, or at least *Work ID* and *Cites*.
- Without *Work ID* the records are built from the CSV columns, and only their references can be looked up.
- An OpenAlex CSV can also be loaded directly in BiblioScope (FWCI, percentile, funders and open access are kept), but the cited references then appear only as OpenAlex IDs.

**Add open indicators** (Web of Science, Scopus, OpenAlex). Looks up the records by DOI, OpenAlex ID or PubMed ID:

- **OpenAlex** (by DOI or ID): FWCI, citation percentile and top 1 %/10 %, open access status, SDGs, topics, organisation types and funders.
- **NIH iCite** (by PubMed ID): relative citation ratio (RCR) for biomedical records.
- **OpenAIRE Graph** (by DOI): BIP! impact classes (influence, popularity, impulse) and usage counts.

Download the JSON file and load it in BiblioScope **together with** the original files. It adds the values to the matching records and adds no records of its own. The CSV file has one row per record for use in other programs. Several files can be loaded at once; the downloaded file is named after the first one (e.g. `savedrecs_+1_more_open-indicators.json`), but all files are processed.

---

## 8. Editing the collection

- **Add record** (in *Collection*): enter a publication that is missing, for example a book or a report. Authors one per line, references one per line in Web of Science style.
- **Edit** (in the record view): correct titles, years, authors, addresses or references. You can also link records in the collection manually, which counts towards LCS and LCR.
- **Remove**: removes a record. It can be restored with *Undo*.

All statistics, networks and the historiograph are recomputed after each change. Document your edits; they are part of your method.

---

## 9. Saving, exporting and continuing later

- **Automatic saving:** the header shows *Saved in this browser*. Next time you open the file in the same browser you can choose **Resume**.
- **Export → BiblioScope collection (.json):** everything, including your edits. Load it again later or on another computer.
- **Export → Web of Science format (.txt):** all records written as Web of Science records, for example for VOSviewer or other tools.
- **Images:** take a screenshot of the network or chart, preferably in full-screen mode.

Clearing your browser data also deletes the saved collection. Export regularly.

---

## 10. Interpreting the results

- **Coverage:** Web of Science, Scopus and OpenAlex cover different journals, languages and document types. Your results describe *your data set*, not the field as such.
- **Citations take time:** recent publications have had less time to be cited. Compare publications of similar age.
- **Fields differ:** citation rates differ greatly between fields. Do not compare raw counts across fields.
- **Names and addresses:** authors with the same name may be merged, and one author may appear under several spellings. BiblioScope merges spellings that differ only in case, punctuation or accents ("DOHERTY P" and "Doherty P"), also among cited authors, but not different abbreviations of the same journal. Institutions are written in many ways.
- **Thresholds and layout are choices:** a map changes with thresholds, normalisation and layout. Report the settings you used and try alternatives before drawing conclusions.
- **Maps are interpretations:** the position of a node relative to its neighbours is meaningful; absolute position, orientation and colour are not.

Report at least: database(s), search string and date, number of records before and after deduplication, analysis, unit, thresholds, layout and settings, and any manual edits.

---

## 11. Exercises

**Exercise 1 – Describe a field.** Export 300–1,000 records on a topic of your choice from one database. Use *Overview* (*Summary*, *Sources & Authors* and *Keywords*) to write a half-page description: growth over time, central journals, productive countries and dominant themes.

**Exercise 2 – Find the intellectual base.** In *Networks*, choose *Co-citation*, unit *Document*, and raise *Min. documents* until 30–80 nodes remain. Use the VOS-inspired layout. Which clusters do you get? Open some of the cited works in each cluster and give each cluster a name. Then change *Cluster resolution* to 0.5 and 2. Which clusters are stable?

**Exercise 3 – Compare layouts.** Make a bibliographic coupling network at the document level. Draw it with ForceAtlas2, the VOS-inspired layout and stress majorization. Which groups are stable across layouts? What changes?

**Exercise 4 – Trace a research front.** In the *Historiograph*, choose *Top LCS* and *Top N* = 30. Which early publications does the field build on? Compare LCS and GCS for the five most locally cited publications.

**Exercise 5 – Sensitivity.** Load the same data with *DOI only* and with *Fuzzy* matching. How many records differ? Does it change your results?

---

## 12. Troubleshooting

| Problem | What to do |
|---|---|
| "No valid records found" | Check the export format (section 2). Scopus must be CSV, Web of Science plain text. |
| No networks for co-citation or coupling | The export lacks cited references. Export again with references. |
| "No nodes meet the thresholds" | Lower *Min. documents* or *Min. citations*. |
| The page freezes for a few seconds | The layout is being computed. Lower *Max noder* or choose ForceAtlas2. |
| No world map | The map needs internet access. A ranked country list is shown instead. |
| My collection is gone | It is stored per browser. Use the same browser, or load your exported `.json`. |
| Labels or nodes overlap | Zoom in, lower *Node size* or *Label size*, raise *Remove overlap* step by step, or move nodes by hand. |

---

## 13. Glossary

| Term | Meaning |
|---|---|
| Association strength | Normalisation that divides the link strength by the product of the nodes' total link strengths, so that large nodes do not dominate. Used by VOSviewer. |
| Bibliographic coupling | Two publications cite the same references. |
| Co-citation | Two works are cited together by a third. |
| GCS | Global citation score: citations in the database. |
| LCS / LCR | Local citation score / local cited references: citations within your collection. |
| Node / link | A unit in the network / a relation between two units. |
| Threshold | Minimum value a node must reach to be included. |
| Layout | The algorithm that places the nodes on the map. |
| Cluster | A group of nodes that are more strongly linked to each other than to the rest of the network. |
| Resolution | Clustering setting: higher values give more and smaller clusters. |
| Degree / weighted degree | Number of links of a node / sum of their strengths. |
| Betweenness | How often a node lies on the shortest path between two other nodes. |
| Main path | The chain of citations carrying the most source-to-sink paths in a citation network. |
| SPC | Search path count: number of source-to-sink paths through a citation or publication. |

---

## 14. Licence and how to cite BiblioScope

BiblioScope is free software under the MIT licence. It is developed at Data as Impact Lab, Swedish School of Library and Information Science, University of Borås.

Cite as: Eklund, J., & Nelhans, G. (2026). *BiblioScope* (Version 0.99991) [Computer software]. University of Borås.

When you use the VOS-inspired layout, ForceAtlas2, stress majorization or the clustering, also cite the methods: van Eck & Waltman (2010), Jacomy et al. (2014), Gansner, Koren & North (2004) or Waltman, van Eck & Noyons (2010). Full references are under *License and acknowledgements* at the bottom of the app.
