---
description: LIVE and FROZEN share links, and who owns a drive's live link
---

# Sharing A Snapshot

**Share** lives in the drive and folder menus once a drive has a snapshart. It hands you two links, and the difference between them is the whole feature:

* **LIVE** - `/#/snap/drive/<drive id>`. Always resolves to the *newest* publication by the drive's original creator. This is the link you keep - every future snapshart flows into it, and everyone holding the link always sees the latest.
* **FROZEN** - `/#/snap/tx/<transaction id>`. Permanently that one snapshot, whatever happens later. This is the link for citations and liner notes.

## Who Gets The LIVE Link

Ownership is **proven, not assumed**, and the proof is the chain itself: the drive's original creator is whoever uploaded the *oldest* transaction carrying that drive id. The site looks that up live, compares it to your wallet, and:

* If you're the original creator - LIVE is yours. Both cards open.
* If someone else published first under this drive id - LIVE stays disabled with a straight explanation: the live link would show *their* latest, not yours. Share the frozen link, or start a new drive for a fresh live link.
* If the check can't complete right now, LIVE conservatively stays off. FROZEN needs no check at all, since a transaction id is its own proof, and always works.

The practical consequence: **copying someone's drive id gets you nothing.** The live link is computed by reading a drive id's full history on chain, not by trusting a tag on one transaction, so copied tags can't fake it. A fork of a drive shares frozen, or mints its own id and starts its own chain.

## The Drift Truth

Because links show the *published* version, the Share dialog compares your current folder (or drive) against the last snapshart before you share:

* "The published snapshot matches what is on this device." - or -
* "The published snapshot does not include your latest edits: 2 files and 1 folder differ. The link shows the published version until the next snapshart is saved."

(Moved folders count the files they carried - the diff says so.) A green check means the link will show exactly what you're looking at; a warning triangle means save another snapshart first if you want the link current. There's a **Preview** button that opens the real public viewer - the preview *is* the page, not a mock-up of one.

## Folder Shares

Sharing a folder produces the same links with a starting path - the recipient lands *inside* your folder, in context, and can walk the whole drive from there. The dialog says this plainly: anyone with the link can browse the entire drive. If the folder you're sharing isn't in the published snapshot yet, you get a save hint instead of a dead link.

***

What's on the other end of those links: [The Public Viewer →](the-public-viewer.md).
