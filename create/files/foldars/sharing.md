---
description: LIVE and FROZEN share links, who owns the live link, and the public viewer where they land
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

## The Public Viewer

Every link opens **the public snapshot viewer** - a bare, fast page at `/#/snap/...` that renders the published snapshot read-only. No wallet, no login, nothing to install. It is deliberately not the full site: just a foldars mark back to the homepage and the snapshot.

What a visitor gets:

* **Browse** - list, grid, and columns views, breadcrumbs, back/forward, the details drawer, image previews, playable audio through the site's player, open-on-Arweave and download per file.
* **Search** - type in the top bar and the whole snapshot is searched by name, not just the folder you're in. The name index builds itself the moment the page opens, so by the time anyone types, it's done.
* **Identity** - LIVE links show a **Live drive** chip and a verified-publisher line: the creator's address, marked *original creator* because the chain proved it. FROZEN links show a **Frozen snapshot** chip and the publishing wallet. A fork - two versions claiming the same revision - says so on a banner instead of picking silently.
* **Import into my foldars** - one click pulls the whole snapshot into the visitor's own foldars as a *new drive*. It works logged out, and it never touches the creator's publication: the import mints a fresh drive id, so a thousand imports of your drive are a thousand private copies and your chain is untouched.

## How It Loads

It streams. Opening the link fetches a small header; opening a folder fetches exactly the bytes that describe that folder; the details drawer fetches a file's metadata when you look at it. A visitor browsing your snapshot downloads pieces proportional to what they looked at - never the whole file - and every fetched piece is verified against the snapshot's own attestation before it's shown. The page shows its work while it happens: a live feed of every read (gateway, byte range, size, seconds), with a retry if the network stalls. The full mechanism is in [How Snapshots Stream →](how-snapshots-stream.md).

A legacy share (published before the compressed format existed) loads whole instead, shows no drive name, and hides the import button.

## The Small Switches

* **`?frame=1`** - add it to any viewer link to render inside the full site shell instead of the bare page.
* **`?color=%23RRGGBB`** - share links carry the sharer's accent color, so a snapshot keeps a little of its owner's look. The page reads it before anything paints - no flash of the wrong color.

## When A Link Doesn't Work

The viewer's states say what's actually wrong: a garbage link says the link is invalid, a drive with no publications yet says exactly that, a snapshot made by a *newer* version of foldars says "this needs a newer app" instead of misrendering, and a deep link into a folder the snapshot doesn't contain offers "Take me to the root."

***

Taking someone else's snapshot home with you: [Importing And Exporting →](importing-and-exporting.md).
