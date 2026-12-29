---
description: The page at /snap where anyone can browse a shared snapshot — no wallet required
---

# The Public Viewer

Every share link opens **the public snapshot viewer** — a bare, fast page at `/#/snap/...` that renders a published snapshot read-only. No wallet, no login, nothing to install. It is deliberately not the full site: no sidebar, no top bar, just a foldars mark back to the homepage and the snapshot.

## What A Visitor Gets

* **Browse** — list, grid, and columns views, breadcrumbs, back/forward, the details drawer, image previews, playable audio through the site's player, open-on-Arweave and download per file.
* **Search** — type in the top bar and the whole snapshot is searched by name, not just the folder you're in. The name index builds itself the moment the page opens, so by the time anyone types, it's done.
* **Identity** — LIVE links show a **Live drive** chip and a verified-publisher line: the creator's address, marked *original creator* because the chain proved it. FROZEN links show a **Frozen snapshot** chip and the publishing wallet. A fork — two versions claiming the same revision — says so on the banner rather than picking silently.
* **Import into my foldars** — one click pulls the whole snapshot into the visitor's own foldars as a *new drive*. It works logged out, needs no signature, and never touches the creator's publication: the import mints a fresh drive id, so a thousand imports of your drive are a thousand private copies and your chain is untouched.

## How It Loads

It streams. Opening the link fetches a small header; opening a folder fetches exactly the bytes that describe that folder; the details drawer fetches a file's metadata when you look at it. A visitor browsing your snapshot downloads pieces proportional to what they looked at — never the whole file — and every fetched piece is verified against the snapshot's own attestation before it's shown. The page shows its work while it happens: a live feed of every read (gateway, byte range, size, seconds), with a retry if the network stalls. The full mechanism is in [How Snapshots Stream →](how-snapshots-stream.md).

A legacy share (published before the compressed format existed) degrades gracefully: it loads whole, shows no drive name, and hides the import button.

## The Small Switches

* **`?frame=1`** — add it to any viewer link to render inside the full site shell instead of the bare page.
* **`?color=%23RRGGBB`** — share links carry the sharer's accent color, so a snapshot keeps a little of its owner's look. The page reads it before anything paints — no flash of the wrong color.

The viewer plays fairly with its states, too: a garbage link says the link is invalid, a drive with no publications yet says exactly that, a snapshot made by a *newer* version of foldars says "this needs a newer app" instead of misrendering, and a deep link into a folder the snapshot doesn't contain offers "Take me to the root."

***

Getting someone else's snapshot into your own foldars: [Importing Into Foldars →](importing.md).
