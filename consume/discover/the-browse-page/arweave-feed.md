---
description: Raw feed, time travel and filters in one.
---

# Arweave Feed

The Arweave Feed is the raw chain, made browsable. It's one page that does three things at once: tag search across everything on Arweave, a feed of the newest uploads, and a Time Machine that rolls the whole thing back through history.

Where the [directory search](../../../consume/search.md) runs against the researched, curated directories, the Feed runs against the chain itself - every transaction, tagged or untagged, curated or not. It's the archaeology layer: total coverage, no curation, everything that's up there.

You can reach it from the Browse page, from the **Start Digging** button on the welcome screen, or by typing any search term into the top bar with the `ar` chain chip selected - non-address terms land on the feed as a tag search automatically.

## The Three Modes

A segmented control picks what you're digging through:

* **Audio** - audio files and audio metadata. Scope: **This Site's Files** (uploads made with The Contract Wizard) or **All of Arweave** (anything with audio content).
* **Playlists** - Serverless Playlists. Always Contract Wizard playlists, whatever the scope is set to - that tag is how playlists are findable at all.
* **Files** - any file on Arweave, by owner, uploader, IPFS CID, or custom tags. Crate view sits this mode out.

Results are always newest-first, and each mode remembers its own results while you switch - hop from Audio to Files and back and your Audio results are still sitting there, scroll position included. Switching never re-queries on its own; you press the button.

## Searching

The main filter is one field: **Song, artist, genre, or custom tag**. It queries the on-chain `Search-Tag` tag, which carries the title, artist, genre, and every custom tag of every Contract Wizard upload - one field, one query, all of it.

Two things to know:

* **Arweave matches exactly.** Type the value as written - the search lowercases for you to match how uploads normalize, but a half-word won't find a whole word.
* **Advanced search** in the Filters panel swaps the one field for a grid: Title, Artist, Genre, ISRC, and Uploader for audio; Name, Genre, and Uploader for playlists. ISRC codes and wallet addresses are matched verbatim - case-sensitive on purpose.

A **My uploads** chip filters to your own wallet's uploads the moment you connect one. And in Files mode you get the full toolbox: Owner address, IPFS CID, Uploader, plus custom `Name:Value` tag rows for hunting anything anyone ever tagged - `Content-Type:image/png`, a media type, a platform tag, whatever exists on chain.

## The Time Machine

The **Time** toggle opens the machine: four drag wheels - YEARS, MONTHS, WEEKS, DAYS - that roll the search target back through Arweave's block history. A readout shows the target block and what it means in time ("around March 2024"), and **Return to now** snaps everything back.

While any dial is engaged, the Search button becomes **Scan** - click it to see what the chain looked like back then. The same button becomes **Load More** when you're looking at an existing search with more pages waiting, so growing your dig never re-runs it.

A live BLOCK chip in the header shows the current Arweave block height, so the wheels always have something honest to count down from.

## Grid, List, And The Crate

Results render three ways: **Grid**, **List** (the default), or the **3D Crate**.

Grid and List are what they sound like - covers and rows, play buttons on anything playable, a details panel per item with the full tag list, blockchain info, download, and a View on Explorer link. Playlist rows carry a favorite heart, and clicking a playlist opens its track list right in the feed: every entry playable, back button untouched, your results waiting where you left them.

The Crate is where it gets silly. Your results render as vinyl records dealt into milk crates. Flip through them with the arrow keys or A/D - W and S jump five at a time - Enter zooms into a record, Space plays it. Zoomed in, you can grab the record and spin it by hand, click the disc to pull the vinyl off the sleeve, and click the turntable to send the record flying onto a 3D record player. Flip a playlist record over and its jacket back is a live tracklist you can scroll, filter, and play from, with liner notes - genre, year, BPM, credits - pulled from the metadata. Files mode skips the crate; it's a dig for records, not spreadsheets.

No WebGL? The crate tells you so and stays out of the way.

## Gateway Menu

The gear menu picks the GraphQL gateway: **Auto (failover)** walks a preset list and remembers the last one that answered, or you can pin arweave.net, ardrive.net, or turbo-gateway.com and every error names its gateway honestly instead of silently rerouting. There's a per-page results selector in there too, and on phones it lives in the same menu.

## Feed Versus Directory

The Feed and the [directory search](../../../consume/search.md) are complements, not competitors. The Feed sees *everything on the chain* - including the orphans, the untagged, the stuff nobody curated yet. The directories see *the researched collection* - faster, richer, sorted by artist and genre. Dig the Feed when you're hunting; browse the Directories when you want the collection.
