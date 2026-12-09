---
description: A big file, tiny reads, no server.
---

# Querying The Directory

The Directory is one idea: a researched index of web3 music, [published as files](../../../curate/the-directory/README.md). How it loads is a different idea entirely - and it's the one this section is about. The two together are what make the site feel the way it does.

Here's the whole trick: **there is no database server behind the Browse page.** No query API, no indexer to trust, nothing running anywhere. There is a file on Arweave, and your browser reads the few kilobytes that answer whatever it's asking right now.

That sounds impossible until you see the layers, because "query the directory" is actually three different activities:

1. **Finding the current files** - the [on-chain tags](../../../curate/the-directory/directory-tags.md) identify them, the same way everything on Arweave gets found.
2. **Reading them** - plain HTTP. Byte ranges of a static file. No query language exists at this layer; it's just fetching bytes at offsets.
3. **The queries themselves** - these happen in your browser, over bytes it already fetched. A binary search through an index here, a slice of postings there. Your code is the query engine.

Nothing sits between you and the file. That's the part that makes people suspicious, then delighted: the "server" that answers a genre lookup in milliseconds is a few hundred bytes of index the browser pulled from a gateway a second ago.

## See For Yourself

Here is the actual Track Directory, live on the weave: [→](https://arweave.net/ZO1uoGPY04Xbl_v3NoLZRUxTIGMtzYWd4Da_hHQap0M)

Don't click it expecting a quick page load - it's the entire directory, tens of megabytes in one file. That's the point. The Browse page never downloads it; it reads the small pieces it needs, exactly when it needs them.

## The Section Map

- [How It Loads Fast →](how-it-loads-fast.md) - Byte ranges, chunks, and why the file is built so a question costs a few kilobytes.
- [Inside The Extract →](inside-the-extract.md) - The container: its sections, what each one answers, and the fingerprints that make gateways untrusted by design.
- [Trigram Search →](trigram-search.md) - The fuzzy search index and why "Damselfly" finds "Damsel Fly".
