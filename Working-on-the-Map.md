The tiles show cells one by one; the map shows the whole section. Use it to add cells the detector missed, move
badly centered ones, merge duplicates, and cut out damaged tissue.

Press **`Tab`** (or `v`, or *Map view [Tab]*) to switch between the tiles and the map. Your labels, page and
zoom stay where they were.

![The map of a real WFA section during review](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/curator_map.png)

*The map of a WFA section part-way through review: cells still to review are filled blue squares; labeled
cells are open circles in their label's color (green Good, orange Bad, yellow Uncertain), so the cell stays
visible inside the ring. The dashed outline is the reference strip.*

---

## Getting around

| Do | Effect |
|----|--------|
| Mouse wheel | Zoom about the pointer |
| Drag | Pan |
| **Whole section** | Show everything |
| `.` on a tile in the gallery | Show that cell on the map, selected |
| Enter or double-click on the map | Show the selected cell in the gallery |
| Click in the **Map** tab on the right | Jump the big map to that place |

![A cell shown on the map from the gallery with the . key](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/curator_map_zoom.png)

*Pressing `.` on a tile shows its cell on the map, zoomed in and selected (blue outline).*

---

## Tools

The tool buttons are on the map's bar:

| Tool | Key | What it does |
|------|-----|--------------|
| **Select** | `s` | Click a cell to select it (Shift+click adds more). Then `g`, `b`, `u`, `f` or `x` act on the selected cells. Click inside an exclusion region to select the region. |
| **Add** | `a` | Click where the detector missed a cell: a Good cell is added there. **Shift+click** snaps it to its center (below). A click on an existing cell selects it instead. |
| **Move** | `m` | Drag a cell to where it belongs. Its tile is cut again at the new place. **Hold Shift as you let go** to snap it to its center (below). |
| **Lasso** | `l` | Draw around cells, then choose what to do with them (below). |

`Esc` goes back to Select from any tool.

**Snap to center** (hold **Shift**): Shift+click with the Add tool, or hold Shift as you release a cell you are
moving, and the cell lands on the center of the stained structure nearby (the hole of a net, the body of a PV
cell). If no structure is found there, the cell goes where you put it and the status bar says so. Without Shift it
goes exactly where you click or drop it. Press Shift after you start the drag: Shift+press on a cell selects it
instead of moving it.

![A cell added with the Add tool and snapped](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/curator_add.png)

*A cell added with the Add tool (selected, right of center). The snap found no stained structure at that spot, so the status bar says the cell was placed where you put it. The Inspector shows it as "Added by
hand" with no score yet.*

Cells you add or move have no rescore for their new position. That does not stop you completing the channel;
see [Score edited cells](https://github.com/dstolz/counting_perineuronal_nets/wiki/Finishing-a-Section#cells-waiting-for-a-score).

### The lasso

Draw around some cells; a bar appears:

![The lasso around five cells, with its action bar](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/curator_lasso.png)

*A lasso (blue outline) around five cells; the bar above the map offers what to do with them.*

| Action | Key | Effect |
|--------|-----|--------|
| **Good** / **Bad** / **Uncertain** | `g` `b` `u` | Label every cell inside (one undo step) |
| **Exclude region** | `e` | The area becomes an exclusion region |
| **Merge into one** | `j` | The cells are one cell detected several times: the highest-scored is kept, the others are marked as merged into it |
| **Cancel** | `Esc` | Forget the lasso |

---

## Exclusion regions: tissue you do not want counted

Lasso a fold, a tear, a bubble or a damaged edge and press **`e`**. The region applies to **every channel of
the section**, not only the one on screen. Cells inside it leave the review, the counts and the final list.
Their labels are kept, so deleting the region brings them back.

![An exclusion region over the edge of a real section, selected](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/curator_exclusion.png)

*An exclusion region (hatched) drawn over the pial surface of a WFA section and then selected. The bar says how
many cells it holds and offers **Remove region [Del]** or **Keep it [Esc]**. The cells inside are dimmed and no
longer counted, in both channels. The dashed line is the reference strip.*

To remove a region later: click inside it with the Select tool, then **Del**. `Ctrl+Z` undoes adding or removing
one.

---

## Close pairs: one cell found twice?

The **Close pairs** queue (left) shows kept cells within 16.6 µm of each other, one pair at a time, zoomed in on
the map:

![A close pair on the map with the pair bar](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/curator_pairs.png)

*Two kept PV cells 6.6 µm apart (for this example one of them was added by hand). The line above the map says
what Enter will do: merge them and keep the higher-scored cell.*

| Button | Key | Effect |
|--------|-----|--------|
| The proposal | Enter | Merge if the two are under about 8 µm apart, otherwise keep both. The button says which |
| **Merge** | `j` | One cell detected twice: keep the higher-scored one |
| **Keep both** | `k` | Two cells: the pair is not shown again |
| **Skip**, **Back** | `→` `←` | Decide later; previous pair |

A merged cell is not labeled Bad: it is simply not counted twice. All close pairs must be resolved before the
channel can be completed. If detection is run again, a new detection right next to a cell you already reviewed
also appears here, proposed as "merge into the reviewed cell".

---

## The missed-cell sweep (optional)

**Sweep for missed cells** (in the Queues list) walks you over the whole section in fields 600 µm wide (change it
in the *Field width* box) with the Add tool on. Click each cell the detector missed, then **Space** for the next
field; Backspace or `←` goes back.

![A sweep field](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/curator_sweep.png)

*Field 5 of 88 of a WFA section (yellow frame), with the Add tool on. Click each net without a marker, then
Space.*

The sweep is needed **only for sections that will be used to retrain the detector**. The detector learns that
everything you did not mark is background, so a training section with unmarked cells would teach it to miss
them. For counting alone you can skip it.

---

## The reference strip

If an ImageJ ROI named `<image name>_roi.roi` sits next to the image (a rectangle, a polygon, or a wide line,
which becomes a strip), it is drawn on the map as a **dashed outline**. It is for orientation only: it does not
exclude, count or limit anything.

---

## Choosing the markers

**Markers…** on the map's bar sets the color and symbol for each state of a cell: to review, Good, Bad,
Uncertain, flagged. *Filled* draws a solid marker; off, only the outline, so the cell stays visible. **OK** keeps
your choice for later sessions, **Cancel** goes back, **Defaults** restores the defaults. The markers change only
the map, not the tile borders.

![The Markers window](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/curator_markers.png)

---

**Next:** [Finishing a section](https://github.com/dstolz/counting_perineuronal_nets/wiki/Finishing-a-Section)
