---
description: Why a shared snapshot loads folder-by-folder instead of all-at-once - and the foldars/pack v1 byte format
---

# How Snapshots Stream

This page is the builder-facing story behind the public viewer. The sibling story for the music directories is [Querying The Directory](../../build-your-vision/querying-the-directory/README.md) - same principle.

### The Problem With A Snapshot In JSON

Write a folder tree as JSON and one fact is unavoidable: **you download all of it to know any of it.** JSON is one string; there is no "just this folder" inside a string. For a hundred files, fine. For the kinds of libraries people actually have, every visitor of every share link downloads the whole drive to see one album, whether they browse one folder or all of them.

### The Pack: A File That Is Its Own Map

The compressed snapshot - the **pack** - fixes this the same way the directory extracts do: the file is laid out as named sections with a table of contents up front. Opening the link costs one small read (a header, the section table, and the chunk that describes the whole drive - two hundred kilobytes, ceiling enforced), and after that every question is the same shape:

* Where in the file is the answer?
* Fetch exactly those bytes.
* Verify them against the attestation, decode locally.

**A folder is one read.** The tree section is physically cut so that every folder's direct children sit together in one contiguous block, with the coordinates of each child block stored in the parent. Opening a folder is a single range request, sized to that folder - not the subtree, not the drive. On a real 25,600-file drive, the root listing went from a slow full-tree crawl to a hundredth of a second, and any folder open is instant.

**Details are lazy.** File sizes, types, upload dates, tags, and owners live in a parallel section, addressed by the same file order - the viewer fetches a file's metadata row only when a drawer or the info modal actually asks.

**Search is built from what already streamed.** The names section is fetched whole (a few megabytes at a million files) and sorted, which makes prefix search a binary search for free. The tree walk that powers whole-snapshot name search reads the same blocks the folder browser does - and for packs under roughly a hundred thousand files, the tree section is small enough to arrive in one attested read and walk in memory.

### Trust Without A Server

Bytes arriving from a gateway are bytes from a stranger. The pack handles it the plain way: the opening chunk carries a **SHA-256 attestation - one digest per section, over the decoded bytes**. Every fetched section is decompressed, hashed, and checked before a single row is shown; cached bytes re-verify before serving. (There are no per-chunk Merkle proofs here - bundle uploads anchor proofs at the bundle root - so the attestation chain *is* the verification, which reaches the same verdict: untrusted bytes, proven.)

### What It Costs

The honest accounting. Compression on a pack runs about **1.11× whole-file gzip** - the price of 32 KiB pieces you can address individually, plus the navigation columns. Transaction ids floor both formats: ~84% of a compressed snapshot's mass is irreducible id entropy, so a pack of N files costs roughly `N × 47 bytes` plus small change, no matter what's in them. A JSON twin of the same drive is *smaller* on disk (gzip has bigger windows) - but it streams nothing, so every visitor downloads all of it. At **20,000 files** the choice stops being offered, because a JSON snapshot that size stops being practical at all; compression locks on and both sizes are quoted before upload anyway.

### Gateways

Range requests go to whichever gateway will actually serve them well: fresh uploads read from the Turbo gateway first (it serves bundle items immediately), ardrive.net next, arweave.net last - it both lags indexing and sometimes wraps range reads of bundle items in a multipart wrapper, which the reader detects and routes around. The viewer's loading feed shows every read - gateway, byte range, size, seconds - and a stalled read offers retry instead of spinning.

### The Container

Everything below describes **foldars/pack v1** - readers refuse a higher version with a "needs a newer app" gate, and nothing has shipped against an older one. All integers little-endian. The file opens with:

```
magic        4B   'F','P','K','1'
version      u16  1
flags        u16  advisory bits (search presence)
buildTime    u64  ms epoch
fingerprint  UTF-8  "<driveId>|r<rev>|f<files>|d<folders>"
sectionCount u16
section table     sectionCount × 39 bytes
```

Each 39-byte table entry names a section and where to get it: a **tag**, a **codec** (0 = raw bytes, 1 = independently-deflated 32 KiB blocks), the absolute **offset**, the compressed and decoded **lengths**, and the **block index** position and count. Section bodies sit back-to-back behind the table.

The opening chunk is deliberately bounded: header + table + the first section (chunk-0) must fit in **200 KiB**, builders and readers both refuse more. The one-small-read open is a guarantee, not a hope.

### Chunk-0

Chunk-0 is a list of typed, length-prefixed records (unknown types skipped by length): the **drive identity** (id, previous publication, transaction, revision, update time, name - all the chain tags need no re-reading), **counts** (files, folders, empty folders), the **root block coordinates**, two small **dictionaries** (content types and tag names, so repeated strings cost one byte), and the **attestation**.

The attestation is the trust anchor: one SHA-256 per non-chunk-0 section, **over the section's decoded bytes, in table order**. Every section read - by the viewer, by an import, by anything - is verified against it before use.

### The Sections

* **NAMES** - every folder and file name in the snapshot, counted, length-prefixed, **sorted**. Sorted means binary search, which means prefix search for free. Names are referenced by index everywhere else, so a name costs a varint, once.
* **TREE** - the structure, cut to a block layout: **each folder's direct children are one contiguous block**; a folder's record stores the coordinates of each child folder's block. Folder record: name reference, child count, child block coordinates. File record: name reference, a pre-order ordinal, and the 32-byte transaction id. Opening a folder = fetch its block, decode exactly `childCount` records.
* **META** - one row per file, in the same order as the tree: a presence byte, then size (varint), content type (dictionary index), upload time (absolute), owner (32 bytes), and tags. The viewer reads a row only when it shows that file.
* **FILELOC** - three parallel columns of u32: for each file ordinal, where its tree record starts, where its parent folder's block starts, where its metadata row starts. Columnar on purpose - monotone columns compress several times better than interleaved rows - and it's the navigation layer: a search hit becomes a folder open plus a metadata read with pure byte arithmetic. These 32-bit columns are also the format's one theoretical ceiling: they can address about 4 GiB of section content, roughly **ninety million files**, before the math runs out.
* **SEARCH** - *reserved*. Version 1 produces no search section: the tree itself turned out to be the cheaper index once streamed. Readers skip sections they don't know (and still verify them), so reviving it later needs no migration.

Block compression is raw-deflate, one block at a time, each block's compressed and raw length stored in an 8-byte index entry - inflated under a strict length cap, so a hostile block index is a refused read, never a decompression bomb.

### Determinism And The Already-Saved Check

Building is **deterministic**: dictionaries sorted, tree order fixed, compression fixed. The only field that moves between builds is `buildTime` - which is why file upload times are stored as absolute values, and why the attestation digests stay identical across rebuilds of the same content. That's the mechanism behind the freeze flow's "already saved" detection: to decide whether Arweave already holds exactly this version, the site compares attestations, not bytes - two builds of the same snapshot always attest the same.

### The JSON Twin

The uncompressed snapshot (`foldars/index`) is a JSON object: the format tag, a version, the drive block, the **manifest** - a plain `arweave/paths` document mapping every path to its transaction id - and an optional per-path metadata member (sizes, types, upload times, tags, owners). It is small and universal, and it cannot stream: one string, one download. It also has a hard wall - past roughly **a million files with metadata**, the JSON stops being a string any browser can hold. The pack has no such wall in practice; its cost per file is flat. The JSON wall is the one a determined collection could actually reach; the pack's is an engineer's footnote.

Empty folders expose the difference too: a manifest lists files, so an empty folder has nothing to list and the JSON format structurally cannot carry one - the pack can, as a folder record with zero children.

***

Both bodies carry the same revision tags, and the first bytes of the body decide which is which.
