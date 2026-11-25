When the Review queue of a channel is empty, the tiles give way to a **checklist** of what is left before the
channel can be marked complete.

![The finish checklist of a real WFA channel, with items still open](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/curator_finish.png)

*The checklist right after the last page of a real WFA channel: one flagged cell is still open (so *Mark source
complete* says "first: 1 flagged"), the optional sweep has not been done, and a cell added by hand waits for a
score.*

## The checklist

| Row | Meaning | Needed to complete? |
|-----|---------|---------------------|
| **Cells to review** | Cells nobody has decided | Must be 0 |
| **Audit tiles to judge** | Gray-bordered tiles waiting for `g`, `b` or `u` | Must be 0 |
| **Flagged for later** | Cells you flagged. Open them (click the row), label each one and press `f` to remove its flag; a label alone does not clear the row | Must be 0 |
| **Close pairs** | Pairs of kept cells still to resolve ([on the map](https://github.com/dstolz/counting_perineuronal_nets/wiki/Working-on-the-Map#close-pairs-one-cell-found-twice)) | Must be 0 |
| **Vanished good** | Kept cells whose detection disappeared after detection was run again | No, but look at them |
| **Sweep for missed cells** | The optional sweep | Only for sections used to retrain the detector |
| **Cells waiting for a score** | Added or moved cells without a rescore. *Rescore now* scores them | No |

Most rows are buttons that take you to the cells they count. When the first four rows are all 0, **Mark source
complete [Enter]** becomes active:

![The checklist with everything resolved: Mark source complete is active](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/curator_finish_ready.png)

### Cells waiting for a score

Cells you added or moved have no rescore for their new position. *Rescore now* (or **Score edited cells** on the
left) scores them in the background with the `countpnn` Python environment while you carry on. It is optional;
the final list carries the score when there is one.

## Marking a channel complete

Press **Mark source complete** (or Enter on the checklist; if audit tiles are left, Enter shows them instead). Cell Curator then:

1. writes **`<image>_ECM1_final.csv`**: the final list of kept cells, next to the detector's file;
2. records the channel as complete, so the [Dataset Manager](https://github.com/dstolz/counting_perineuronal_nets/wiki/Dataset-Manager)
   shows it, and shows the section as `Curated` once every channel is complete;
3. puts a check mark next to the section in the *Sections* list;
4. keeps a small record of the completed channel in a `.provenance` folder beside the files and, if the lab
   database is set up on your computer, queues it for the database. Nothing waits on the database: completing
   works the same when it is off or unreachable.

![After marking the channel complete](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/curator_complete.png)

If the list cannot be written (a full disk, a file open in Excel), the channel stays incomplete and the status
bar says why.

Then press **`n`** for the next channel that still has cells to review, or `Ctrl+→` / `Ctrl+←` to step through
all channels and sections.

## What is in the final list

One row per **kept cell**: a cell labeled Good by a person (by hand, by confirming a page, or on an audit tile),
not merged into another cell, and not inside an exclusion region. Uncertain cells are **not** in it.

| Column | Meaning |
|--------|---------|
| `X`, `Y` | Position in pixels of the original image (your own moves included) |
| `class` | The detector's class column (0 with these one-class models) |
| `score` | Detector confidence, 0 to 1 |
| `imgName` | The source the cell belongs to |
| `thr` | The detection threshold used |
| `rescore` | Stage-2 score at the cell's position (empty for an added cell that was not scored) |
| `CellID` | Cell Curator's id for the cell, stable across re-detection |

The number of rows is the count for that channel. See [Results and output
files](https://github.com/dstolz/counting_perineuronal_nets/wiki/Results-and-Output-Files) for using it.

## Changing a channel after completing it

You can. Anything that changes the kept cells (a label, an added, moved or merged cell, an exclusion region), or
that leaves cells to review or flagged, **un-completes** the channel: its final list is renamed
`<image>_ECM1_final.stale.csv`, so an out-of-date list can never be mistaken for the current one, and the status
bar says so. Mark the channel complete again to write a new final list. `Ctrl+Z` undoes the completion itself.

An exclusion region applies to every channel of a section, and the other channel takes it up the next time it
opens in Cell Curator. **Draw exclusion regions before you complete any channel of the section**, so that every
final list is written with them.

---

**Next:** [Assist model and audit](https://github.com/dstolz/counting_perineuronal_nets/wiki/Assist-Model-and-Audit)
