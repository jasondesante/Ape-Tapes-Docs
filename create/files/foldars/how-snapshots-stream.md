---
description: Why a shared snapshot loads folder-by-folder instead of all-at-once
---

# How Snapshots Stream

This page is the builder-facing story behind the public viewer. The sibling story for the music directories is [Querying The Directory](../../build-your-vision/querying-the-directory/README.md) — same principle, different instrument.

### The Problem With A Snapshot In JSON

Write a folder tree as JSON and one fact is unavoidable: **you download all of it to know any of it.** JSON is one string; there is no "just this folder" inside a string. For a hundred files, fine. For the kinds of libraries people actually have, every visitor of every share link pays for the whole drive to see one album — and the publisher pays the storage for a format that forces it.

### The Pack: A File That Is Its Own Map

The compressed snapshot — the **pack** — fixes this the same way the directory extracts do: the file is laid out as named sections with a table of contents up front. Opening the link costs one small read (a header, the section table, and the chunk that describes the whole drive — two hundred kilobytes, ceiling enforced), and after that every question is the same shape:

* Where in the file is the answer?
* Fetch exactly those bytes.
* Verify them against the attestation, decode locally.

**A folder is one read.** The tree section is physically cut so that every folder's direct children sit together in one contiguous block, with the coordinates of each child block stored in the parent. Opening a folder is a single range request, sized to that folder — not the subtree, not the drive. On a real 25,600-file drive, the root listing went from a slow full-tree crawl to a hundredth of a second, and any folder open is instant.

**Details are lazy.** File sizes, types, upload dates, tags, and owners live in a parallel section, addressed by the same file order — the viewer fetches a file's metadata row only when a drawer or the info modal actually asks.

**Search is built from what already streamed.** The names section is fetched whole (it's a few megabytes at a million files) and sorted, which makes prefix search a binary search for free. The tree walk that powers whole-snapshot name search reads the same blocks the folder browser does — and for packs under roughly a hundred thousand files, the tree section is small enough to arrive in one attested read and walk in memory.

### Trust Without A Server

Bytes arriving from a gateway are bytes from a stranger. The pack handles it the honest way: the opening chunk carries a **SHA-256 attestation — one digest per section, over the decoded bytes**. Every fetched section is decompressed, hashed, and checked before a single row is shown; cached bytes re-verify before serving. (There are no per-chunk Merkle proofs here — bundle uploads anchor proofs at the bundle root — so the attestation chain *is* the verification, which reaches the same verdict: untrusted bytes, proven.)

### What It Costs

The honest accounting. Compression on a pack runs about **1.11× whole-file gzip** — the price of 32 KiB pieces you can address individually, plus the navigation columns. Transaction ids floor both formats: ~84% of a compressed snapshot's mass is irreducible id entropy, so a pack of N files costs roughly `N × 47 bytes` plus small change, no matter what's in them. A JSON twin of the same drive is *smaller* on disk (gzip has bigger windows) — but it streams nothing, so every visitor downloads all of it. At **20,000 files** the choice stops being offered, because a JSON snapshot that size stops being practical at all; compression locks on and both sizes are quoted before upload anyway.

### Transport, Honestly

Range requests go to whichever gateway will actually serve them well: fresh uploads read from the Turbo gateway first (it serves bundle items immediately), ardrive.net next, arweave.net last — it both lags indexing and sometimes wraps range reads of bundle items in a multipart wrapper, which the reader detects and routes around. The viewer's loading feed shows every read — gateway, byte range, size, seconds — and a stalled read offers retry instead of spinning. The viewer never downloads more than it shows, and it says so while it does it.

The section layouts and byte-level details are in [Inside The Pack →](inside-the-pack.md).
