---
description: Columns, grid, and list; selection, drag, keyboard, and the details drawer
---

# Views And Selection

## The Three Views

The view switcher sits in the toolbar, and the page remembers your choice per wallet:

* **Columns** - Finder-style: click a folder and it opens into the next column, three at a time.
* **Grid** - cover-forward cards, the same look as the rest of the site.
* **List** - the workhorse: sortable columns for name, type, size, and upload date. Click a header once for A to Z, again for Z to A, a third time to drop the sort.

All three are virtualized - scroll a folder of twenty thousand files and the page renders only what's on screen, so nothing gets slower as the folder gets bigger.

## Selecting Things

Everything you'd expect, plus a few you wouldn't:

* **Click** selects; click again to deselect. **Shift-click** selects the range from where you started. **Cmd/Ctrl-click** adds and removes individually.
* **Drag on empty space** for a band selection (a marquee) - it sweeps rows and cards as it goes, and other columns keep whatever they had. A click on true empty space clears the selection instead.
* **Cmd/Ctrl+A** selects everything visible. **Escape** lets go.
* **Arrow keys** walk the current view, wrapping in the grid, stepping between columns in columns view. The view scrolls the selection into view as it goes.
* Selection survives navigation: select five files, walk into a folder, come back - they're still selected.

## Moving Things

Drag rows, cards, or a whole multi-selection onto any folder - in the view, onto a breadcrumb in the toolbar, or onto a column. Drop targets light up, and hovering a folder in columns view previews the drill before you commit. Moves are undoable (**Cmd+Z**, redo on **Cmd+Shift+Z**, 200 steps deep), and so are renames, creates, and deletes. The guardrails: you can't drop a folder into itself or its own descendants, staging and Local Metadata don't accept drops from outside, and moves between drives are a single undoable step too.

Renaming is inline - slow double-click or the menu - with the site's normal collision rules: same name in one folder becomes "name (2)", and the reserved root names protect themselves.

## The Details Drawer

Click the **Details** button (or the eye on any row) and the drawer docks on the right - it never covers your files. Select something and it shows everything the chain knows: preview (images animate, audio plays, manifests preview their file list), transaction id and URL, owner, block, timestamp, and the full tag list. With nothing selected it says so instead of disappearing. On a phone the drawer gets its own spot below the files, same reason.

## Query Mode

The **Arweave** chip in the toolbar flips the page into a search of your own uploads on chain - by wallet tag, filtered to audio, files, metadata, manifests, or playlists. Searching a **transaction id** pulls that exact file from the weave, yours or anyone's. Results open in the same drawer, and a **+** on any result files it into your Library's Unsorted like any other upload - which is the point, since files in your Library are the ones The File Picker can reach from The Metadata Maker, the Manifest Maker, and everywhere else they're asked for. Leaving query mode returns you to your folders untouched.

***

Everything above lives in your browser. The next page is about putting a drive somewhere permanent: [Snapsharts →](snapsharts.md).
