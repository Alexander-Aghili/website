---
layout: page
title: "Family Genealogy Book to Data"
description: "A handwritten family genealogy from around 1940, turned into a checked transcription, an English translation, a 649-person family tree I can walk around in, and a sourced account of how each ancestor crossed to New France."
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
{% include figure.liquid loading="eager" path="assets/img/FamilyHistoryBook/sheet-332.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="A handwritten family sheet titled 11e Génération, Famille No 800, for Louis Hébert and Marie Rollet, decorated with a maple leaf, a beaver and a farm scene." caption='Louis Hébert and Marie Rollet, the first family to settle at Québec, in 1617.' %}
</div></div>

Around 1940, someone at the Institut Drouin filled in a printed form for Louis Hébert and Marie Rollet. Under his name they wrote that he was buried at Québec on 25 January 1627, "mort à la suite d'une chute." He died after a fall.

That form is 1 of 343 pages in a genealogy of my family made by the Institut Drouin. Each page holds a single married couple, and the pages run back 12 generations to the Héberts, who came over on the _Saint-Étienne_ in 1617.

I had it as a PDF of phone photos. You read a book like this a couple at a time, and that's the trouble with it. The same ancestors turn up on several branches. Cousins married cousins. A woman named Marie Juain is somebody's mother on one page and somebody else's second wife on another, and for a long while I couldn't tell whether she was 1 woman or 2.

I wanted to be able to explore all of the interesting relations in this history. First I had to get the handwriting into a form I could trust.

## The book checks its own math

Every sheet has the same shape. The couple sits at the top, then their marriage, then a few lines on each spouse, then the 1 child who carries the line on. The lines use the book's own shorthand, spelled out on a key page near the front. **B** means baptized, **+** buried, **P** father, **M** mother, **Ep** married and **V** see.

The numbering is the clever part. The parents of sheet _g-n_ always sit on sheets _(g+1)-(2n−1)_ and _(g+1)-(2n)_, the same scheme as an Ahnentafel. Hébert's sheet is 11-800, so his daughter Guillemette has to be on 10-400, and she is.

Here's that sheet as transcribed, and in English.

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

## Every page, read 3 times

Two of the 345 photos were the same page shot twice. That left 343, most of them handwritten, with 57 typed pages of history, 14 photographs and engravings, and 7 maps mixed in.

I built all of this with Claude Code over a few days, and I set 1 rule above the others, the ink rule. The transcription says what the ink says, even where the ink is wrong, and any doubt stays visible on the page. Which meant no single reading could be trusted, whether it came from me or from a model.

So every handwritten page got read 3 times by readers that never saw each other's work. Claude Opus read the whole page, then read it again as 2 enlarged halves, and Claude Sonnet took a third pass at the whole thing. The typed pages also went through Tesseract, a plain OCR engine, so at least 1 reading didn't come from a language model at all.

Most lines matched across all 3. 1,415 of the 6,185 didn't, and each of those went to a separate judge that saw only a close crop of the spot in question and was told to read the ink rather than pick the likeliest name. A word that was still doubtful kept a `[?]`, with the runner-up saved beside it. There are 826 of those left, every one listed for review.

Here's a bride's surname on 1 sheet.

| Reader | What it saw |
| --- | --- |
| Opus, whole page | Marie Campion |
| Opus, enlarged half | Marie Sampion [?] |
| Sonnet, whole page | Marie Campion |
{: .table .table-sm}

The judge sided with the odd one out and kept "Sampion [?]". In this hand a capital C and a capital S are nearly the same stroke, and at the time I had no reason to argue with it.

Meanwhile the numbering went to work on the whole book. Every "voir" had to point where the arithmetic said it should, and a child named on one sheet had to match the spouse on the sheet it pointed to. The 27 couples who appear more than once were compared line by line. (Nobody could be baptized after their own wedding, either, or become a parent at 5 or at 80.)

Some failures were my misreadings, and those pages got read again. Some were the compiler's. One sheet says "V-7-56" where the arithmetic needs 7-58, plain as day on the scan, and it stays that way with a note. The ink rule says copy the book, and the book says 56.

The photographs and maps were cut out along their printed frames with OpenCV, straightened, and their captions read 3 times like everything else.

## Into English

The English comes from the settled French, never from the images, so it can't hold a reading the French doesn't have. The printed form and the shorthand get translated by fixed rules (B is always "Baptized," Ep. 2o is always "Married (2nd)"), and the model only touches the free text, like origins, trades, notes and the typed history.

Names and places stay French. Abbreviations get spelled out in brackets, as in `Qué. [Québec]`, and every page ends with notes on old words like _seigneur_ or _dit_ names.

Then a script checks that every number, every name and every `[?]` survived the trip, and sends back any page that dropped one. By the end it was flagging 12 pages. I read all of them myself, and they were fine.

The translation comes out as a text file and as a typeset PDF, with a small image of each original page next to its English.

## Putting the family back together

Each sheet gives 2 people. The numbering gives their parents, and the P and M lines fill in the parents who never got a sheet of their own. The last few handwritten pages, about the family in the 1900s, I entered by hand.

Early New France was small. Two lines of descent often lead back to the same couple, and when that happens the book just repeats them. I merged those repeats only when both sheets agreed, 60 pairs in all, and the ones that disagree stay apart with the reason written down. That leaves 649 people in 358 families, and every fact about any of them points back to the line and page it came from.

For a while the tree guessed missing birth years. People married around 25, children came a couple of years after a wedding, that sort of thing, with every guess labelled. It worked. It also filled the screen with numbers nobody had ever written down, so I took them all out.

Now the tree is full of honest blanks. A year shows up only if the book wrote it or a real record online has it. A missing birth or death is a **?** and an age appears only when both of its years are written.

The guesses still run in 1 place nobody sees, deciding who might still be living so they can be left out of the copy of the tree I'm able to share.

{% include figure.liquid loading="lazy" path="assets/img/FamilyHistoryBook/chart.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="The interactive family tree with Marie Rollet selected, her details panel listing her crossing in 1617 on the Saint-Étienne, her spouses and her written life events." caption='Marie Rollet, selected. Everyone outside her line fades, and the panel shows what the book says about her, with the scan, the French and the English of each page a click away.' %}

## Walking around in it

All of it lives in 1 HTML file, about 1.5 MB, that opens without an internet connection. There's a draggable chart of everyone, a fan chart of the ancestors, a map of the St. Lawrence beside France with a slider for the year, a timeline, a view of where people came from and what they did for a living, and a list of every couple who were already related before they married.

[Open the family viewer]({{ '/family-history/' | relative_url }}) · it carries the scans, the French and English page text and both PDFs along with it. A second book has joined it since, the Bennett family album, with its photographs.

{% include figure.liquid loading="lazy" path="assets/img/FamilyHistoryBook/timeline.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="Timeline of seventeenth-century ancestors, each a bar between written years, with question marks where a year is not written, and labelled historical events along the top." caption='The timeline. Each bar runs between the years written for that person, with a question mark at any end the book leaves blank.' %}

{% include figure.liquid loading="lazy" path="assets/img/FamilyHistoryBook/map.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="Two maps side by side, the St. Lawrence valley with circles for baptisms, marriages and burials, and France with circles for the immigrants' home towns, at the year 1760." caption='1760. Baptisms, marriages and burials along the St. Lawrence on the left, and the French towns the immigrants left behind on the right.' %}

To test it, small Node scripts drove a headless Chrome with real mouse clicks, photographed every view and failed on any error. They caught a variable named `p` that quietly hid the person `p` and crashed the fan chart, which I'd never have spotted by reading the code.

The part I actually spend time in is the relationship finder. Pick any 2 people and it walks every line of descent up to every ancestor they share, then names what they are to each other and draws the path.

I tried it first on Charles Dumas, who married Emérence Côté at L'Isle-Verte in 1837. The finder says they were fourth cousins twice removed, through Marin Boucher. Their son William married Anna Richard in 1874. The 2 of them share 59 ancestors in the tree.

## Who came on which ship

The book has 224 people who were born in France or Switzerland. Some of them crossed the Atlantic and some never left home. Which was which, and on what ship?

The typed pages name a few crossings. For everyone else I went looking, and a few early parts of this research started as drafts in OpenAI's Codex that I later re-checked and extended. I split the 224 into 8 groups of 28, kept families together so relatives were researched side by side, and gave each group to its own research agent with the same rules.

Every claim needed a page fetched in that session, a word-for-word quote from it, and a label saying what kind of source it was. A person had to be matched on a spouse or a parent, never on a name alone, and a ship named only by a family history or a compiled list counts as a lead (a first record in Canada doesn't count as an arrival date at all). Nobody born after 1850 was ever searched.

The agents came back with 1,027 claims. I didn't take their word for any of them.

A separate script went back to every cited page and looked for every quote, first exactly, then ignoring punctuation and accents, then as a close fuzzy match. Old journal PDFs got read 2 ways, since scanned columns break words across lines. 1,023 quotes turned up where the agents said they were, and I confirmed the other 4 by hand. The checker kept its own saved copies of pages, which made me a little nervous, so I downloaded 40 of them again from scratch. 106 of their 107 quotes matched.

| Evidence | People |
| --- | --- |
| Ship or arrival on record (a record, a record-based index or a biography) | 14 |
| Ship named only by a study or family history (a lead) | 28 |
| Arrival year only, no ship | 102 |
| No crossing found (mostly parents who stayed in France) | 80 |
{: .table .table-sm}

The ships on record include the _Saint-Étienne_ out of Honfleur in 1617 with the Héberts, _Le Taureau_ in 1656 and again in 1657, _Les Armes d'Amsterdam_ in 1657, _L'Aigle d'Or_ in 1663 with the first Filles du roi, and the _Saint-Jean-Baptiste_ in 1665.

{% include figure.liquid loading="lazy" path="assets/img/FamilyHistoryBook/atlas.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="An illustrated map of the North Atlantic with a ship on a dashed route from Honfleur to Tadoussac, and a list of family crossings from 1617 to 1671." caption='The family crossings, each with a sketched route over the Atlantic.' %}

{% include figure.liquid loading="lazy" path="assets/img/FamilyHistoryBook/research.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="A dot chart of arrival years from 1617 to 1700, coloured by evidence level, above a grid of ships named for family members." caption='Every immigrant ancestor as 1 dot, coloured by how strong the evidence is. Hollow dots are years the source itself only estimated.' %}

The Dumas ship was the first thing to go.

All over the internet, the first Dumas arrives on _L'Ange blanc de Flessingue_ in 1664. I followed that back to a single 1983 article by Jean Dumas in _L'Ancêtre_. He worked backward from a 1667 work lease, estimated an arrival in late June 1664, and noticed the _Ange blanc_ anchored at Québec on 29 June. He called it a good bet. His argument assumed it was the only ship from La Rochelle that year, and the ship historian Guy Perron later showed there was another. No passenger list names him. It's a good guess. It's still a guess.

The book calls another ancestor a soldier of the Carignan regiment, and underlines it in red. The records have him arriving in 1663 as a servant of Bishop Laval and being confirmed at Québec in March 1664, more than a year before the regiment landed.

Then there's Marie Juain. She's 2 people. One is an ancestor's mother and the other is a different ancestor's second wife, and a shared name had folded them into 1.

{% include figure.liquid loading="lazy" path="assets/img/FamilyHistoryBook/dossier.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="The research record for François Dumas, with an arrival about 29 June 1664, the ship L'Ange blanc de Flessingue marked as a hypothesis, and the points where the sources disagree with each other and with the book." caption='The research record for François Dumas. Wherever the sources disagree, they sit next to the book, never in place of it.' %}

## When the book and the world disagree

Sometimes a source spelled a name differently from the book. Either the compiler slipped in 1940, or I'd misread the page, and there was only one way to find out which.

16 of those names went back to the scans for a slow second look, with each doubtful capital held up against the same letter elsewhere in the same hand.

5 of them were mine, and Marie Sampion was one. On another page the same woman is written "Campion," and the first letter is this writer's C after all. The 2 readers who'd said Campion were right, and the judge, siding with the odd one out, had been wrong. Those 5 were corrected, each with a logged reason. The other 11 really are written that way in the book, and that's how they stay.

{% include figure.liquid loading="lazy" path="assets/img/FamilyHistoryBook/dossier_campion.jpg" class="img-fluid rounded z-depth-1" zoomable=true alt="The research record for Marie Campion, showing where the sources differ and a box saying the book page was re-read on the scan and the transcription corrected." caption='Marie Campion, back under her own name.' %}

## The living

The last pages of the book name people who may still be alive. The shareable tree file leaves out anyone who might be living. The family viewer has everyone in it, and I chose to put it online in full. The online research never looked up anyone born after 1850, and every picture on this page is from the 1600s.

## What I'd keep

If I did it again I'd lean on the numbering sooner. It caught more mistakes than any model did, and it had been sitting on every page since 1940.

The question marks stay too. Louis Hébert's bar on the timeline starts with one, because the book says he was baptized in France and leaves it at that.
