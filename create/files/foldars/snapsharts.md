---
description: Saving a drive to Arweave as a permanent, versioned snapshot
---

# Snapsharts

A **snapshart** is a saved snapshot of a drive — the whole folder tree, published to Arweave as one permanent, versioned file. *Snapshart* is the site's word; you'll see it in every button and dialog.

The reason to save one: a snapshot is **shareable** and **permanent**. Your working drive is local to your browser; a snapshart is on the weave, addressable by anyone, forever, and it carries your folder structure with it. Save one and you can hand out a link, import it on another device, or hand the file itself to another tool.

## Saving One

**Save snapshart** lives in the drive menu (and in the page head). What happens:

1. **The prep screen tells you the truth first.** How many changes since your last snapshart, how many files, what's excluded (files with no data pointer yet — placeholders the importer parked, which "will not publish"), what's staged, how many empty folders, and the price in your currency before anything is signed. You can rename the drive right there.
2. **Compress is on by default.** The compressed format (see [How Snapshots Stream →](how-snapshots-stream.md)) is smaller on the wire and lets the public viewer stream it folder-by-folder. Both sizes are quoted before you commit, and past **20,000 files** compression locks on — at that scale a JSON snapshot isn't just slower for every visitor, it stops being practical at all.
3. **Sign & publish** signs with your connected wallet and uploads one file. Your local drive is saved *before* the upload starts, so a failed upload costs you nothing.
4. **The receipt lands in Unsorted → Files**: `snapshart-rev-N.json`, one per save (the last one wins), plus the new transaction id in a dialog when it's done. A background check then compares bytes across gateways and tells you honestly whether the network is serving your snapshot yet.

## What Gets Published

The tree, with rules:

* **Local Metadata never publishes** — your local metadata drafts stay yours.
* **Unsorted publishes by default.** There's a toggle if you want to share the curated drive without the landing pad.
* **Trash never publishes.**
* **Empty folders carry in the compressed format** (the JSON format structurally can't — it's a manifest of files, and an empty folder has no files). The prep screen says which way it'll go.

## Versions

Every snapshart is a new transaction linked to the previous one: a revision number (`Drive-Rev`) and a pointer to the last published transaction (`Prev-Index`). Nothing is ever edited — publishing version 12 doesn't touch version 11; both live on the weave forever.

The sidebar counts your **changes** against the last snapshart continuously — files added, removed, moved, folders renamed — so "should I save another?" is a number you can see, not a guess. The Share dialog re-checks at share time and says so in plain words ("The published snapshot does not include your latest edits: 3 files and 1 folder differ") — a link always shows the published version until you save the next snapshart.

Two special cases the flow handles honestly:

* **Already saved** — if Arweave already has exactly this version, the site doesn't upload a duplicate; it adopts the existing transaction as your new head.
* **Forked** — if the chain's newest version isn't yours (another wallet published to the same drive id — rare, and the site proves ownership rather than assuming), you get a warning and the choice to publish anyway. Full details in [Sharing A Snapshot →](sharing.md).

***

A saved snapshot is a link waiting to happen: [Sharing A Snapshot →](sharing.md).
