Cell Curator uses a small model of its own to put the cells in a useful order and propose a label for each page.
This page explains what that model does, what it never does, and how the audit tiles let you say how reliable
your counts are.

---

## The order of the pages

Every cell has a **P(Good)**: the estimated probability that it is a real cell. The Review queue is cut into pages
of cells with similar P(Good), in this order:

| Order | Band | P(Good) | Proposed |
|------:|------|---------|----------|
| 1 | **Middle, leaning good** | 0.5 – 0.85 | Good |
| 2 | **Middle, leaning bad** | 0.15 – 0.5 | Bad |
| 3 | **Likely good** | above 0.85 | Good |
| 4 | **Likely bad** | below 0.15 | Bad |

The uncertain middle comes first, while you are fresh. Within a band, Good-proposed pages run from high P down and
Bad-proposed pages from low P up. The title above the tiles names the band and the range of P on that page, for
example *"Middle, leaning good · P 0.79–0.85 · page 1 of 16"*.

## Where P(Good) comes from

- **At first, from the rescore** in the detector's file (the *cold start*).
- **Then from the assist model**, once the folder has **200 labels with at least 30 Good and 30 Bad** for that
  stain. The model is refitted in the background after every 150 new labels. One model is kept per stain (WFA
  and PV), trained on your labels from the whole folder.

## What the model does not do

**It orders and proposes. It never decides.** It never labels, rejects or removes a cell; every cell is on your
screen when you confirm it. A refit never changes the page you are looking at, only the order and proposals of
the pages after it.

## The Assist block

The three lines under *Assist* on the left:

1. **Where the proposals come from.** *"Proposals: rescore (cold start) · the model starts at 200 labels with 30
   of each class; you have 340 (330 Good, 10 Bad)"*, or, once it has started, *"Proposals: model 4 · trained on
   997 labels from 1 section of 1 animal"*.
2. **Model accuracy.** *"Model AUC 0.97 (out of fold) vs rescore alone 0.96"*: how well the model ranks real
   cells above non-cells on labels it was not trained on (1 = always, 0.5 = chance), next to the same figure for
   the rescore alone. This uses all your labels, including those given by pressing Enter on a proposal, so it can
   flatter the model. The honest figure is in the audit report.
3. **Agreement on audit tiles.** *"Judged blind: 69 tiles; the proposal matched your decision on 91%"*. Only tiles
   you decided without seeing a proposal count. Until 30 are judged it says how many more are needed.

---

## The audit report

Bulk confirmation is fast, but a page of 120 tiles confirmed with one key could hide a few you would have decided
differently if you had looked at each alone. The [audit tiles](https://github.com/dstolz/counting_perineuronal_nets/wiki/Reviewing-Pages#audit-tiles-gray-border)
measure exactly that, and the audit report turns them into numbers.

Press **Audit report…** (left). The report of the whole folder is built in the background and appears in the
**Audit** tab, one paragraph per stain. **Save report** writes it to `.cellcuration\audit_report_<date>.txt`
(with `.csv` tables) in the folder of sections.

![The audit report of a real WFA channel in the Audit tab](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/curator_audit.png)

*An audit report after one WFA channel was reviewed. The decisions in this example were made by a script, so
the numbers only show what the report looks like.*

| What it says | What it tells you |
|--------------|-------------------|
| Candidates, reviewed, kept; decided one by one vs confirmed in bulk | How far you are and how much rests on bulk confirmation |
| **Reviewer consistency**: of N tiles first confirmed with Enter and later shown blind, X got a different label | How often bulk confirmation let through something you would have decided differently |
| The same, split by Bad-proposed and Good-proposed pages, and by band | On which kind of page you are less reliable |
| An estimate of the remaining errors among bulk-confirmed labels | Roughly how many cells are still wrong |
| How many more audit tiles would narrow the intervals | Whether you have audited enough |
| **Model accuracy** on held-out tiles judged blind | How good the model really is (shown once at least 10 of each class were judged blind) |
| Reviewed per person | Who did how much |

### What you can and cannot claim

You **can** report the measured rates and AUC, with their intervals, for the sample audited.

You **cannot** claim from it that a particular section or group has that error rate; anything about cells the
detector never proposed (only the [missed-cell sweep](https://github.com/dstolz/counting_perineuronal_nets/wiki/Working-on-the-Map#the-missed-cell-sweep-optional)
covers those); or anything about labels given while a proposal was visible. Those are never used for accuracy
figures, because a reviewer who follows the proposal would make the model look perfect.

All figures are estimates from samples, and the intervals treat tiles as independent, so they are too narrow
when tiles of one section look alike.

---

**Next:** [Improving the models](https://github.com/dstolz/counting_perineuronal_nets/wiki/Improving-the-Models)
