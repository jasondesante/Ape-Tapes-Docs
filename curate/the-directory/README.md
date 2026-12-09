---
description: The next level up from playlists.
---

# The Directory

The Directory is a researched index of web3 music - tracks and playlists gathered from across the ecosystem, deduplicated, verified, enriched, and published to Arweave as files anyone can query. Where a playlist is one curator's selection, the Directory is the layer underneath: every track with a real artist name attached, every playlist carried in full, all of it cleaned up enough that the rest of the ecosystem can build on it.

It exists because of the problem described in [The Mission](../the-mission.md): web3 music drowns in orphaned metadata. Tracks minted with no genre, no artist, no artwork - out there, but unfindable. The curation layer fixes that one track at a time. The Directory is what happens when that work gets collected into one place and published.

## The Two Directories

**The Track Directory** - every track as a full record: the audio, the artwork, the token it came from, and the curation layer's own fields on top. Artists get resolved to shared ids so the same person across three platforms becomes one artist. URLs get verified by actually hitting them. Audio gets analyzed by on-device ML for genre and mood. It is the biggest single artifact in the ecosystem.

**The Playlist Directory** - the published Serverless Playlists, carried in full. Not links to playlists - the playlists themselves, entries and all, so a directory playlist is a complete portable artifact the same way an uploaded one is.

There is a third, smaller member: a **generative directory** for music from generative contracts, published as its own file.

## Where The Data Came From

Nothing here was scraped in an afternoon. The tracks came in through crawlers over Spinamp, Nina, Arweave, and the EVM chains, then went through two dedup passes, URL verification with real magic-byte file inspection, surgical editing with a full revert history, and ML audio analysis. The record of that work is [the directory tools](../../misc/roadmap/back-end.md) - the same tools documented across this book's Curate section, turned from a working process into a dataset.

The one rule that governs all of it: **the directory carries complete records.** Decode a track entry and you get the same track object a playlist carries - audio URL, token fields, the stringified metadata - plus the directory's own fields. Nothing is summarized away. See [Directory Objects](directory-objects/README.md) for the shapes.

## The Tags

Each published directory file carries on-chain tags so it can be found like anything else on Arweave. They're documented in [Directory Tags →](directory-tags.md).

## How It Loads

A full directory is tens of megabytes. The Browse page opens it instantly. That's not a trick of caching or a server somewhere - it's a separate idea entirely, and it gets its own write-up: [Querying The Directory →](../../create/build-your-vision/querying-the-directory/README.md).
