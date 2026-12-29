---
description: Snapshots, Arweave manifests, and SART backups of ArDrive drives — folders from anywhere, intact
---

# Importing Into Foldars

**Import** lives in the page head. Three input formats, one promise: what arrives as folders *stays* folders, and every import lands as a **new drive** — fresh id, zero revisions, no link to whoever published the original. Importing the same snapshot twice gives you two independent copies; nothing you import can ever write to someone else's drive.

## Snapsharts

Paste a transaction id/URL or drop the file (`.json` or compressed `.fpack`). You get a preview — file and folder counts, a dedupe report — and the choice: land it as its own drive, or graft the tree into an existing drive as one undoable step, or file just the files into Unsorted. Sizes, types, upload dates, and tags travel inside the snapshot, so rows arrive fully dressed with no extra lookups.

## Arweave Manifests

A plain [path manifest](../../the-metadata-maker/manifest-maker/README.md) — the standard `arweave/paths` JSON that folders-on-Arweave tools have always produced — imports directly: every path becomes a real folder path, every entry a file pointer. Nested manifests are not followed (a manifest entry pointing at another manifest arrives as that file), and malformed paths are skipped and counted rather than failing the whole import. Legacy foldars shares — bare manifests from before the snapshot format — import through this same door, they just carry less metadata.

Two collection tools live next door for manifests already on the web:

* **Collect** on a metadata JSON pulls the media it points at (audio, artwork) into a folder, named from the metadata itself.
* **Create folder from contents** on a manifest reads its metadata documents and *rebuilds the release as folders* — artist, album, song, rarity — hoisting shared artwork up the tree and parking loose docs in a Metadata folder.

## SART Backups (ArDrive Drives)

This is the one that matters for anyone with history on **ArDrive**. [SART](https://sart.arweave.net/) is a recovery tool that exports an ArDrive account as a tree file, and foldars imports those exports natively:

* Drop the SART export and it parses in the background — real backups are tens of megabytes of JSON — then shows a **chooser** with every ArFS drive found inside, since one backup usually holds several.
* Each drive arrives as its own foldars drive, names and hierarchy intact, with sizes, content types, and upload dates where the backup carried them.
* **Damaged entries come back to life.** Backups of old accounts are full of files whose names were lost or whose data pointers went stale. The import parks those, then runs a repair queue — for each damaged entry it re-reads the transaction's metadata across gateways, recovers the real name, and heals the data pointer where one exists. What can't be healed stays in the tree, honestly marked, never silently dropped.
* The wallet addresses behind the backup are recorded too, so share-link ownership checks keep working for drives that travel this way.

***

The same formats, going the other way: [Exporting And Downloads →](exporting-and-downloads.md).
