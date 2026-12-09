# The Browse Page

The Browse Page is the discovery hub - the front door to [The Directory](../../browsing-the-directories.md) and everything else worth digging through.

It opens as a wall of tiles (with a Grid/List toggle if you prefer rows):

* [**Arweave Feed**](arweave-feed.md) - Raw feed, time travel & filters in one. Tag search across the whole chain.
* **Genres** - Every genre and tag in the Track Directory, ranked and colored, ready to drill into.
* **Artists** - Every artist in the Track Directory, A to Z.
* **Playlists** - Every playlist in the Playlist Directory, newest first or alphabetical.
* **Recent Playlists** - The newest playlists published to Arweave by everyone.
* **Featured Collections** - A curated set of music NFT collections from parts unknown.

The three directory tiles carry a DIRECTORY chip and live counts, read straight out of the published directory files. That's the [Browsing The Directories](../browsing-the-directories.md) story - what the data is and why it loads the way it does.

### Inside The Tiles

Each directory tile opens a drill-in of its own:

* **Artists** - A virtualized A-to-Z wall with letter jump, opening onto artist pages with banner heroes, bios, social links, their playlist rails, and a ◆ Generative section when they have tracks over there.
* **Genres** - A colored wall of every genre and tag, by track count. A genre opens into sampled sections, Primary/Tagged tier chips, genre-scoped search, and playlists carrying the genre.
* **Playlists** - The whole Playlist Directory in one scrollable list, filterable into Regular / ◆ Generative / ▶ Web2, with a full detail page for every playlist.

Everything in the drill-ins speaks the same permalink language - `?category=artists`, `?genre=<key>`, `?playlist=<id>` - so links from search results, track pages, and your favorites land you directly inside the right view, and the browser's back button walks you back out.

### The Rest Of The Page

**Recent Playlists** and **Featured Collections** are their own routes with their own takes: the newest fifty playlists published to Arweave by everyone, and a hand-curated grid of collections outside the Wizard's Library. The Wizard's Library itself is a hop away - `?platform=ApeTapes` on the Browse URL.

### When The Directory Isn't Loaded Yet

Browse in local mode with nothing downloaded and the page won't pretend otherwise - it offers the fix in one button: download the directory and keep browsing while it lands. Browsing quietly fills your local copy either way; that's the deal the whole thing runs on.
