---
layout: page
title: "Family Genealogy Book to Data"
description: "A handwritten family genealogy from around 1940, turned into a checked transcription, an English translation, a 649-person family tree I can walk around in, and a sourced search for how each immigrant ancestor reached New France."
date: 2026-12-20
importance: 1
category: History
img: assets/img/Thumbnails/ThumbnailFamilyHistory.jpg
giscus_comments: true
external_links:
  - label: "Family Viewer"
    url: family-history/
---

<div class="row justify-content-center"><div class="col-md-7">
{% include figure.liquid loading="eager" path="assets/img/FamilyHistoryBook/sheet-332.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="A handwritten family sheet titled 11e Génération, Famille No 800, for Louis Hébert and Marie Rollet, decorated with a maple leaf, a beaver and a farm scene." caption='The sheet for Louis Hébert and Marie Rollet. The compiler noted they were the first family settled at Québec, in 1617.' %}
</div></div>

Around 1940, someone at the Institut Drouin filled in a printed form for Louis Hébert and Marie Rollet. Under his name they wrote that he was buried at Québec on 25 January 1627, "mort à la suite d'une chute." He died after a fall.

That form is 1 of 343 pages in a genealogy of my family made by the Institut Drouin. Most of the pages are family sheets, each for one married couple, and they run back 12 generations to the Héberts, who came over on the _Saint-Étienne_ in 1617. Mixed in with them are typed pages of history, handwritten notes, photographs and maps.

What I had was a PDF of phone photos of the book. You read a book like this one couple at a time, and that's the trouble with it. The same ancestors turn up on several branches, and cousins married cousins. A woman named Marie Juain is somebody's mother on one page and somebody else's second wife on another, and for a long while I had no idea whether those were the same woman.

I wanted to be able to explore all of the interesting relations in this history, starting with Marie Juain. First I had to get the handwriting into a form I could trust.

## How the book is built

Every family sheet is laid out the same way. The couple's names are at the top, then their marriage, then a few lines on each spouse, then the child who carries the line on. The lines are in the compiler's shorthand, which a key page near the front spells out. B is baptized, + is buried, P and M are father and mother, Ep is married and V means see.

The sheets are numbered so that the parents of sheet _g-n_ are always on sheets _(g+1)-(2n−1)_ and _(g+1)-(2n)_, the same scheme as an Ahnentafel. Hébert's sheet is 11-800, so his daughter Guillemette should be on 10-400, and she is.

Here's his sheet as transcribed, next to the English.

<div class="row">
<div class="col-sm" markdown="1" style="min-width:0;font-size:0.8rem">

```text
11e Génération, Famille No 800

Louis Hébert  et  Marie Rollet
Mariés  France

Epoux
  première famille établie à Québec, en 1617
  B-France
  de Paris - Ile-de-France
  apothicaire-agriculteur
  + Qué. 25 janv. 1627 (mort à la suite d'une chute)

Epouse
  B-France
  de Paris - Ile-de-France
  Ep. 2o Guill. Hubou à Qué. 16 mai 1629
  + Qué. 27 mai 1649

Enfant  Guillemette  voir 10-400
```

</div>
<div class="col-sm" markdown="1" style="min-width:0;font-size:0.8rem">

```text
Generation 11, Family No 800

Louis Hébert  and  Marie Rollet
Married  France

Husband
  first family settled at Québec, in 1617
  Baptized France
  from Paris - Ile-de-France
  apothecary-farmer
  Buried Qué. [Québec] 25 Jan. 1627 (died following a fall)

Wife
  Baptized France
  from Paris - Ile-de-France
  Married (2nd) Guill. Hubou at Qué. [Québec] 16 May 1629
  Buried Qué. [Québec] 27 May 1649

Child  Guillemette  see 10-400
```

</div>
</div>

## Reading the handwriting

I built all of this with Claude Code over a few days, and Claude did the reading. My main rule was that the transcription says what's on the page, even where the page is wrong.

Each handwritten page was read 3 times, twice by Claude Opus (once whole and once as 2 enlarged halves) and once by Claude Sonnet. Where they disagreed, another pass looked only at a close-up of that word. If it still wasn't sure, the word kept a `[?]`.

Here's one bride's surname.

| Reader | What it saw |
| --- | --- |
| Opus, whole page | Marie Campion |
| Opus, enlarged half | Marie Sampion [?] |
| Sonnet, whole page | Marie Campion |
{: .table .table-sm}

The close-up pass went with the odd one out and wrote "Sampion [?]". In this hand a capital C and a capital S look almost the same, and at the time nothing flagged it.

Then Claude used the numbering to check the whole book. Every "voir" had to point where the arithmetic said it should, and a child named on one sheet had to be the spouse on the sheet it pointed to. Some mismatches were Claude's misreadings, and it read those pages again. Others were the compiler's. One sheet says "V-7-56" where the numbering needs 7-58. It's plain on the scan, and the transcription keeps the 56, with a note.

## Into English

Claude translated the English from the checked French, so it can't hold a reading the French doesn't have. Names and places stay in French. Abbreviations are spelled out in brackets, as in `Qué. [Québec]`, and each page ends with notes on old words like _seigneur_ or _dit_ names. It all went into a typeset PDF, with a small picture of each original page beside its English.

## The tree

Each family sheet gives 2 people, and the numbering tells you their parents. When 2 lines of descent lead back to the same couple, the book repeats them, and in early New France that happened a lot. Claude merged the copies, and where they disagree about a date, the tree keeps both. That leaves 649 people in 358 families, and every fact links back to the page it came from.

A year shows up only if the book has it or a record online does. Anything else is a **?**.

{% include figure.liquid loading="lazy" path="assets/img/FamilyHistoryBook/chart.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="The interactive family tree with Marie Rollet selected, her details panel listing her crossing in 1617 on the Saint-Étienne, her spouses and her written life events." caption='Marie Rollet, selected. Everyone outside her line fades, and the panel shows what the book says about her, with links to the scan, the French and the English of each page.' %}

The viewer has a chart of everyone that you can drag around, a fan chart of ancestors and a timeline. There's a map of the St. Lawrence beside France, with a slider for the year. One view sorts people by where they came from and what they did for work, and another lists the couples who were already related before they married.

[Open the family viewer]({{ '/family-history/' | relative_url }}). It has the scans, the French and English text of every page, and both PDFs. A second book has joined it since, the Bennett family album, with its photographs.

{% include figure.liquid loading="lazy" path="assets/img/FamilyHistoryBook/timeline.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="Timeline of seventeenth-century ancestors, each a bar between written years, with question marks where a year is not written, and labelled historical events along the top." caption='The timeline. Each bar runs between the years written for that person, with a question mark at any end the book leaves blank.' %}

{% include figure.liquid loading="lazy" path="assets/img/FamilyHistoryBook/map.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="Two maps side by side, the St. Lawrence valley with circles for baptisms, marriages and burials, and France with circles for the immigrants' home towns, at the year 1760." caption='The St. Lawrence in 1760, with circles for baptisms, marriages and burials, next to France with the home towns the immigrants left.' %}

The part I spend the most time in is the relationship finder. Pick any 2 people and it climbs every line of descent to the nearest ancestors they share, then names what they are to each other and draws the path.

Charles Dumas married Emérence Côté at L'Isle-Verte in 1837. The finder says they were fourth cousins twice removed, through Marin Boucher. Their son William married Anna Richard in 1874, and those 2 share 59 ancestors in the tree.

## Who came on which ship

The book has 224 people born in France or Switzerland. Some of them crossed the Atlantic and some never left home. Which was which, and for the ones who came over, what ship were they on?

The typed pages name a few crossings. For the rest, Claude sent research agents to search online. A few early parts of that research began as drafts I'd made with OpenAI's Codex. A person counted as a match only if a spouse or parent matched too, and a ship named only by a study or family history is treated as a lead. Every quote was then checked against the page it came from.

| Evidence | People |
| --- | --- |
| Ship or arrival on record (a record, a record-based index or a biography) | 14 |
| Ship named only by a study or family history (a lead) | 28 |
| Arrival year only, no ship | 102 |
| No crossing found (mostly parents who stayed in France) | 80 |
{: .table .table-sm}

The ships on record start with the _Saint-Étienne_, which brought the Héberts from Honfleur in 1617. _Le Taureau_ shows up twice, in 1656 and 1657, and _Les Armes d'Amsterdam_ came in 1657 too. The first Filles du roi arrived on _L'Aigle d'Or_ in 1663, and the _Saint-Jean-Baptiste_ came 2 years later.

{% include figure.liquid loading="lazy" path="assets/img/FamilyHistoryBook/atlas.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="An illustrated map of the North Atlantic with a ship on a dashed route from Honfleur to Tadoussac, and a list of family crossings from 1617 to 1671." caption='The family crossings, each with a sketched route over the Atlantic.' %}

{% include figure.liquid loading="lazy" path="assets/img/FamilyHistoryBook/research.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="A dot chart of arrival years from 1617 to 1700, coloured by evidence level, above a grid of ships named for family members." caption='Each immigrant ancestor is a dot, coloured by how strong the evidence is. Hollow dots are years the source itself only estimated.' %}

All over the internet, the first Dumas arrives on _L'Ange blanc de Flessingue_ in 1664. Claude's research traced that back to a single 1983 article by Jean Dumas in _L'Ancêtre_. He worked backward from a 1667 work lease to an arrival in late June 1664, and noticed that the _Ange blanc_ anchored at Québec on 29 June. He called it a good bet. His argument assumed it was the only ship from La Rochelle that year, and the ship historian Guy Perron later showed there was another. No passenger list names François Dumas. The _Ange blanc_ is still the better of the 2 candidates, but it's a guess.

The book calls another ancestor a soldier of the Carignan regiment and underlines it in red. The records have him arriving in 1663 as a servant of Bishop Laval, and being confirmed at Québec in March 1664, more than a year before the regiment landed.

Marie Juain looks like a mix-up. The sources name Pierre Michaud's mother Marie du Train, and Marie Juin, the second wife of René Ancelin, was someone else. The book seems to have run the 2 women together.

{% include figure.liquid loading="lazy" path="assets/img/FamilyHistoryBook/dossier.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="The research record for François Dumas, with an arrival about 29 June 1664, the ship L'Ange blanc de Flessingue marked as a hypothesis, and the points where the sources disagree with each other and with the book." caption='The research record for François Dumas. Where the sources disagree with each other or with the book, it shows them side by side.' %}

## When the book and the records disagree

Sometimes a source spelled a name differently from the book. Either the compiler had slipped, or Claude had misread the page. For 16 of those names Claude went back to the scans for a second look, with each doubtful letter compared against the same letter elsewhere in the same hand.

Claude had misread 5 of the 16, and Marie Sampion was one of them. On another page the same woman is written "Campion," and that first letter is this writer's C. The 2 readers who said Campion had been right all along. Claude corrected those 5, each with a note saying why. The other 11 really are written that way in the book, so they stay as written.

{% include figure.liquid loading="lazy" path="assets/img/FamilyHistoryBook/dossier_campion.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="The research record for Marie Campion, showing where the sources differ and a box saying the book page was re-read on the scan and the transcription corrected." caption='Marie Campion, back under her own name.' %}
