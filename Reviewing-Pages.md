Most of curation is looking at pages of tiles. Each page holds cells the model rates alike, and the whole page
carries **one proposed label**, Good or Bad. You only touch the tiles that disagree with it, then press **Enter**.

![A Good-proposed page of real WFA detections with a few exceptions marked](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/curator_review.png)

*The first page of a real WFA channel, proposed Good. In the bottom row two tiles were clicked to Bad (full
orange border), one was marked Uncertain (yellow) and one flagged (pink corner); the top-left tile was labelled
Good with `g` (full green), and the white outline below it is the keyboard cursor. The untouched tiles have the
muted green border of the proposal: Enter will label all 85 of them Good, as the line above the tiles says.*

---

## Reading the tiles

Each tile is a crop 44 µm across, centred on one detection. All tiles of a page share one brightness setting, so
differences in brightness between tiles are real. The border says the tile's state; the legend under the page
uses the same words.

![The tile states, from the legend under the gallery](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/curator_legend.png)

| Border | Meaning |
|--------|---------|
| **Muted green** or **muted brown** | *Proposed*: untouched; Enter gives it the page's proposal (green = Good, brown = Bad) |
| **Full green** | Good |
| **Full orange** | Bad |
| **Yellow** | Uncertain |
| **Grey** | **Audit tile**: no proposal, decide it with `g`, `b` or `u` ([below](#audit-tiles-grey-border)) |
| **Pink corner** | Flagged for later |
| **White outline** | The keyboard cursor |
| **Light-blue outline** | Selected (Shift+click) |

What counts as Good is a decision for your study: agree on it before several people curate the same sections.
*Uncertain* is for the cells you cannot decide; they are not counted.

---

## Mark the exceptions, then press Enter

| To | Do |
|----|----|
| Make a tile the exception (the opposite of the proposal) | **Click** it. Click again to make it untouched |
| Mark a tile Uncertain | **Right-click** it. Right-click again to make it untouched |
| Change many tiles the same way | Hold the button and **drag** across them |
| Label with the keyboard | Point at the tile and press `g` (Good), `b` (Bad) or `u` (Uncertain). Without a pointer, the keys act on the cursor tile (move it with the arrow keys) |
| Act on several tiles at once | **Shift+click** them, then `g`, `b`, `u`, `f` or `x` (`Esc` clears the selection) |
| Clear a label | `x` or Backspace |
| Flag a cell to come back to | `f` (again to remove the flag) |
| Write a note about a cell | Point at it, type in the Inspector's note field, press Enter |

Then press **Enter** (or Space, or *Confirm page*). Every untouched tile gets the proposed label, the page is
saved and the next page appears. The status bar confirms, for example *"Marked 118 Good · page 3 of 16
confirmed"*.

A flagged cell leaves the review pages and waits in the **Flagged** queue. Before the channel can be completed,
open that queue, give each cell a label (`g`, `b` or `u`) **and press `f` again to remove its flag**: a label alone
leaves the flag in place, and the finish checklist keeps counting it.

> **Each page needs its own Enter.** Enter (and Space) must be released between pages, and a page must have
> been on screen for at least 0.3 s. A held key repeats about 30 times a second; without this rule one long
> press could confirm pages you never saw. The status bar tells you when it ignored a key.

### Bad-proposed pages

Later in the queue come pages of cells the model thinks are *not* cells. They are proposed **Bad**, with muted
brown borders, and here a click makes a tile **Good**:

![A Bad-proposed page: untouched tiles have muted brown borders](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/curator_bad_page.png)

### Going back

- **`←`** (or PgUp) shows the previous page of this session. You can still change it: a click there switches a
  cell between Good and Bad. **`→`**, PgDn or Enter take you forward again.
- On a page with a proposal, `→` does not skip it: it only reminds you to press Enter (or `←` to look back).
- **Ctrl+Z** undoes your last action and shows the page it was made on.
- *Browse Good*, *Browse Bad* and *Browse Uncertain* (left) list the cells you already labelled.

---

## Audit tiles (grey border)

A few tiles on your pages have a **grey border and no proposal**. They are audit tiles: the app uses your answers
on them to measure how reliable bulk confirmation is and how good its model is (see [the audit
report](https://github.com/dstolz/counting_perineuronal_nets/wiki/Assist-Model-and-Audit#the-audit-report)).

![A page with grey-bordered audit tiles; the Inspector hides the pointed-at tile's scores](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/curator_audit_tiles.png)

*Audit tiles (grey borders) mixed into a Good-proposed page. The pointer is on one of them, so the Inspector
shows the cell but not its scores.*

- **Decide each one with `g`, `b` or `u`** (or a label button; right-click is Uncertain). A plain click only moves
  the cursor to it. Enter never labels an audit tile.
- **The page waits for them.** If you press Enter while an audit tile is undecided, the other tiles are labelled,
  but the page stays, the cursor jumps to the audit tile, and the status bar says how many are left.
- The Inspector hides an audit tile's scores until you have decided it, so your answer is your own.
- An audit tile is a normal cell otherwise: a Good one is counted like any other.

There are two kinds. **Holdout** tiles are a random sample of cells (the smaller of 400 or 5% per stain across the
folder) that the model never trains on. **Confirm-audit** tiles are about 2% of the tiles you confirmed with
Enter (at least 5 per channel), shown again without a proposal when the channel's Review queue is empty. You do
not need to know which is which.

---

## Seeing the cells better

| Key | Does |
|-----|------|
| `o` | Cycle the display: **target** (the channel you review), **overlay**, **companion** (the other channel), **side by side** |
| `c` (hold) | Show the other channel while held |
| `[` `]` | Darker, brighter |
| `;` `'` | Darker, brighter mid-tones (gamma) |
| `0` | Back to this channel's default brightness |
| `+` `-` | Larger tiles (fewer per page), smaller tiles (more per page) |

Each channel starts with a brightness worked out from its own cells, so dim cells are visible; the keys and the
*Brightness* and *Gamma* sliders work from there.

The overlay puts the channel you are reviewing in green and the other one in magenta, which helps when deciding
whether a net surrounds a PV cell:

![Overlay display: WFA in green, PV in magenta](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/curator_overlay.png)

*Side by side* shows both channels in each tile:

![Side-by-side display](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/curator_side.png)

The PV channel of the same section is reviewed the same way. This is its first page; 13 of its tiles are audit
tiles (grey border):

![The first page of the PV channel](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/curator_pv.png)

---

## Tips for speed

- **Look at the whole page first, then click.** You only touch the tiles that disagree with the proposal.
- **Middle pages come first.** The pages the model is least sure about are shown while you are fresh; the
  clear-cut pages at the end go faster.
- **Use Uncertain sparingly.** Uncertain cells are not counted. Flag (`f`) a cell you want to see on the map
  before deciding, then label it from the *Flagged* queue.
- **Check your pace** under *Progress*: cells per minute over your last five pages, and the time left.

---

**Next:** [Working on the map](https://github.com/dstolz/counting_perineuronal_nets/wiki/Working-on-the-Map)
