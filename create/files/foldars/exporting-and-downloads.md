---
description: Snapsharts, .fpack, Arweave manifests, SART trees, and the resumable zip downloader
---

# Exporting And Downloads

Everything import can read, export can write. The drive and folder menus carry the full set:

* **Snapshart (`.json`)** — the folder tree plus its manifest, as one portable file. Publishes to Arweave via [Save snapshart](snapsharts.md); the same body can be saved straight to disk.
* **Compressed snapshart (`.fpack`)** — the same snapshot in the streaming format. Smaller, and the format the public viewer streams; see [How Snapshots Stream →](how-snapshots-stream.md).
* **Arweave manifest** — just the `arweave/paths` manifest: path → transaction id, no metadata. The universal interchange every Arweave folder tool understands.
* **SART tree** — the export format [SART](https://sart.arweave.net/) and ArDrive-adjacent tooling reads: your drive as an ArFS-shaped tree, deterministically generated (the same drive always produces byte-identical output), and re-importable by foldars' own SART importer. Export from here, and the door swings both ways.

Folder scopes export too — pick a folder and the export is rooted there (folder exports stay JSON).

## The Zip Downloader

**Download zip** on a drive or folder fetches every file under it and hands you one archive. The design is built for real-world networks:

* **Staged, not streamed.** Files download into browser storage first, verified against their known sizes, then the zip is built from the staging. A crashed browser or closed tab loses nothing — the job is on disk, and a **resume banner** offers to pick it up next visit, keeping only what's already staged.
* **Parallel lanes with honest failures.** Four downloads at once by default (up to ten), rotating across gateways, retrying each file up to four times before a fallback resolver probes the wider network for it. Whatever still fails at the end gets its own screen with per-file retry — and the zip carries a `_foldars-download-report.txt` listing every failure and skip, with transaction ids, so nothing vanishes quietly.
* **Big is fine.** Archives over 1.5 GB split into parts automatically (`.zip`, `.part2.zip`, ...), empty folders are preserved as entries, filename collisions get the " (2)" treatment, and the report always rides along as the last file.

Per-file downloads elsewhere on the site (the viewer, the drawer) are the ordinary fetch-and-save; the zip engine is the drive-sized tool.

***

Under the hood of the `.fpack` and the streaming viewer: [How Snapshots Stream →](how-snapshots-stream.md).
