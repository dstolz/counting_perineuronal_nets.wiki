**Cell Curator** is where you check what the detector found. It shows the detections as pages of small image
tiles; you mark the few that are wrong and confirm the rest with one key. On a map of the whole section you add
cells the detector missed, merge duplicates and cut out damaged tissue. When a channel is finished, Cell
Curator writes its final list of cells.

This page covers opening the app and finding your way around. The work itself is on four pages:

1. [Reviewing pages](https://github.com/dstolz/counting_perineuronal_nets/wiki/Reviewing-Pages): most of your time
2. [Working on the map](https://github.com/dstolz/counting_perineuronal_nets/wiki/Working-on-the-Map): adding, moving, merging, excluding
3. [Finishing a section](https://github.com/dstolz/counting_perineuronal_nets/wiki/Finishing-a-Section): the checklist and the final list
4. [Assist model and audit](https://github.com/dstolz/counting_perineuronal_nets/wiki/Assist-Model-and-Audit): why the pages come in the order they do, and how reliable your counts are

---

## Opening it

From the [Dataset Manager](https://github.com/dstolz/counting_perineuronal_nets/wiki/Dataset-Manager): select a section
(and, if you like, one of its channels) and press **Curate…**. Cell Curator opens on the whole folder, so you
can go from one section to the next, and starts on the section you selected.

From MATLAB:

```matlab
CellCurator('D:\HISTOLOGY')    % open on a folder of sections
CellCurator                    % empty window: press "Open folder..."
```

Every section below the folder that has detections is listed. Cell Curator remembers the last folder, section
and channel, the window position and your display settings; **Reopen** on the start screen takes you back.

---

## The window

![Cell Curator with a page of real WFA detections, regions numbered](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/curator_annotated.png)

**① Top bar.** *Open folder…*; the section list; one button per channel of the section (`ECM1` is WFA on page 1,
`PV2` is PV on page 2); the display mode; *Brightness* and *Gamma*; *Even tiles [t]*; *Undo*, *Redo*; *Keys [?]*.

**② Queues.** What there is to review, with counts:

| Queue | What is in it |
|-------|---------------|
| **Review** | Cells nobody has decided yet. This is where you work. |
| **Flagged** | Cells you flagged to come back to |
| **Close pairs** | Kept cells so close together they may be one cell found twice |
| **Vanished good** | Kept cells whose detection disappeared after detection was run again |
| **Browse Good / Bad / Uncertain** | Cells you already labeled, to look through again |
| **Sweep for missed cells** (optional) | A tour of the section to add cells the detector missed |

Under the list, *Left by band* says how many cells remain in each part of the Review queue.

**③ Progress.** Three bars: this channel, this section (all channels) and the whole folder; then your pace in cells
per minute and the time left.

**④ Assist.** Where the page proposals come from and how good they are. See [Assist model and
audit](https://github.com/dstolz/counting_perineuronal_nets/wiki/Assist-Model-and-Audit). Below it: *Audit report…*,
*Training…* and *Score edited cells*.

**⑤ Sections.** Every section in the folder with the share of its cells reviewed; a check mark means a channel is
complete. Click one to open it.

**⑥ What Enter will do.** The line above the tiles names the page (its band of P(Good), its range, the page number)
and says exactly what Enter will do, for example *"Enter: mark the 85 untouched tiles Good"*.

**⑦ The page of tiles.** Each tile is a crop 44 µm across, centered on one detection. Its border shows its state; the
legend ⑧ underneath names the colors. *Map view [Tab]* at the top right swaps the tiles for the
[map](https://github.com/dstolz/counting_perineuronal_nets/wiki/Working-on-the-Map).

**⑨ Inspector** (right). The cell under the mouse pointer, enlarged three ways (the channel you are reviewing, the
other channel, and both overlaid), with its scores, P(Good), label and flag; a note field (type, then Enter);
and buttons for every action, each with its key. The other tabs: *Map* (a small overview of the section),
*Audit* (the [audit report](https://github.com/dstolz/counting_perineuronal_nets/wiki/Assist-Model-and-Audit#the-audit-report))
and *Training* ([Improving the models](https://github.com/dstolz/counting_perineuronal_nets/wiki/Improving-the-Models)).

**⑩ Status bar.** What just happened, or what went wrong. Errors never open a dialog; they appear here. At the right
end: *Subject…* (what the lab database says about the animal of this section, shown only when you press it, so
that you decide on cells without seeing the animal's group), *Database…* and the [lab database lamp](https://github.com/dstolz/counting_perineuronal_nets/wiki/Troubleshooting#the-database-lamp-is-gray-or-orange).

Hover over any control to see what it does, its key, and why it is grayed out when it is.

---

## A section from start to finish

1. **Review pages** until the Review queue is empty: mark the exceptions, press Enter. Decide each gray-bordered
   audit tile with `g`, `b` or `u`. ([Reviewing pages](https://github.com/dstolz/counting_perineuronal_nets/wiki/Reviewing-Pages))
2. **Look at the map** (`Tab`): draw exclusion regions over damaged tissue, add cells the detector missed.
   ([Working on the map](https://github.com/dstolz/counting_perineuronal_nets/wiki/Working-on-the-Map))
3. **Clear the checklist** that appears when the queue is empty: flagged cells, close pairs.
4. **Mark source complete.** The channel's final list, `<image>_ECM1_final.csv`, is written.
   ([Finishing a section](https://github.com/dstolz/counting_perineuronal_nets/wiki/Finishing-a-Section))
5. Press **`n`** for the next channel that still has work, and repeat.

In the lab's sections a WFA channel has about 800 to 1,250 detections and a PV channel about 2,000 to 2,250. At
90 tiles a page (the window size of these screenshots) that is about 10 to 15 pages for WFA and 23 to 26 for PV,
audit pages included. A larger window, or smaller tiles (`-`), puts more on a page.

---

## Your work is safe

- **Saved as you go.** Every decision is written to disk the moment you make it, and a full copy is saved a
  couple of seconds after you stop. If MATLAB crashes, nothing is lost: the next time the channel opens, the
  changes are replayed.
- **Undo.** `Ctrl+Z` undoes your last action (one Enter, one drag, one lasso or merge is one step) and brings the
  page it was made on back on screen; `Ctrl+Y` redoes. Up to 1,000 steps.
- **The detector's file is never changed.** Your decisions live in separate files beside it. See [Results and
  output files](https://github.com/dstolz/counting_perineuronal_nets/wiki/Results-and-Output-Files).
- **One window per channel.** A channel can be edited in only one Cell Curator window at a time. If you open it
  in a second window (or on another computer), that one opens it read-only and says who has it.

---

## If you used the older tools

*Cell Localization QC* and *Cell Neighbor Resolver* no longer exist; Cell Curator replaced them. The first time
Cell Curator opens a channel, it imports once what they saved: QC labels (Good, Bad, Uncertain; *Ignore* and custom categories become a flag with a
note) and the resolver's merges, moves and added points. The old files are left as they are. After that, use
only Cell Curator on that channel.

---

**Next:** [Reviewing pages](https://github.com/dstolz/counting_perineuronal_nets/wiki/Reviewing-Pages)
