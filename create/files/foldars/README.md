---
description: Your files, in folders, on Arweave. Drives, snapsharts, sharing, and a public viewer.
---

# Foldars - The File Browser

Every other tool on this site makes files: The Audio Uploader makes audio, The Metadata Maker makes metadata, the Manifest Maker makes manifests. **Foldars** (`/#/foldars`) is where files live afterwards - a folder browser for everything you've uploaded, built like the file manager on your computer.

One thing to understand first: **foldars never copies your files.** A file in foldars is a pointer - its name and its transaction id - arranged into folders that make sense to you. The bytes sit on Arweave where you uploaded them. Moving a file between ten folders costs nothing and moves nothing. Delete a folder and the file is still on the weave, exactly where it was. The folders are yours; the files are permanent.

## What's In Here

* **[Drives And Folders](drives-and-folders.md)** - virtual drives, the reserved folders (Unsorted, Trash, Local Metadata), filing, and the auto-filing that catches your new uploads.
* **[Views And Selection](views-and-selection.md)** - columns, grid, and list; band-selecting, keyboard work, dragging, undo, and the details drawer.
* **[Snapsharts](snapsharts.md)** - saving a drive to Arweave as a permanent, versioned snapshot. *Snapshart* is the site's word for it - you'll see it all over the UI.
* **[Sharing A Snapshot](sharing.md)** - LIVE and FROZEN links, how the site proves a drive belongs to its original creator, and the public viewer where those links land.
* **[Importing And Exporting](importing-and-exporting.md)** - snapshots, Arweave manifests, and SART backups of ArDrive drives coming in; the same formats going out, plus the zip downloader with pause-and-resume.
* **[How Snapshots Stream](how-snapshots-stream.md)** - the builder-facing story of why a shared snapshot loads folder-by-folder instead of all-at-once, byte format included.

***

The short version of why this exists: a folder structure is the way humans organize files, and on Arweave nothing ever had one. Uploads landed as flat lists of transaction ids, and every app that wanted folders had to invent its own private ones. Foldars' formats are open - snapshots, packs, and the SART interchange are all documented in these pages - so a tree built here can travel to another tool, and a tree built somewhere else can land here, unharmed.
