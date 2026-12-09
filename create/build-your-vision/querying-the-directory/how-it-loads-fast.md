# How It Loads Fast

Querying a large dataset usually means a database: a server that holds the data, answers questions, and charges rent for the privilege. The Directory skips all of it. The file is *built* so that a question costs a few kilobytes instead of a download, and ordinary HTTP does the rest.

### Why Arweave Allows This

Arweave transactions are chunked and byte-addressable. Any gateway will serve you a range of a transaction - bytes 402,000 through 405,000, say - without you ever holding the rest. Most uploads never use this. The directory is built around it.

### The File Is Its Own Index

A directory extract opens with a small header and a table of contents: every section inside the file, where it starts, how big it is. That head is a few hundred kilobytes, fetched once, and it's the map to everything. After that, every question becomes the same shape:

* Where in the file is the answer?
* Fetch exactly those bytes.
* Decode them locally.

The genres wall needs nothing beyond the head - the genre census rides inside it, so opening the file at all is already enough. Finding one artist's tracks is one range request, because the track records are laid down sorted by artist: one artist's rows sit together, so the table of contents turns "give me Night Platform" into "fetch bytes here through here." Looking up whether a specific token is in the directory is a couple hundred bytes of index followed by one record.

### The Browser Keeps What It Takes

Every range a page fetches gets kept. Click a second artist and only the new bytes cross the network; click the first one again and nothing does - the browser already holds it. Browsing *is* downloading, quietly: a visitor who wanders the directory for an afternoon discovers they've accumulated most of it locally, one answer at a time.

### What It Costs

The honest accounting: opening the directory costs one small read. Everything after that is proportional to the question. A wall of artists is one section. A genre is one more. A single track is a few hundred bytes of index and one record. The whole file is tens of megabytes, and a typical visitor never approaches it - because they were never trying to download a directory. They were trying to answer questions.

For the shapes inside those sections, see [Inside The Extract →](inside-the-extract.md).
