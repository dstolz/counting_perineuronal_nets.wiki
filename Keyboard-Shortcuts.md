Every key [Cell Curator](https://github.com/dstolz/counting_perineuronal_nets/wiki/Curating-Cells) understands. Press
**`?`** in the window (or the *Keys [?]* button) to see the same list there; **Esc** hides it. Hover over any
button for its key.

![The list of keys inside Cell Curator](https://github.com/dstolz/counting_perineuronal_nets/wiki/images/curator_keys.png)

## The five you need most

| Key | |
|-----|--|
| **Click** | Make a tile the exception (opposite of the page's proposal) |
| **Right-click** | Uncertain |
| **Enter** | Confirm the page: every untouched tile gets the proposed label |
| **`g` `b` `u`** | Good, Bad, Uncertain for the tile under the pointer (needed for gray-bordered audit tiles) |
| **Ctrl+Z** | Undo |

## Review

| Key | What it does |
|-----|--------------|
| `g` | Label the tile Good (the tile under the pointer, else the cursor; or every selected tile). On the map: the selected cells |
| `b` | Label the tile Bad |
| `u` | Label the tile Uncertain |
| `f` | Flag the tile for later, or remove its flag |
| `x` | Clear the tile's label and flag (back to untouched) |
| `Backspace` | Same as `x` (in a sweep: the previous field) |
| `Enter` | Confirm the page: untouched tiles get the proposed label; next page. On the map: what the line above the map says |
| `Space` | Same as Enter |

Enter and Space must be **released between pages**, and a page must have been on screen for at least 0.3 s, so
holding the key down can never confirm pages you did not see.

## Moving around

| Key | What it does |
|-----|--------------|
| `PgUp` | Previous page (still editable). Map: previous pair or field |
| `PgDn` | Next page **without confirming**: the untouched tiles stay in the queue. Map: skip the pair, next field |
| `←` `→` | Move the cursor one tile left or right (map: previous or next pair or field, else pan) |
| `↑` `↓` | Move the cursor up or down one row (map: pan) |
| `n` | Open the next channel that still has cells to review |
| `Ctrl+→` | Next channel in the folder (channel, then section) |
| `Ctrl+←` | Previous channel in the folder |
| `Tab` or `v` | Switch between the gallery of tiles and the map of the section |
| `.` | Show the pointed-at (or cursor) cell on the map, selected |

## Display

| Key | What it does |
|-----|--------------|
| `o` | Cycle the display: target, overlay, companion, side by side |
| `c` (hold) | Show the other channel while the key is held |
| `[` `]` | Darker, brighter tiles |
| `;` `'` | Darker, brighter mid-tones (gamma) |
| `0` | Brightness and gamma back to the default of this channel |
| `t` | Even tiles on or off: each tile scaled so its cell shows at a typical level, not too bright or too dark |
| `+` `-` | Larger tiles (fewer per page), smaller tiles (more per page); on the map: zoom in, out |

## Map

| Key | What it does |
|-----|--------------|
| `s` | Select tool (click a cell; Shift+click adds; drag pans) |
| `a` | Add tool (click where a cell was missed; Shift+click snaps it to the center of the structure) |
| `m` | Move tool (drag a cell to its place; hold Shift as you let go to snap it) |
| `l` | Lasso tool (draw around cells) |
| `e` | After a lasso: make the area an exclusion region |
| `j` | Merge: the lassoed cells into one, or the close pair on screen (the higher-scored cell is kept) |
| `k` | Close pairs: keep both cells |
| `Del` | Remove the selected exclusion region |

## Other

| Key | What it does |
|-----|--------------|
| `Ctrl+Z` | Undo the last change; its page comes back on screen |
| `Ctrl+Y` | Redo the change just undone |
| `Ctrl+S` | Save now (every change is also saved as you go) |
| `?` | Show or hide the list of keys |
| `Esc` | Clear the selection; hide the list of keys. Map: cancel, back to the Select tool |

Keys are ignored while you type in the note field.

## Mouse

| On the tiles | Effect |
|--------------|--------|
| Click | Make the tile the exception; click again: untouched |
| Right-click | Uncertain; again: untouched |
| Drag | The same change on every tile you pass |
| Shift+click | Select tiles; keys then act on all of them |
| Point | The cell appears enlarged in the Inspector |

| On the map | Effect |
|------------|--------|
| Wheel | Zoom about the pointer |
| Drag | Pan (Select and Add tools) |
| Click | Select a cell; Shift+click adds to the selection; inside an exclusion region: select the region |
| Double-click | Show the cell in the gallery |
| Add tool | Click where a cell was missed; Shift+click snaps it to the center |
| Move tool | Drag a cell to its place; hold Shift as you let go to snap it |
| Lasso tool | Draw around cells; a bar offers label, exclude and merge |
