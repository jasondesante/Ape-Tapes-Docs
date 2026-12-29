---
description: Your files, in folders, on Arweave — drives, snapsharts, sharing, and a public viewer
---

# Foldars — The File Browser

Every other tool on this site makes files: The Audio Uploader makes audio, The Metadata Maker makes metadata, the Manifest Maker makes manifests. **Foldars** (`/#/foldars`) is where files live afterwards — a real folder browser for everything you've uploaded, the way a computer was supposed to work.

One thing to understand first, because it's the whole trick: **foldars never copies your files.** A file in foldars is a pointer — its name and its transaction id — arranged into folders that make sense to you. The bytes themselves sit on Arweave where you uploaded them, and they stay there no matter how you rearrange them. Moving a file between ten folders costs nothing and moves nothing. Delete a folder and the file is still on the weave, exactly where it was. The folders are yours; the files are permanent.

## What's In Here

* **[Drives And Folders](drives-and-folders.md)** — virtual drives, the reserved folders (Unsorted, Trash, Local Metadata), filing, and the auto-filing that catches your new uploads.
* **[Views And Selection](views-and-selection.md)** — columns, grid, and list; band-selecting, keyboard work, dragging, undo, and the details drawer.
* **[Snapsharts](snapsharts.md)** — saving a drive to Arweave as a permanent, versioned snapshot. *Snapshart* is the site's word for it — you'll see it all over the UI.
* **[Sharing A Snapshot](sharing.md)** — LIVE and FROZEN links, and how the site proves a drive belongs to its original creator.
* **[The Public Viewer](the-public-viewer.md)** — the page at `/#/snap/...` where anyone can browse a shared snapshot, wallet or not, and pull it into their own foldars.
* **[Importing Into Foldars](importing.md)** — foldars snapshots, plain Arweave manifests, and SART backups of ArDrive drives. Folders from other apps arrive intact.
* **[Exporting And Downloads](exporting-and-downloads.md)** — the same formats going the other way, plus the zip downloader with pause-and-resume.
* **[How Snapshots Stream](how-snapshots-stream.md)** — the builder-facing story of why a shared snapshot loads folder-by-folder instead of all-at-once. With [Inside The Pack](inside-the-pack.md) for the byte-level format.

***

The short version of why any of this exists: a folder structure is *the* way humans organize files, and on Arweave nothing ever had one. Uploads landed as flat lists of transaction ids, and every app that wanted folders had to invent its own private ones. Foldars' formats are open — snapshots, packs, and the SART interchange are all documented in these pages — so a folder tree built here can travel to another tool, and a tree built somewhere else can land here, unharmed.
