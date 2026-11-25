The **Cell Dataset Manager** is the place to start and to come back to. Point it at the folder that holds your
sections and it lists every one of them with how far it has got (detected, in curation, curated, recorded in
the lab database), previews the image with its cells, and opens
[Cell Discovery](https://github.com/dstolz/counting_perineuronal_nets/wiki/Detecting-Cells)
or [Cell Curator](https://github.com/dstolz/counting_perineuronal_nets/wiki/Curating-Cells) on the section you
pick.

```matlab
CellDatasetManager('D:\HISTOLOGY')    % open and scan a folder
CellDatasetManager                    % open empty, then Browse... and Scan
```

![The Dataset Manager with one section curated, one in curation and one only detected](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/manager_annotated.png)

*Three real sections: one curated, one in curation, one only detected. ① the folder and **Scan**, ② totals
for the whole folder, ③ finding the section to work on, ④ one row per section, ⑤ the selected section and its
channels (sources), ⑥ the buttons that open the other tools, ⑦ the image preview: here both pages merged, WFA
in magenta and PV in green, with a dot for every detection, ⑧ the lab database.*

---

## ① Scanning a folder

Type or **Browse…** to the parent folder and press **Scan** (or Enter, or `F5`). Every folder below it is
searched. The Manager finds sections by their images and `*_locs.csv` files, so no setup is needed. Scan again
whenever files have changed outside the tools; when you close Cell Discovery or Cell Curator after opening it
from here, the Manager scans again by itself and keeps your selection. A scan that takes more than about a
second shows a progress window with **Cancel**.

## ② The totals

Across the whole folder, whatever the list below is narrowed to: the number of sections (*Datasets*), how
many of them still have no detections (*To detect*), channels (*Sources*) and detections, the share of all
cells a person has reviewed, how many channels are marked complete (*Sources curated*), the kept cells, and
how many completed channels are in the lab database.

## ③ Finding the section to work on

- **Find**: type words; only sections with every word in their name, subject, section, folder or status stay
  listed. `1127 curating` lists the sections of animal 1127 that are in curation. `Ctrl+F` puts the cursor
  there.
- **Show**: *All datasets*, *To detect* (an image, no detections yet), *To curate* (detected, nothing
  reviewed), *In curation*, *Curated*, or *Database: not sent*.
- **Next to curate** (`Ctrl+E`): selects the next listed section that is not finished, and in it the first
  unfinished channel. Then press **Enter**.
- **Export report…**: writes a CSV with one row per channel of every section found: subject, section,
  detections, reviewed, Good, Bad, kept, complete, the lab database state, and the path of the channel's
  `_final.csv`. Use it to see what is left, or as the table to start an analysis from.

## ④ The sections

One row per section:

| Column | Meaning |
|--------|---------|
| **Subject**, **Section** | The animal and the section and hemisphere, read from the file name. Empty when the name does not follow the lab's convention. A subject in red is not in the lab database (see ⑧) |
| **Name** | The image name (widen the window or the column to see it all; the selected section shows it in full below) |
| **Sources**, **Detections** | Channels with detections, and detections in all of them |
| **Rescored** | Channels with Stage-2 scores out of channels found, for example `2/2` |
| **Reviewed %** | Share of the section's cells you have decided |
| **Curated** | Channels marked complete in Cell Curator, for example `1/2` |
| **Kept** | Kept cells: labelled Good by a person, reviewed, outside every exclusion region |
| **Status** | `New (image only)` → `Detected` → `Rescored` → `Curating` (review started in Cell Curator) → `Curated` (every channel marked complete) |
| **Database** | Where the lab database records of the completed channels are (see ⑧) |

Click a column header to sort. **Enter** or a **double-click** opens the section in Cell Curator (Cell
Discovery when it has no detections yet).

Each section is listed once. (Until 24 November 2026 the lab's file names made every section appear twice,
once as an image on its own.)

## ⑤ The selected section

Click a section to see it described in words (subject, section, hemisphere, stain, image, folder, progress)
and its channels: the page each came from, its detections, whether it was rescored, how many cells were
reviewed, labelled Good and Bad, and kept, whether the channel is marked complete, and its lab database
record. The **Legacy** column says what the two older tools left behind, if anything (a QC file, a resolved
locs file); Cell Curator imports both the first time it opens the channel. Click a channel to open that one
with **Curate…**; a double-click opens it directly.

## ⑥ Opening the other tools

| Button | What it does |
|--------|--------------|
| **Detect cells…** | Opens [Cell Discovery](https://github.com/dstolz/counting_perineuronal_nets/wiki/Detecting-Cells) already searching this section's folder. |
| **Curate…** | Opens [Cell Curator](https://github.com/dstolz/counting_perineuronal_nets/wiki/Curating-Cells) on the whole folder you scanned, showing the selected section (and the selected channel, if you clicked one). You can then go on from one section to the next without coming back. **Enter** in the list does the same. |
| **Set active locs…**, **Set active image…** | Choose which file counts when a section has several versions of it. Rarely needed. Cell Curator always reads the detector's own `*_locs.csv`. |
| **Open folder**, **Open manifest** | Show the section's folder, or its manifest file. |

## ⑦ The image preview

The preview appears a moment after you stop moving through the list, and a section you looked at before comes
back at once.

- **View**: *Individual pages* shows each page in grey; *Colorized composite* tints the pages and merges them.
- Click a picture to open it full size, where you can zoom and pan. The scale bar comes from the TIFF's
  calibration.
- **Cell locations** draws a dot for every detection. **Colour** chooses how:

| Colour | Dots coloured by |
|--------|------------------|
| **Uniform** | one colour per channel |
| **By page** | the page's tint (matches the composite) |
| **By rescore** | the Stage-2 rescore. Its colour key runs from 0 to 1. The ordinal-regression scorers give values from about −7 to +7, so nearly every dot ends up at one end of the key: blue for values of 0 or less, red for 1 or more. |
| **By class** | your labels from Cell Curator: Good, Bad, Uncertain; grey for cells not reviewed yet. Merged duplicates are not drawn. |

![A curated section with its two pages coloured by class](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/manager_curated.png)

*The curated section with **By class** colouring: each page shows its own channel's labels.*

## ⑧ The lab database

When you mark a channel complete in Cell Curator, a record of that curation is written beside its files and,
on a computer set up for the lab database, queued to be sent. The Manager shows where those records are.
Nothing depends on the database: without it every tool works the same, and the buttons say what is missing.

| Database column | Meaning |
|-----------------|---------|
| *(empty)* | No record: no channel of the section is marked complete |
| **kept here** | The record is beside the files and not in this computer's outbox: the database was turned off here, its client is not installed, or the record was made on another computer |
| **waiting** | In the outbox; sent when the server answers |
| **sent** | Sent to the lab database from this computer |
| **needs you**, **refused** | Waits for a person, or was refused. Select the section: the channel's row says why. Fix it in the Database window |
| **(changed since)** | You went on curating after the record was made. Marking the channel complete again records the new state |

At the right end of the status bar:

- **Check subjects** asks the lab database which of the animals named by the file names it has (a few
  seconds at most). An animal it does not have is shown in red: its records wait in the outbox until the
  animal is added to the database or assigned in the Database window. The answers are remembered, so later
  scans show them without asking.
- **Queue records** puts records that are only *kept here* into the outbox.
- **Database…** and the lamp open the window every lab toolbox shares: the server, your login, the folders
  mapped on this computer, and the outbox. The Database column follows the outbox while records are sent.

![One section with both records sent, and one whose record waits to be sent](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/manager_database.png)

*The first section's two records were sent; the selected section's WFA channel has just been marked complete
and its record waits in the outbox (the lamp counts it).*

---

## The manifest

Next to each image the tools keep a small file, `<image>.celldataset.json`, recording which models and settings
produced the results and which stages are done. A scan brings it up to date from the files that are actually
there, so it cannot drift out of date (and a scan of a folder where nothing changed writes nothing). You never
need to edit it; if you delete it, the next scan rebuilds it and only the history of settings is lost.

---

**Next:** [Detecting cells](https://github.com/dstolz/counting_perineuronal_nets/wiki/Detecting-Cells) ·
[Curating cells](https://github.com/dstolz/counting_perineuronal_nets/wiki/Curating-Cells)
