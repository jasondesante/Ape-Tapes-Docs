---
description: Virtual drives, the reserved folders, filing, and trash
---

# Drives And Folders

## Drives

A **drive** is a self-contained folder tree — its own root, its own folders, its own snapshot history. You can make as many as you want from the drive picker at the top of the page.

The first one is special: **My Files** is your default drive, it keeps its name, and it's where everything automatic happens. New uploads land there, receipts land there, and it's the only drive that carries the staging folders. Other drives start clean — no staging, no Unsorted — which is exactly what you want for a curated collection or an import.

Drives are **virtual**: the same transaction id can sit in two drives, or in two folders of one drive, and it's still one file on Arweave. Aliasing is a feature, not a bug — a track can live in "Masters" and in "2026 Releases" without duplicating a byte.

## The Reserved Folders

Three root folders have jobs, and the site manages them:

* **Unsorted** — the landing pad. Everything you upload gets filed here automatically (more below), sorted into category folders: Audio, Files, Metadata, Manifests, Playlists. File things out of it however you like — drag them, right-click and Send to Unsorted's opposite, or use the **File Into** strip that appears above the view while you're inside the Unsorted subtree.
* **Trash** — deleting a file or folder moves it here; nothing is ever truly gone from a drive until you purge it. Trash ages out after **90 days** — anything sitting there that long is emptied on its own. Restore puts things back where they were; the **Global Trash** view (from the sidebar) shows Trash across all your drives at once.
* **Local Metadata** — a little different: it's a view onto metadata files The Metadata Maker has made on this device that haven't been uploaded yet. It's always empty as a folder — the rows come from the files themselves — and it **never gets published**: a snapshart of your drive will not carry your local drafts.

The names are reserved at the root level only. A folder called "Trash" three levels deep is just your folder called Trash, and the site leaves it alone.

## The Auto-Filing

When you upload anything anywhere on the site, it appears in Unsorted on My Files — no button to press, no page to refresh. A few guardrails make it behave:

* Files you imported into foldars deliberately are never re-filed by the auto-filer.
* Anything you've dismissed or already filed stays filed.
* The pass works while you're looking at another drive too — it files into My Files quietly in the background and aborts politely if you switch back mid-pass.

## Trash, Honestly

Trash is soft delete with an honesty policy: **restore is always available** until the 90-day sweep or your own purge, and purging asks. Emptying Trash or purging a single item dismisses it permanently — the site keeps a private veto list so a re-import or a sync can't resurrect something you explicitly destroyed.

***

Structure is only half of it — the other half is how fast you can move through it: [Views And Selection →](views-and-selection.md).
