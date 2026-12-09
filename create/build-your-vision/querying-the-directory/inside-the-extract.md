# Inside The Extract

A **directory extract** is the container the directories are published in. (The word extract already does duty in this ecosystem - the Playlist Data Engine extracts audio features for analysis. A directory extract is a different animal: it's the published file itself.)

The format has a name - APEX, version 1 - but you don't need the name to understand it. You need the shape.

### The Shape

```
[ header ]
[ table of contents ]
[ section ]
[ section ]
[ section ... ]
```

The **header** is small: a magic string, a format version, which directory kind this file is, when it was built, and the fingerprint of the store state it was built from. The **table of contents** follows immediately: one entry per section, each listing its tag, where it starts, how big it is compressed and uncompressed. Then the sections themselves.

Each section is one answer. The artist rows are a section. The track records are a section. Each index is a section. The search data is a section. A reader scans the table of contents, finds the section that answers its question, and fetches that slice.

### What The Sections Answer

* **Artists** - one row per artist in display order, each carrying the range of track rows that belong to it. The wall, and the artist pages, come from here.
* **Track records** - the full [track entries](../../../curate/the-directory/directory-objects/track-entries.md), laid down in artist order so one artist's rows sit together.
* **Identity indexes** - flip a token identity into a row number. One keyed on artist plus track, one keyed on the bare track id (the permalinks use this one). Binary search, done locally, over bytes you fetched once.
* **Genre indexes** - which rows carry which genre, split into Primary and Tagged lanes so a genre page can tell the difference between a track tagged as its primary genre and one that merely carries the tag.
* **Playlist sections** - the browse strip in recency order, the full playlist records, and the postings that connect tracks to the playlists containing them.
* **Search sections** - the fuzzy-search indexes. They get [their own page →](trigram-search.md).

### The Head Vouches For Everything

When the file is built, every section gets a fingerprint, and all the fingerprints are written into the head. When a reader fetches a section later - from any gateway, over any connection - it hashes what came back and compares against the head. Match: the bytes are the real directory, whoever served them. Mismatch: rejected, no exceptions.

This is why the technique doesn't need a trusted gateway. Gateways are just delivery. The file carries its own proof.

### Immutable, Superseded, Forever

A published extract never changes. Fixing the data means building a new file and publishing it as a new transaction - the old one stays on the weave exactly as it was. Readers find the newest publish through the [directory tags](../../../curate/the-directory/directory-tags.md) and move on. Nothing gets silently edited, and nothing gets lost.
