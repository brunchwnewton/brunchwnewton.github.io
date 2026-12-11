# aethus.org main directory, cleaned (December 11, 2026)

Replace the files in the site's main directory with the ones here, then do the four steps below. This copy also carries the changes made later the same day: a less repetitive homepage, fixes to Start Here, and the shine on the pocket guide card. They are listed first.

## Later the same day

- **index.html**: the paper directory now sits at the foot of the page, in place of the archive list there. That list drew the same papers from the same data file, and it listed In Brief and the comprehensive paper twice. The three papers only the list carried (the Nexic paper, Extrusion Without Duplication, and the August 2025 companion) are kept below the directory, with the provenance note. The shareable-page line now sits beside them. The hero button reads "Start here — the papers ↓" and still jumps to the directory. Two repeated phrases are trimmed, and each is still said once on the page.
- **start-here.html**: three places still named the "three constraints" that the page no longer lists (the page description, a heading, and the double-slit paragraph). They now name the commitments and the validity rule. The posted price adds the bridge, which the page lists among the nine posits. The provenance sentence uses the page's own name for the rule. The "One click down" grid gets an eighth door, the pocket guide, so its two columns close. The relation determinacy( q ∣ A ) no longer breaks across lines, and the table on detectors and friends gets rules and left-aligned headings.
- **_data/papers.yml**: the pocket guide card now has `feature: true`, so all three Start here cards carry the shine. Its blurb says nine posits, as the paper does.

## Steps on the site

1. **Delete** `index-old.html` (the old homepage, linked from nowhere) and `central-ideas.html` (its seven ideas, brought up to date, are now Part III of the Aethic guide).
2. **Add** `supporting/constraints_map_first_version.html` to the `supporting/` folder. It keeps the first version of Threading the Needle as part of the record, and the new page and the archive link to each other.
3. **Top bar.** The top bar lives in the layout (most likely `_layouts/default.html` or an include it loads), which was not in the folder sent. The in-order page now runs on the default layout, so it already gets the bar and footer. To list it in the bar, add one link after "Aethic Guide", and the same link in the "More" menu:

   ```html
   <a href="/aethic-reasoning-in-order.html">In Order</a>
   ```

   Send the layout file and the link can be put in directly, matched to the bar's own markup.
4. **Replace** `_data/papers.yml` (in the site's `_data/` folder) with the copy in `_data/` here.

## What changed, by file

- **index.html**: the hero and the claim stated over the nine posits; the reading list brought up to date (the guide's new shape, the in-order page added, the short papers without a count); the genealogy link moved to its live path, `/supporting/aethic_genealogy.html`; the button to `/our-place.html` removed, since that page does not exist.
- **start-here.html**: "The three constraints" rewritten as the five commitments on information states, with the four other posits named; the technical result and the provenance sentence made exact; links updated.
- **aethic-reasoning-guide.html**: the Technical track rewritten as one pass of six parts, about 8,000 words in place of about 27,000 that covered the framework three or four times over. The parts are: the idea; the framework (the object, the two dials, the nine posits, collapse as a change of index, the boundary, the double slit step by step); the central ideas, each priced; what it does; status, price and where to press; the papers. Every result is given at the grade of the Brief's results table. The August 2026 dependency graph was retired, since it still drew the second postulate in its earlier form. The Explorer track is kept and corrected, the tooltips come from the refreshed glossary, and the dead CSS is gone. Built from the October version, which the live site never received.
- **nexic-reasoning-guide.html**: a box stating what is claimed and at what grade opens the calculus. The three Nexae carry their current names. The two 2026 papers are stated at their calibrated grade (a test, not an inconsistency). The five sections of the meaning, about 1,100 words, are condensed to about 450, with Ajax's own words verbatim, and two flourishes are cut.
- **constraints_map.html**: rebuilt from the bottom up. It now has 37 moves in six dated chapters, each with its place in the record and what became of it, and five moves from October to December 2026. Six readings of the first version are corrected against the record. The two-quantifier validity rule dates to May 8, 2023, not to the nineteen minutes of August 22, 2022. The dual-edged constraint, the ladder ontology, the blur radius, hyperrealizable probability and the Emily and Sam reunion are now read as the papers use them. Ajax's note and phenomenological report are kept verbatim.
- **aethic-reasoning-in-order.html**: now a page of the site on the default layout, in the site's dark palette; its own bar and footer are gone, and its styles are scoped to it. The axioms step now gives the five posits on information states and names the four others. The hitchhiker text and its footnote are unchanged.
- **faq.html**: the parallels item credits the constructive blank; the measurement answer says what the resolution consumes in the nine posits' terms; links point at the guide's new parts and at the glossary itself.
- **glossary.html**: nineteen definitions brought to the nine posits, including the three postulates with their short names, the blank, the superpositions, validity, the Quantum Nexus, the powerset theorem and Case C. Eight terms are added: the constructive blank, the nine posits, the laws' names, the two dials, fullblank and semiblank, the plain state, the hybrid superposition, and the three thought experiments. The October fixes to two entries are carried in, references to the old guide's layers now point at the guides, and the list is sorted so that each letter heads one group. 195 terms.
- **principles_compendium.html**: the November 2026 version, which the live site never received. It adds the deviation blocks and their filters, and fixes the four duplicated "golden" filter buttons. It is now dated December 2026, its architecture labels follow the nine posits, and its header no longer overflows a phone screen. The entries come from `_data/compendium.yml`; upload the current one too (sent in the previous round).
- **short-papers.html**: the counts are removed, since the set is read from `_data/papers.yml`.
- **Unchanged**: `claims.json`, `papers.json`, `compendium.json`, `CNAME`, `LICENSE`, `favicon.svg`.

## For you to decide

- The site lists `akb9408@rit.edu` (short-papers page, footer). The papers use the Brown address. Left as is.
- The homepage's provenance note gives PhilArchive download figures ("3,600 ... above 500 a month"). These could not be checked here and may be out of date.
- Every page was rendered offline at 1280 and 390 pixels wide: no page errors and no horizontal scroll on phones. Every internal link and anchor resolves to a page on the live site.
