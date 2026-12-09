---
description: What the published files actually contain.
---

# Directory Objects

A directory file is a container holding complete records - every track and playlist carried in full, not summarized, plus the indexes that make them findable.

### Structure Overview

```
The Directory
│
├── File 1 · The Track Directory
│   ├── Artists wall (one row per artist, in display order)
│   ├── Track entries (the full records)
│   ├── Identity indexes (find a track by its token or by its id)
│   ├── Genre indexes (which tracks carry which genre)
│   └── Search index (titles and artist names)
│
├── File 2 · The Playlist Directory
│   ├── Playlist entries (the full Serverless Playlists)
│   ├── Playlist indexes (by genre, by artist, by contained track)
│   └── Search index (playlist names and everything inside them)
│
└── File 3 · The Generative Directory
    └── The generative contracts' tracks, same shapes as File 1
```

The playlist and generative files carry the Track Directory's transaction id inside them - the three files publish together and cross-reference each other.

### Learn More

[**Directory Structure →**](directory-structure.md)\
The three files, the sections inside them, and what each section answers.

[**Track Entries →**](track-entries.md)\
One track's record in the Track Directory - the playlist track object plus the directory's own fields.

[**Playlist Entries →**](playlist-entries.md)\
One playlist's record in the Playlist Directory - the whole Serverless Playlist, carried intact.

***

These records are published once and readable forever. The shapes on these pages are the contract - anything that reads the directory, today or in ten years, reads exactly this.
