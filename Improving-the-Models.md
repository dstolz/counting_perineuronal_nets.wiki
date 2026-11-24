Every cell you label is also training data. The **Training** tab in Cell Curator turns your labels into training
sets for the two models and, for the scorer, runs the training for you. You do not need any of this to count
cells; it is for when the shipped models do not fit your images well.

Open it with **Training…** (left) or the *Training* tab on the right. It shows, for the stain on screen, what
your labels can train, and these buttons:

![The Training tab](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/curator_training.png)

| Button | What it does |
|--------|--------------|
| **Export scorer training set…** | Asks for an **empty** folder and writes the training data for the Stage-2 scorer: crops of the cells you labelled, split into training and validation **by animal**, plus a plain-text summary. The window waits while it writes. |
| **Fine-tune scorer** | Trains the scorer on the last export, starting from the shipped scorer, in its own process; you can keep reviewing. When it succeeds, the new scorer is installed in the repository folder as `<pnn or pv>_curated_<date>_scoring_ordinal_regression`, and *Score edited cells* uses it from then on. |
| **Export detector training set…** | The same for the Stage-1 detector. Only channels **marked complete and swept for missed cells** are included, and exclusion regions are painted out. |
| **Copy detector training command** | Puts the command that trains the detector on the last detector export on the clipboard and shows it. Detector training takes hours to days, so you start it yourself in a terminal (in the `countpnn` environment, from the repository folder). |
| **Export observation table…** | Every reviewed cell of this stain in one CSV (the format of the older QC tool), for your own analysis. |

The summary box lists what was exported, what was left out and why, and the training command lines.

---

## Before you fine-tune

- **Training data must be complete where it claims to be.** A detector learns that everything you did not mark
  is background. That is why only swept, completed channels go into a detector export. The scorer learns only
  from the cells you labelled, so it needs no sweep.
- **You need at least two animals.** Training and validation are split by animal (from `SUBJ-ID-<n>` in the
  names), so a model is always checked on animals it was not trained on. With labels from only one animal the
  export stops and says so.

## A fine-tuned scorer changes what `rescore` means

Cells scored with a fine-tuned scorer carry its scale, not the shipped scorer's. Existing detections keep their
old scores until they are scored again, and Cell Curator's first proposals assume the shipped scorer's scale. The
files record which scorer scored each cell (`RescoreSource` in the curation file). **Do not mix the two scales in
one analysis** without checking which scorer produced which value.

---

## Score edited cells

Cells you added, moved or merged have no rescore for their new position. **Score edited cells (n)** (left) and
*Rescore now* in the finish checklist score them in the background with the newest fine-tuned scorer of that
stain if there is one, otherwise the shipped one. Review goes on meanwhile. This is optional, but the score
feeds the proposals and the model, and the final list carries it.

---

**Next:** [Results and output files](https://github.com/dstolz/counting_perineuronal_nets/wiki/Results-and-Output-Files)
