---
description: Snapshots, Arweave manifests, and SART backups in; .json, .fpack, manifests, SART trees, and resumable zips out
---

# Importing And Exporting

## Importing

**Import** lives in the page head. Three input formats, one promise: what arrives as folders *stays* folders, and every import lands as a **new drive** - fresh id, zero revisions, no link to whoever published the original. Importing the same snapshot twice gives you two independent copies; nothing you import can ever write to someone else's drive.

### Snapsharts

Paste a transaction id/URL or drop the file (`.json` or compressed `.fpack`). You get a preview - file and folder counts, a dedupe report - and the choice: land it as its own drive, graft the tree into an existing drive as one undoable step, or file just the files into Unsorted. Sizes, types, upload dates, and tags travel inside the snapshot, so rows arrive complete with no extra lookups.

### Arweave Manifests

A plain [path manifest](../../the-metadata-maker/manifest-maker/README.md) - the standard `arweave/paths` JSON that folders-on-Arweave tools have always produced - imports directly: every path becomes a real folder path, every entry a file pointer. Nested manifests are not followed (a manifest entry pointing at another manifest arrives as that file), and malformed paths are skipped and counted rather than failing the whole import. Legacy foldars shares - bare manifests from before the snapshot format - import through this same door, they just carry less metadata.

Two collection tools live next door for manifests already on the web:

* **Collect** on a metadata JSON pulls the media it points at (audio, artwork) into a folder, named from the metadata itself.
* **Create folder from contents** on a manifest reads its metadata documents and *rebuilds the release as folders* - artist, album, song, rarity - hoisting shared artwork up the tree and parking loose docs in a Metadata folder.

### SART Backups (ArDrive Drives)

This is the one that matters for anyone with history on **ArDrive**. [SART](https://sart.arweave.net/) is a recovery tool that exports an ArDrive account as a tree file, and foldars imports those exports natively:

* Drop the SART export and it parses in the background - real backups are tens of megabytes of JSON - then shows a **chooser** with every ArFS drive found inside, since one backup usually holds several.
* Each drive arrives as its own foldars drive, names and hierarchy intact, with sizes, content types, and upload dates where the backup carried them.
* **Damaged entries get repaired.** Backups of old accounts are full of files whose names were lost or whose data pointers went stale. The import parks those, then runs a repair queue - for each damaged entry it re-reads the transaction's metadata across gateways, recovers the real name, and heals the data pointer where one exists. What can't be healed stays in the tree, marked.
* The wallet addresses behind the backup are recorded too, so share-link ownership checks keep working for drives that travel this way.

## Exporting

Everything import can read, export can write. The drive and folder menus carry the full set:

* **Snapshart (`.json`)** - the folder tree plus its manifest, as one portable file. Publishes to Arweave via [Save snapshart](snapsharts.md); the same body can be saved straight to disk.
* **Compressed snapshart (`.fpack`)** - the same snapshot in the streaming format. Smaller, and the format the public viewer streams; see [How Snapshots Stream →](how-snapshots-stream.md).
* **Arweave manifest** - just the `arweave/paths` manifest: path to transaction id, no metadata. The universal interchange every Arweave folder tool understands.
* **SART tree** - the export format [SART](https://sart.arweave.net/) and ArDrive-adjacent tooling reads: your drive as an ArFS-shaped tree, deterministically generated (the same drive always produces byte-identical output), and re-importable by foldars' own SART importer.

Folder scopes export too - pick a folder and the export is rooted there (folder exports stay JSON).

## The Zip Downloader

**Download zip** on a drive or folder fetches every file under it and hands you one archive. The design is built for real-world networks:

* **Staged, not streamed.** Files download into browser storage first, verified against their known sizes, then the zip is built from the staging. A crashed browser or closed tab loses nothing - the job is on disk, and a **resume banner** offers to pick it up next visit, keeping only what's already staged.
* **Parallel lanes, and failures that say so.** Four downloads at once by default (up to ten), rotating across gateways, retrying each file up to four times before a fallback resolver probes the wider network for it. Whatever still fails at the end gets its own screen with per-file retry - and the zip carries a `_foldars-download-report.txt` listing every failure and skip with its transaction id.
* **Big is fine.** Archives over 1.5 GB split into parts automatically (`.zip`, `.part2.zip`, ...), empty folders are preserved as entries, filename collisions get the " (2)" treatment, and the report always rides along as the last file.

Per-file downloads elsewhere on the site (the viewer, the drawer) are the ordinary fetch-and-save; the zip engine is the drive-sized tool.

***

Under the hood of the `.fpack` and the streaming viewer: [How Snapshots Stream →](how-snapshots-stream.md).
