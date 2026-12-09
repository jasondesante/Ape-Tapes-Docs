# Directory Structure

The Directory is published as three files on Arweave - one per directory kind. Each file is a container: a small header describing the file, a table of contents listing what's inside and where it sits, and then the sections themselves.

### The Three Files

**File 1 - The Track Directory.** The big one. It carries the artists wall (one row per artist, with the row range that artist's tracks occupy), every track's full record, two identity indexes (one keyed on artist plus track, one keyed on the bare track id - that's what the track-page permalinks use), genre indexes with a Primary/Tagged split, full artist records with profiles - bios, banners, social links - and the search index over titles and artist names.

**File 2 - The Playlist Directory.** The published Serverless Playlists: a browse strip in recency order, the full playlist records, indexes from genres and artists to playlists, an index from tracks to the playlists containing them, a name-order index, and the search index over playlist names and playlist contents.

**File 3 - The Generative Directory.** The generative contracts' tracks, in the same shapes as File 1. No search index - that world is browsed, not searched.

Files 2 and 3 embed the Track Directory's transaction id, so the batch cross-references itself: a reader can confirm the three files it found belong together.

### Sections

Each file is built out of sections, and the file's table of contents lists every section with where it starts. A section is one thing: the artist rows, the track records, one of the indexes, the search data. A reader that wants the genres wall opens the file's head and reads it straight out of the header - it never touches the rest of the file. A reader that wants one artist's tracks fetches that artist's slice of the records and nothing else.

This is the design decision the whole thing rests on: **nothing in a directory file requires reading the whole file.** The layout is fixed and documented, so any reader can answer its question by fetching the bytes for one or two sections. How that works at speed is [Querying The Directory →](../../../create/build-your-vision/querying-the-directory/README.md).

### The Sections Are Attested

The head of each file carries a fingerprint of every section - a hash recorded at publish time. When a reader fetches a section from any gateway, it can hash what came back and compare. If the bytes don't match the head, the section is rejected. That means the trust doesn't come from the gateway serving the file - it comes from the file itself.

### Lossless By Contract

The record sections carry complete records. Not a summary of a track, not the fields somebody might need - the same full object the directory tools hold, reproduced exactly. The build refuses to publish if a round-trip check fails, and the publisher re-runs the same check against the published bytes after upload. When the docs say a track entry "is" the track object, that's enforced, not aspirational.

**Next:** [Track Entries →](track-entries.md) - What one track's record looks like inside the file.
