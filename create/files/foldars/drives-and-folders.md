---
description: Virtual drives, the reserved folders, filing, and trash
---

# Drives And Folders

## Drives

A **drive** is a self-contained folder tree - its own root, its own folders, its own snapshot history. Make as many as you want from the drive picker at the top of the page.

The first one is special: **My Files** is your default drive, it keeps its name, and it's where everything automatic happens. New uploads land there, receipts land there, and it's the only drive that carries the staging folders. Other drives start clean - no staging, no Unsorted - which is what you want for a curated collection or an import.

Drives are **virtual**: the same transaction id can sit in two drives, or in two folders of one drive, and it's still one file on Arweave. Aliases are legal on purpose - a track can live in "Masters" and in "2026 Releases" without duplicating a byte.

## The Reserved Folders

Three root folders have jobs, and the site manages them:

* **Unsorted** - the landing pad. Everything you upload gets filed here automatically (more below), sorted into category folders: Audio, Files, Metadata, Manifests, Playlists - the same five kinds of files a collection is built from, on its way from thicc metadata to a published manifest.
* **Trash** - deleting a file or folder moves it here. Details below.
* **Local Metadata** - a view onto metadata files The Metadata Maker has made on this device that haven't been uploaded yet. The folder is always empty as a folder; the rows come from the files themselves. Details below.

The names are reserved at the root level only. A folder called "Trash" three levels deep is just your folder called Trash, and the site leaves it alone.

## Trash

Nothing is ever gone from a drive until you purge it. Deleting moves things into Trash, restore puts them back where they were, and anything left sitting there for **90 days** is emptied on its own. Purging is permanent, and the site keeps a private veto list so a re-import or a sync can't resurrect something you explicitly destroyed. The **Global Trash** view (from the sidebar) shows Trash across all your drives at once.

## The Auto-Filing

When you upload anything anywhere on the site, it shows up in Unsorted on My Files. A few guardrails make it behave:

* Files you imported into foldars deliberately are never re-filed by the auto-filer.
* Anything you've dismissed or already filed stays filed.
* The pass works while you're looking at another drive too - it files into My Files in the background and aborts if you switch back mid-pass.

### Local Versus Uploaded

The Local Metadata folder runs on a local/uploaded distinction worth understanding before you delete anything:

* **Local** files exist only on this device - no transaction id yet, still freely editable. Rows carry a **local** tag so you can tell at a glance.
* **Upload** a local file (from its menu) and it becomes permanent: it gets a tx\_id and can never be changed, only superseded by a re-upload. The uploaded copy appears alongside with an **uploaded** tag.
* That pairing is the safety system: once a file says **uploaded**, the local one is **safe to delete** - the permanent version is on the weave. Keeping the local around is still worth it when you plan to keep editing.
* **Upgrade Metadata** - on an audio file or a local metadata file, from the details drawer or the menu - sends the file into The Metadata Maker loaded and ready to enhance. That's the whole "plain audio to thicc metadata" workflow, and it starts with a click in this browser.
* And the standing rule: **Local Metadata never publishes.** A snapshart of your drive carries none of your drafts.
