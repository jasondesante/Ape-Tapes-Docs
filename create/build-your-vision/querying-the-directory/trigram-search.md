# Trigram Search

The search sections give the directories fuzzy search - the thing that finds "Damselfly" when you typed "Damsel Fly", and finds a playlist because a track *inside* it matches your words.

### The Idea

Every searchable text gets broken into three-letter pieces called trigrams. "Damselfly" becomes `dam`, `ams`, `mse`, `sel`, `elf`, `lfl`, `fly`. The index records, for each trigram, every track or playlist containing it. A query gets broken into trigrams the same way, and the lookup becomes: which entries contain these pieces, and how well do they match?

Because the index is keyed on pieces instead of whole words, it doesn't care where a match sits, what case you typed, whether the word is misspelled by one letter, or whether it's the title or the artist. It just asks which entries share the most pieces with your query.

The index lives inside the extract as its own section, so running a search costs a handful of byte reads: the query's trigrams point into a small slice of the postings, and nothing else ever crosses the network. This is why the search bar answers instantly instead of thinking about it.

### How Matches Get Ranked

Three questions, multiplied together:

**How much of your query matched?** A query whose trigrams all appear beats one where only half did.

**How much of the target matched?** This is the length guard. A big document contains *some* trigram of almost any query, so raw coverage would let a long playlist name outrank an exact title. Dividing by the target's own size keeps exact matches on top.

**Did the matches come in one run?** This is the owner's rule, and it's the difference between search that works and search that lies. A track whose title contains your whole phrase as one uninterrupted stretch is a better answer than a track with your pieces scattered across unrelated words. The run factor rewards the contiguous match and starves the scattered one.

On top of all of it: a query that lands as one complete run gets a premium. Exact phrases should win, and now they do.

### Two Search Indexes

The Track Directory carries one search section with two namespaces: track titles, and artist names. Searching "night platform" surfaces the artist card, and the artist card carries the range of tracks behind it.

The Playlist Directory carries another: playlist names in one namespace, and *everything inside the playlists* in the other. That second one is the quiet superpower - search a track title that was never a playlist's name, and the playlists containing that track surface anyway, because their contents matched.

The two are merged on match quality, not tier: a content match that lands exactly outranks a name match that's fuzzy. And weak-but-real matches are never hidden - they rank lower, visibly, because a ranking is honest in a way a filter isn't.

### Where You See It

The search bar's Directory scope runs all of this in one committed query - tracks, artists, playlists, genres, merged into one relevance order. See [Search →](../../../consume/search.md).
