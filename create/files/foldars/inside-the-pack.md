---
description: The foldars/pack v1 byte format - sections, the block-layout tree, attestation, determinism
---

# Inside The Pack

The byte-level companion to [How Snapshots Stream](how-snapshots-stream.md). Everything below describes **foldars/pack v1** - readers refuse a higher version with a "needs a newer app" gate, and nothing has shipped against an older one.

### The Container

All integers little-endian. The file opens with:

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

Both bodies carry the same revision tags, and [the first bytes of the body decide which is which](how-snapshots-stream.md).
